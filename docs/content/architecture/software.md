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
| [`aidin_hand2_description`](https://github.com/aidinrobotics/aidin-hand2-ros2/tree/main/aidin_hand2_description) | AIDIN Hand Gen2 의 URDF / xacro · 좌·우 손(`aidin_hand2_{left,right}.urdf.xacro`), 메쉬, ros2_control 매크로(`aidin_hand2.ros2_control.xacro`) |
| [`aidin_rby1_description`](https://github.com/aidin-dohands/aidin_rby1_description) | RBY1 + 핸드 통합 모델 (URDF / xacro / Mujoco MJCF / Isaac Sim USD / RViz). `hand_dispatcher.xacro` 의 `hand_model` 인자로 손 모델 선택 (본 시스템 기본 `aidin_gen2`) |


### 2. Hardware Interface (ros2_control SystemInterface 플러그인)

URDF 의 `<ros2_control>` 블록에서 로드되며 자체 노드는 띄우지 않습니다.


| 패키지                   | 제공 플러그인                                                                                                                                                                                                          | 비고                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| [`aidin_hand2_hardware`](https://github.com/aidinrobotics/aidin-hand2-ros2/tree/main/aidin_hand2_hardware) | 실기 `SystemInterface` (**CAN-FD**, [`aidin-hand2-sdk`](https://github.com/aidinrobotics/aidin-hand2-sdk) 호출) / SDK kinematics mock (가상). 손 하나당 `{side}_hand_control` 컴포넌트 1개 | 손당 active 16 관절. state IF = joint position(21) · actuator position/velocity/current(16) · 촉각 143점 · 진단 gpio. SDK RT 루프는 컨트롤러 주기(200 Hz)에 맞춤. `~/run` · `~/stop` · `~/home` · `~/reconnect` · `~/set_tactile_bias` 서비스 제공 |
| [`aidin-hand2-sdk`](https://github.com/aidinrobotics/aidin-hand2-sdk) | (ROS 패키지 아님) C++ SDK `libaidin_hand2.so` — CAN-FD 프로토콜, homing, joint ↔ actuator kinematics, 도달 범위 투영 | wrapper 0.8.x 는 SDK 0.8.x 와 짝 (`find_package(aidin_hand2 0.8)`) |
| [`aidin_rby1_hardware`](https://github.com/aidin-dohands/aidin_rby1_hardware) | `RBY1HardwareInterface` (실기, [`rby1-sdk`](https://github.com/RainbowRobotics/rby1-sdk) gRPC, 24 DoF + 손목 FT + EE/torso/head pose, 위치/임피던스 + Homing/E-stop) / `AidinRBY1VirtualHardware` (가상) | 별도 `rby1_description` (Rainbow 측) URDF 런타임 로드 |


### 3. Controller (ros2_control 컨트롤러)


| 패키지                      | 주요 컨트롤러                                                                                                                                                                                                                                                                                                                                   | 설명                                                                                                                                                                                                                                         |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Gen2 핸드 컨트롤러 ([`aidin_hand2_controllers`](https://github.com/aidinrobotics/aidin-hand2-ros2/tree/main/aidin_hand2_controllers), 프로파일 [`aidin_rby1_controller`](https://github.com/aidin-dohands/aidin_rby1_controller) `config/hands/aidin_gen2.yaml`) | 좌·우 `{side}_joint_position_controller` (`JointPositionController`) + `{side}_hand_state_broadcaster` (`HandStateBroadcaster`) + `{side}_diagnostics_broadcaster` (`DiagnosticsBroadcaster`, 20 Hz) | `integration_mode: chained` — 본체 `JointCommandController` 가 손가락 컨트롤러의 reference interface 로 바로 체인됨. 손가락 목표는 팔·허리와 같은 `joint_state_command` 로 들어감. `hand_model:=aidin_gen2_impedance` 면 `JointImpedanceController` 로 대체 (둘은 command_lock 으로 상호 배타) |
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
    MG["aidin_manus<br/>(manus_to_aidin_gen2)"]
    REC["ros2_mcap_recorder"]
  end

  subgraph CTRL["aidin_rby1_controller (Cartesian + Joint Layer)"]
    CART["BimanualIK /<br/>WholebodyIK"]
    JNT["JointCommandController"]
  end

  HCTRL["{left,right}_joint_position_controller<br/>(aidin_hand2_controllers)"]

  subgraph HW["ros2_control_node + Hardware"]
    RHW["aidin_rby1_hardware<br/>→ RBY1 (rby1-sdk)"]
    HHW["aidin_hand2_hardware<br/>→ CAN-FD (aidin-hand2-sdk)"]
  end

  QUEST --> VR
  VIVE --> VT
  MANUS --> MG

  VR -- "PoseArray (head)" --> CART
  VT -- "PoseArray (좌·우 EE + torso)" --> CART
  MG -- "JointState (16 DoF/hand)" --> JNT

  CART -- "chained ref<br/>(joint target)" --> JNT
  JNT  -- "position cmd" --> RHW
  JNT  -- "chained ref<br/>(finger joint target)" --> HCTRL
  HCTRL -- "joint position cmd" --> HHW

  RHW -. "joint state · wrist FT · EE pose" .-> CART
  HHW -. "joint state · 촉각 · 진단" .-> HCTRL

  REC -. "topic 일괄 기록" .- TELE
  REC -. "topic 일괄 기록" .- CTRL
  REC -. "topic 일괄 기록" .- HW
```



## 주요 인터페이스


| 입력 토픽 (외부 → 컨트롤러)                                    | 타입                                              | 흐름                                      |
| ---------------------------------------------------- | ----------------------------------------------- | --------------------------------------- |
| `/aidin_rby1_bimanual_controller/pose_array_command` | `geometry_msgs/PoseArray` (좌 EE / 우 EE / torso) | VIVE Tracker → bimanual IK              |
| `/aidin_rby1_joint_controller/joint_state_command`   | `sensor_msgs/JointState`                        | joint-space 직접 명령. MANUS → Gen2 손가락 관절 명령(손당 16 DoF)도 이 토픽으로 함께 들어옴 (관절 이름 매칭) |
| `/aidin_rby1_mobile_controller/cmd_vel_unstamped`    | `geometry_msgs/Twist`                           | 모바일 베이스 차동 구동                           |



| 출력 토픽 (state · feedback)                        | 타입                                          |
| ----------------------------------------------- | ------------------------------------------- |
| `/joint_states`                                 | `sensor_msgs/JointState`                    |
| `/{side}_eef_pose_broadcaster/pose`             | `geometry_msgs/PoseStamped`                 |
| `/{side}_wrist_ft_sensor_broadcaster/wrench`    | `geometry_msgs/WrenchStamped` (손목 6축 FT)    |
| `/{side}_hand_state_broadcaster/hand_state`     | `aidin_hand2_msgs/HandState` (관절 21 · actuator 16 · 촉각 143점 · 적용된 명령) |
| `/{side}_diagnostics_broadcaster/hand_diagnostics` | `aidin_hand2_msgs/HandDiagnostics` (lifecycle · homing 상태 · actuator fault) |



| 서비스                                       | 타입                 | 용도                                                                        |
| ----------------------------------------- | ------------------ | ------------------------------------------------------------------------- |
| `/{cartesian_controller}/home_to_initial` | `std_srvs/Trigger` | 로봇 자세 초기화 서비스 |
| `/rby1_hw_node/emergency_stop`            | `std_srvs/Trigger` | 로봇 긴급 정지 서비스 |
| `/{side}_hand_control/home`               | `std_srvs/Trigger` | Gen2 손가락 homing 시작 (완료는 `hand_diagnostics` 의 `homing_state` 로 확인) |
| `/{side}_hand_control/stop` · `/{side}_hand_control/run` | `std_srvs/Trigger` | Gen2 actuator quick stop(무토크) / 재기동 |
| `/{side}_hand_control/reconnect`          | `std_srvs/Trigger` | Gen2 `Faulted` 상태에서 통신 복구 (이후 `run` · `home` 필요) |
| `/{side}_hand_control/set_tactile_bias` · `reset_tactile_bias` | `std_srvs/Trigger` | 현재 촉각 값을 0 으로 잡기 / 원값으로 되돌리기 |

### 관절 구성 (`/joint_states`)

`/joint_states` (`sensor_msgs/JointState`) 로 발행되는 관절은 **RBY1 본체 24 + AIDIN Hand Gen2 양손 42 = 66개** 입니다. 각 관절의 position(rad)·velocity·effort 가 함께 실립니다.

#### RBY1 본체 (24 DoF)

| 그룹 | joint 이름 | 개수 | 설명 |
| --- | --- | --- | --- |
| 모바일 베이스 | `left_wheel`, `right_wheel` | 2 | 차동 구동 바퀴 (고정 베이스 구성에선 미사용) |
| 토르소 | `torso_0` ~ `torso_5` | 6 | 허리 6축 (상체 자세) |
| 우완 | `right_arm_0` ~ `right_arm_6` | 7 | 오른팔 7-DOF (어깨→팔꿈치→손목 순) |
| 좌완 | `left_arm_0` ~ `left_arm_6` | 7 | 왼팔 7-DOF |
| 헤드 | `head_0`, `head_1` | 2 | 머리 팬/틸트 |

#### AIDIN Hand Gen2 손 (손당 21 관절 = active 16 + passive 5, 좌·우 합 42)

| 그룹 | joint 이름 | 개수 | 설명 |
| --- | --- | --- | --- |
| 엄지 | `{side}_thumb_joint0` ~ `{side}_thumb_joint3` | 4 | active |
| 검지 · 중지 · 약지 · 소지 | `{side}_{index,middle,ring,baby}_joint1` ~ `_joint3` | 12 | active |
| 손가락 끝 | `{side}_{thumb,index,middle,ring,baby}_joint4` | 5 | passive (커플링 구동, 명령 불가) |

`{side}` = `left` / `right`. 예: `left_thumb_joint0` = 왼손 엄지 첫 관절, `right_middle_joint2` = 오른손 중지 두 번째 관절.

- **명령**은 active 16 개만 받습니다 (순서: thumb 0~3 → index 1~3 → middle 1~3 → ring 1~3 → baby 1~3).
- passive `*_joint4` 는 `/joint_states` 와 `hand_state.joint_position`(길이 21)에만 나타납니다.
- 같은 인덱스의 joint 와 actuator 가 물리적으로 1:1 대응하지는 않습니다. SDK 가 kinematics 로 변환합니다.
