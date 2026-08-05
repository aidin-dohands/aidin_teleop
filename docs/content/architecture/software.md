+++
title = "소프트웨어 아키텍처"
weight = 2
+++

![System Architecture](/images/system_architecture.png)

본 시스템의 ROS 2 스택은 **Description → Hardware Interface → Controller** 세 계층으로 구성되며, 위로 텔레오퍼레이션 패키지 묶음이 얹히는 구조입니다. 모든 패키지는 ROS 2 Humble + ros2_control 위에서 동작합니다.

## ROS2 패키지 구성

### 1. Description (URDF / xacro)


| 패키지                      | 역할                                                                          |
| ------------------------ | --------------------------------------------------------------------------- |
| [`tesollo_hand_description`](https://github.com/tesollodelto/dg5f_ros2) | Tesollo DG5F 의 URDF / xacro · 좌·우 손(`dg5f_{left,right}.xacro`) 및 ros2_control 매크로. 메쉬는 외부 `dg5f_description` 패키지(`package://dg5f_description/...`) 참조 |
| [`aidin_rby1_description`](https://github.com/aidin-dohands/aidin_rby1_description) | RBY1 + 핸드 통합 모델 (URDF / xacro / Mujoco MJCF / Isaac Sim USD / RViz). `hand_dispatcher.xacro` 의 `hand_model` 인자로 손 모델 선택 (본 시스템 기본 `tesollo_dg5f`) |


### 2. Hardware Interface (ros2_control SystemInterface 플러그인)

URDF 의 `<ros2_control>` 블록에서 로드되며 자체 노드는 띄우지 않습니다.


| 패키지                   | 제공 플러그인                                                                                                                                                                                                          | 비고                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| [`tesollo_hand_hardware`](https://github.com/tesollodelto/dg5f_ros2) | `TesolloHardwareInterface` (실기, Modbus **TCP/IP** `delto_tcp_comm`, port 502) / `TesolloRBY1VirtualHardware` (가상). 두 플러그인 모두 `SystemInterface`, effort limiter 내장 | 손당 5지 × 4축 = 20 관절. command IF = `effort`(토크). state IF = position/velocity/effort/temperature + 손끝 F/T + `connection_status`. 소켓 I/O 는 전용 스레드(≈200 Hz), RT 루프와 분리 |
| [`aidin_rby1_hardware`](https://github.com/aidin-dohands/aidin_rby1_hardware) | `RBY1HardwareInterface` (실기, [`rby1-sdk`](https://github.com/RainbowRobotics/rby1-sdk) gRPC, 24 DoF + 손목 FT + EE/torso/head pose, 위치/임피던스 + Homing/E-stop) / `AidinRBY1VirtualHardware` (가상) | 별도 `rby1_description` (Rainbow 측) URDF 런타임 로드 |


### 3. Controller (ros2_control 컨트롤러)


| 패키지                      | 주요 컨트롤러                                                                                                                                                                                                                                                                                                                                   | 설명                                                                                                                                                                                                                                         |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| DG5F 핸드 컨트롤러 ([`aidin_rby1_controller`](https://github.com/aidin-dohands/aidin_rby1_controller) `config/hands/tesollo_dg5f.yaml`) | 좌·우 `tesollo_dg5f_{left,right}_pid_controller` (`pid_controller/PidController`, position 기준 → effort 명령, p=1.5) + 손끝 F/T 브로드캐스터 10개 (`force_torque_sensor_broadcaster`) | `integration_mode: standalone` — 손가락은 전용 PID 로만 제어되며 전신 IK 에는 참여하지 않음. 별도 손 컨트롤러 패키지 없이 표준 ros2_control 컨트롤러 사용 |
| [`aidin_rby1_controller`](https://github.com/aidin-dohands/aidin_rby1_controller)  | **Joint layer**: `JointCommandController` (필수, terminal) **Cartesian layer** (택1): `BimanualIKController` / `WholebodyIKController` / `CartesianAdmittanceController` / `WholebodyCartesianAdmittanceController` **Mobile layer** (옵션): `diff_drive_controller` **Broadcaster**: joint_state, EE pose, torso/head pose, wrist FT, hand FT |  launch 인자로 Cartesian 컨트롤러 자동 선택 |


### 4. Teleoperation (상위 스택)


| 패키지                 | 역할                                                                                                                                                                                                                                                                                                |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`aidin_rby1_teleop`](https://github.com/aidin-dohands/aidin_rby1_teleop) | VR HMD · VIVE Tracker · MANUS Glove 입력을 단일 ref frame 으로 정합 후 위 Cartesian / Joint / Hand 컨트롤러로 송출, 동시에 MCAP 으로 녹화 |


## 런타임 데이터 플로우 (텔레옵 → 로봇)

```mermaid
flowchart LR
  subgraph INPUT["입력 디바이스 (작업자측)"]
    QUEST["Meta Quest<br/>(head pose · ego video)"]
    VIVE["VIVE Tracker × 3<br/>(좌·우 손목 · 허리)"]
    MANUS["MANUS Glove<br/>(손가락 관절)"]
  end

  subgraph TELE["aidin_rby1_teleop"]
    VR["aidin_rby1_vr_teleop"]
    VT["aidin_rby1_vive_teleop"]
    MG["aidin_manus<br/>(manus_to_tesollo_dg5f)"]
    REC["ros2_mcap_recorder"]
  end

  subgraph CTRL["aidin_rby1_controller (Cartesian + Joint Layer)"]
    CART["BimanualIK /<br/>WholebodyIK"]
    JNT["JointCommandController"]
  end

  HCTRL["tesollo_dg5f_{L,R}_pid_controller<br/>(position → effort, PID)"]

  subgraph HW["ros2_control_node + Hardware"]
    RHW["aidin_rby1_hardware<br/>→ RBY1 (rby1-sdk)"]
    HHW["tesollo_hand_hardware<br/>→ Modbus TCP/IP"]
  end

  QUEST --> VR
  VIVE --> VT
  MANUS --> MG

  VR -- "PoseArray (head)" --> CART
  VT -- "PoseArray (좌·우 EE + torso)" --> CART
  MG -- "MultiDOFCommand (20 DoF/hand)" --> HCTRL

  CART -- "chained ref<br/>(joint target)" --> JNT
  JNT  -- "position cmd" --> RHW
  HCTRL -- "effort cmd" --> HHW

  RHW -. "joint state · wrist FT · EE pose" .-> CART
  HHW -. "joint state · 손끝 F/T" .-> HCTRL

  REC -. "topic 일괄 기록" .- TELE
  REC -. "topic 일괄 기록" .- CTRL
  REC -. "topic 일괄 기록" .- HW
```



## 주요 인터페이스


| 입력 토픽 (외부 → 컨트롤러)                                    | 타입                                              | 흐름                                      |
| ---------------------------------------------------- | ----------------------------------------------- | --------------------------------------- |
| `/aidin_rby1_bimanual_controller/pose_array_command` | `geometry_msgs/PoseArray` (좌 EE / 우 EE / torso) | VIVE Tracker → bimanual IK              |
| `/aidin_rby1_joint_controller/joint_state_command`   | `sensor_msgs/JointState`                        | joint-space 직접 명령|
| `/tesollo_dg5f_{left,right}_pid_controller/reference` | `control_msgs/MultiDOFCommand` (20 DoF/hand)   | MANUS → DG5F 손가락 관절 명령 |
| `/aidin_rby1_mobile_controller/cmd_vel_unstamped`    | `geometry_msgs/Twist`                           | 모바일 베이스 차동 구동                           |



| 출력 토픽 (state · feedback)                        | 타입                                          |
| ----------------------------------------------- | ------------------------------------------- |
| `/joint_states`                                 | `sensor_msgs/JointState`                    |
| `/{side}_eef_pose_broadcaster/pose`             | `geometry_msgs/PoseStamped`                 |
| `/{side}_wrist_ft_sensor_broadcaster/wrench`    | `geometry_msgs/WrenchStamped` (손목 6축 FT)    |
| `/{side}_fingertip_{1..5}_broadcaster/wrench`   | `geometry_msgs/WrenchStamped` (DG5F 손끝 F/T, 손가락별 5개) |



| 서비스                                       | 타입                 | 용도                                                                        |
| ----------------------------------------- | ------------------ | ------------------------------------------------------------------------- |
| `/{cartesian_controller}/home_to_initial` | `std_srvs/Trigger` | 로봇 자세 초기화 서비스 |
| `/rby1_hw_node/emergency_stop`            | `std_srvs/Trigger` | 로봇 긴급 정지 서비스 |

### 관절 구성 (`/joint_states`)

`/joint_states` (`sensor_msgs/JointState`) 로 발행되는 관절은 **RBY1 본체 24 + Tesollo DG5F 양손 40 = 64개** 입니다. 각 관절의 position(rad)·velocity·effort 가 함께 실립니다.

#### RBY1 본체 (24 DoF)

| 그룹 | joint 이름 | 개수 | 설명 |
| --- | --- | --- | --- |
| 모바일 베이스 | `left_wheel`, `right_wheel` | 2 | 차동 구동 바퀴 (고정 베이스 구성에선 미사용) |
| 토르소 | `torso_0` ~ `torso_5` | 6 | 허리 6축 (상체 자세) |
| 우완 | `right_arm_0` ~ `right_arm_6` | 7 | 오른팔 7-DOF (어깨→팔꿈치→손목 순) |
| 좌완 | `left_arm_0` ~ `left_arm_6` | 7 | 왼팔 7-DOF |
| 헤드 | `head_0`, `head_1` | 2 | 머리 팬/틸트 |

#### Tesollo DG5F 손 (손당 20 DoF, 좌·우 합 40)

| 그룹 | joint 이름 | 개수 | 설명 |
| --- | --- | --- | --- |
| 좌손 | `lj_dg_<f>_<j>` (f=1~5, j=1~4) | 20 | 왼손 DG5F-L |
| 우손 | `rj_dg_<f>_<j>` (f=1~5, j=1~4) | 20 | 오른손 DG5F-R |

이름 규칙 — `l`/`r`=좌/우, `j`=joint, `dg`=DG5F, `<f>`=손가락(1 엄지·2 검지·3 중지·4 약지·5 소지), `<j>`=관절(1 벌림·2 MCP 굽힘·3 PIP 굽힘·4 DIP 굽힘). 예: `lj_dg_1_2`=왼손 엄지 MCP, `rj_dg_3_4`=오른손 중지 DIP. (엄지는 리타게팅 매핑이 일부 다름)

