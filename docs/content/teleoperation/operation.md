+++
title = "원격제어 실행 및 조작법"
weight = 3
+++

## 원격제어 실행

Teleop PC 에서 다음 launch 를 실행하면 트래커 입력을 받아 로봇으로 송출하는 노드가 기동됩니다.

```bash
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py hand_model:=aidin_gen2
```

머리(헤드) 자세 제어를 함께 사용하려면 `vr_control:=true` 인자를 추가합니다. Meta Quest Unity 앱이 ROS-TCP 엔드포인트로 보내는 머리 자세(`/vr/hmd_pose`)를 사용합니다. (로봇 카메라 영상 수신은 이와 별개 채널로 이루어집니다 — [아래 원격 영상 수신](#원격-영상-수신-meta-quest) 참고)

```bash
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py hand_model:=aidin_gen2 vr_control:=true
```

자주 쓰는 인자는 다음과 같습니다.

| 인자 | 기본값 | 설명 |
| --- | --- | --- |
| `hand_model` | `tesollo_dg5f` | 글로브를 보낼 손 하드웨어. `aidin_gen2` / `aidin_gen1` / `tesollo_dg5f` / `none`. **본 시스템은 `aidin_gen2` 를 명시해야 함** |
| `hand_command_topic` | `/aidin_rby1_joint_controller/joint_state_command` | `aidin_gen2` 손가락 명령(`JointState`)을 발행할 토픽 |
| `manus_user` | (빈 값) | 리타게팅 계수 사용자 이름 → `profiles/calib/aidin_gen2__<user>__<side>.npz`. 비우면 팀 공용 기본 계수 |
| `vr_control` | `false` | 머리(목) 제어 노드(`vr_controller.py`) 실행 여부 |
| `control_torso` | `true` | 허리 제어 (끄면 시작 시점 자세로 고정) |
| `rate_hz` | `60.0` | 팔·허리 명령 발행 주기 [Hz] |
| `keyboard_mode` | `global` | 키 입력 소스. `global`(전역 후킹) / `terminal` / `off` |
| `auto_start` | `false` | 기동과 동시에 TELEOP 진입 |

```bash
# 손 브리지 없이 팔·허리만 제어
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py hand_model:=none

# 허리 제어를 끄고 실행
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py hand_model:=aidin_gen2 control_torso:=false

# 개인 리타게팅 계수(jm)로 실행
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py hand_model:=aidin_gen2 manus_user:=jm
```

{{% notice style="warning" title="hand_model 은 로봇 측 설정과 같아야 합니다" %}}
`hand_model` 값이 로봇 컨트롤러를 띄울 때 선택한 손과 다르면 글로브 명령이 로봇에 전달되지 않습니다. 로봇 측(`bimanual_controller.launch.py`) 기본값은 `aidin_gen2` 이지만 **`teleop_control.launch.py` 의 기본값은 아직 `tesollo_dg5f`** 이므로, 반드시 `hand_model:=aidin_gen2` 를 넘기세요. 이때 `manus_to_aidin_gen2.py` 가 양손 32 DoF(손당 16)를 한 `JointState` 로 묶어 `/aidin_rby1_joint_controller/joint_state_command` 로 발행합니다.
{{% /notice %}}

시작/일시정지/긴급 정지는 키보드 `a` / `c` / `b` 또는 발판 페달로 제어합니다. 상태 전이 상세는 [아래 원격제어 및 녹화 작업 프로세스](#원격제어-및-녹화-작업-프로세스) 또는 [`aidin_rby1_vive_teleop`](https://github.com/aidin-dohands/aidin_rby1_vive_teleop) README 참고.

## 원격제어 및 녹화 작업 프로세스

원격제어 시작부터 종료까지의 전체 흐름은 다음과 같이 키보드(또는 발판 페달)로 진행됩니다. 한글 IME 상태에서도 동일하게 인식됩니다 (`ㅁ` = `a`, `ㅊ` = `c`, `ㅠ` = `b`).

노드는 `IDLE → SESSION → TELEOP → HOMING` 네 가지 상태를 가지며, **`a` 로 앞으로 진행하고 `c` 로 세션을 닫습니다.**

1. **1차 `a` (IDLE → SESSION) — 세션 시작**
   녹화 세션이 열립니다 (`session_control(True)`). 이 단계까지는 아직 트래커 입력이 로봇으로 송출되지 않습니다.

2. **2차 `a` (SESSION → TELEOP) — 에피소드 녹화 시작 및 로봇 제어 시작**
   세션 안에 새로운 `episode_<N>/` 폴더와 MCAP 파일이 생성되고 (`start_recording`, 선택한 녹화 토픽 목록 전달), 작업자의 트래커·HMD 입력이 로봇 명령으로 송출되기 시작합니다 (publish ON). 이 시점에 허리(및 머리) reference frame 과 로봇 torso 자세가 캡처됩니다.

3. **TELEOP 중 `a` — 에피소드 종료 (세션 유지)**
   현재 에피소드의 녹화가 닫히고 로봇 제어가 정지되며, 초기화 자세로 Homing 후 SESSION 상태로 돌아옵니다. **세션은 유지되므로 `a` 를 한 번 더 눌러 같은 세션에서 다음 에피소드를 이어 녹화합니다** (`episode_2`, `episode_3`, …).

   {{% notice style="note" title="안전 정지 이어하기" %}}
   제어 중 컨트롤러가 속도·점프 초과로 안전 정지(latched)되면 `<컨트롤러>/safety_status` 의 `stopped` 가 `true` 가 됩니다. **이 상태에서 `a` 를 누르면 에피소드를 끝내지 않고** 해당 컨트롤러의 `resume` 서비스를 호출해 같은 에피소드에서 제어를 이어갑니다 (녹화·세션 그대로 유지).
   {{% /notice %}}

4. **`c` — 세션 종료**
   TELEOP 에서 `c` 를 누르면 녹화 종료 + **세션 닫기** + Homing 후 IDLE 로 돌아옵니다. SESSION 상태에서 `c` 를 누르면 세션만 닫고 IDLE 로 갑니다. IDLE 에서 `c` 를 한 번 더 누르면 프로그램이 종료됩니다.

5. **`b` — 긴급 정지** — 위 어느 단계에서든 `b` (또는 가운데 페달) 를 누르면 `emergency_stop` 호출 + 세션·녹화 OFF + 노드 종료까지 한 번에 수행됩니다. 자세한 동작은 [안전 절차 / E-Stop](../safety/#원격-제어시-e-stop) 참고.

| 키 | IDLE | SESSION | TELEOP | HOMING |
| --- | --- | --- | --- | --- |
| `a` / `ㅁ` | 세션 열기 → SESSION | 녹화 시작 + 제어 시작 → TELEOP | 안전 정지 상태면 `resume`(에피소드 유지), 아니면 녹화 종료 + Homing → SESSION | 무시 |
| `c` / `ㅊ` | 프로그램 종료 | 세션 닫기 → IDLE | 녹화 종료 + 세션 닫기 + Homing → IDLE | 무시 |
| `b` / `ㅠ` | 비상 정지 + 종료 | 비상 정지 + 세션 닫기 + 종료 | 비상 정지 + 녹화 종료 + 세션 닫기 + 종료 | 비상 정지 + 종료 |

Homing 중에는 `a` / `c` 입력이 무시됩니다. 현재 상태는 `/aidin_rby1_vive_teleop/state` (`std_msgs/String`, latched) 로도 확인할 수 있습니다.

```bash
ros2 topic echo /aidin_rby1_vive_teleop/state
```

이렇게 수집된 세션 폴더는 [데이터 수집 → 후처리 및 검증](../../data-collection/postprocessing/) 의 `convert_session_to_hdf5` 명령으로 RoboMimic 호환 HDF5 로 일괄 변환할 수 있습니다.

## 제어 시작 전 작업자의 시작 자세

{{% notice style="warning" title="작업 시작 자세 — 활성화 직전 반드시 확인" %}}
시작 시점의 허리(및 머리) 트래커 자세가 reference frame 으로 캡처되므로, 자세가 어긋난 상태로 활성화하면 의도하지 않은 로봇 움직임이 발생할 수 있습니다.

- 사용자는 **로봇의 초기 자세에 맞춰** 자신의 자세를 잡은 뒤 원격제어를 시작합니다. 사용자가 로봇과 같은 방향을 바라볼 필요는 없습니다 (어느 방향을 향해 서 있어도 로봇 `base_footprint` 기준의 동일한 움직임이 재현됨).
- 처음에는 **양손을 가슴 앞으로 모은 중립 자세**에서 시작하는 것을 권장합니다.
- **머리 자세 제어(`vr_control:=true`) 모드** 로 동작할 경우, 시작 시점에는 **사용자가 정면을 바라본 상태**에서 활성화해야 머리 제어 reference 가 올바르게 잡힙니다.
{{% /notice %}}

## 원격 영상 수신 (Meta Quest)

로봇의 1인칭 영상은 **스트리밍 PC 가 송출하는 ZED 스테레오 SBS 영상(RTP / H.264 over UDP, 포트 `5600`)** 을 **Meta Quest Unity 앱**으로 수신합니다. Unity 앱은 side-by-side 영상을 좌/우로 분할해 **양쪽 눈 디스플레이에 각각 ZED 좌·우 이미지**를 띄워 1인칭 스테레오 뷰를 제공합니다.

- 영상 송출 대상을 **Quest 의 IP(`192.168.2.6`)** 로 지정해 `camera_launch.sh --host 192.168.2.6 --port 5600` 을 실행합니다. (`--host` 를 생략하면 스크립트 기본값으로 송출됩니다.)
- 헤드셋/손 포즈 업링크(ROS-TCP, 포트 `10000`)와 인헤드셋 영상 튜닝·IP 설정 조작 등 전체 절차는 [Meta Quest 셋업](../../hardware-setup/meta-quest/) 을 참고하세요.


## 운영 팁

- 원격제어 조작자의 움직임이 VIVE Base station 범위 안에 위치
- 로봇 움직임이 사용자 움직임과 다르게 움직이면 실행중인 프로그램 재시작
