+++
title = "Quick Start"
weight = 4
+++

> 이 페이지는 시스템을 구성하는 **개별 모듈을 하나씩 켜서 동작을 확인**하는 절차입니다. 각 모듈이 정상 동작하는 것을 확인한 뒤 [§7 통합 실행](#7-통합-실행)으로 전체 인터페이스를 한 번에 띄울 수 있습니다.

## 0. 사전 준비

워크스페이스가 이미 빌드·셋업되어 있다고 가정합니다 (처음이라면 [소프트웨어 설치 → 워크스페이스 구성 및 빌드](../../software-install/workspace/) 먼저 진행).

```bash
# Teleop PC
cd ~/Workspace/aidin_ws && source install/setup.bash
```

각 모듈을 개별 터미널에서 띄우고, 별도 터미널에서 `ros2 topic list` / `ros2 topic hz <topic>` 로 데이터 흐름을 점검합니다.

## 1. 로봇 컨트롤러 (RBY1 UPC)

RBY1 UPC 에 SSH 접속해 `aidin_rby1_controller` 의 양팔 컨트롤러를 실행합니다. Teleop PC 의 `aidin_rby1_teleop_bringup/robot_launch.sh` 를 쓰면 SSH 까지 한 번에 처리됩니다.

```bash
# Teleop PC 에서 로봇 제어기 실행
ssh nvidia@192.168.2.21
cd ~/Workspace/aidin_ws 
source install/setup.bash
ros2 launch aidin_rby1_controller bimanual_controller.launch.py \
  use_left_hand:=true use_right_hand:=true
```

> 손(AIDIN Hand Gen2)은 `use_left_hand` / `use_right_hand` 를 `true` 로 넘겨야 붙습니다. `robot_launch.sh` 도 인자 없이 실행하면 손을 끈 채로 띄우므로 `./robot_launch.sh use_left_hand:=True use_right_hand:=True` 처럼 실행하세요.

동작 확인:

```bash
ros2 topic list | grep aidin_rby1
ros2 topic hz /joint_states
ros2 topic hz /torso_pose_broadcaster/pose
ros2 topic echo /left_diagnostics_broadcaster/hand_diagnostics --once   # lifecycle: Running, homing_state: Succeeded
```

{{% notice style="warning" title="핸드 자동 Homing" %}}
`auto_home` 기본값이 `True` 이므로 launch 직후 **AIDIN Hand Gen2 의 손가락이 hard stop 까지 움직여 원점을 잡습니다.** 손가락 주변을 비우고 완료될 때까지 손에 닿지 마세요 (막힌 지점이 원점으로 잡혀 틀어진 채 성공으로 보고될 수 있음). 나중에 수동으로 하려면 `auto_home:=false` 로 띄운 뒤 `ros2 service call /{side}_hand_control/home std_srvs/srv/Trigger` 를 호출합니다. 완료 여부는 `/{side}_diagnostics_broadcaster/hand_diagnostics` 의 `homing_state` 가 `Succeeded` 인지로 확인합니다.
{{% /notice %}}

{{% notice style="warning" title="Homing 자세 이동 시 안전 확인" %}}
위 launch 실행 시 로봇이 [`aidin_rby1_description/model/urdf/initial_positions.yaml`](https://github.com/aidin-dohands/aidin_rby1_description/blob/main/model/urdf/initial_positions.yaml) 에 정의된 초기화 자세로 즉시 Homing 합니다. 양 팔·허리·헤드가 모두 동시에 움직이므로 **실행 전 로봇 주변과 이동 경로상에 사람·장애물이 없는지 반드시 확인**하고, E-Stop 이 손에 닿는 위치에 있는지 점검하세요. 자세한 절차는 [부팅 시퀀스](../../teleoperation/launch-sequence/) 참고.
{{% /notice %}}

자세한 launch 인자는 [`aidin_rby1_controller`](https://github.com/aidin-dohands/aidin_rby1_controller) README 를 참고합니다.

## 2. 카메라 (스트리밍 PC)

카메라 노드는 로봇·Teleop PC 가 아니라 **스트리밍 PC (NVIDIA Jetson, `nvidia@192.168.2.41`)** 에서 실행됩니다. 이 보드에 ZED(머리 스테레오) 와 RealSense 3대(머리·좌·우)가 연결되어 있습니다.

`robot_launch.sh` 로 로봇 제어기를 한 번에 띄웠던 것과 동일하게, Teleop PC 에서 **`camera_launch.sh`** 를 실행하면 스트리밍 보드로 SSH 접속해 `zed_stream` tmux 세션 안에서 카메라 관련 노드를 한 번에 띄웁니다.

```bash
# Teleop PC 에서 실행 → 내부적으로 nvidia@192.168.2.41 로 SSH 접속
cd ~/Workspace/aidin_ws/src/aidin_rby1_teleop_bringup
./camera_launch.sh
```

`camera_launch.sh` 가 스트리밍 보드에 띄우는 tmux window:

| window | 노드 | 역할 |
| --- | --- | --- |
| `zed` | `zed_wrapper zed_camera.launch.py` (`camera_model:=zedm`) | 머리 ZED 스테레오 |
| `rtsp` | `zed_sbs_rtsp_node.py` | ZED 스테레오 SBS 를 H.264 로 인코딩해 **RTP/UDP** 송출 (기본 `192.168.2.4:5600`, `--host` 로 변경) |
| `rs` | `rs_multi.launch.py` | 머리·좌·우 RealSense 3대 |
| `comp` | `rs_republish.launch.py` | RealSense color 압축(JPEG) 재발행 |

{{% notice style="note" title="ROS_DOMAIN_ID 일치" %}}
`camera_launch.sh` 는 `robot_launch.sh` 와 동일한 규약으로 `ROS_DOMAIN_ID`(기본 1)·`RMW_IMPLEMENTATION`(기본 `rmw_zenoh_cpp`)를 따릅니다. 로봇 제어기와 **도메인이 다르면 카메라 토픽이 보이지 않습니다.**
{{% /notice %}}

자주 쓰는 옵션 (카메라 on/off·시리얼 지정, `robot_launch.sh` 와 동일한 `name:=value` 형식도 지원):

```bash
./camera_launch.sh --rs-args "use_head:=true use_left:=true use_right:=false"
./camera_launch.sh --rs-args "left_serial:=218622274077 right_serial:=218622271511"
./camera_launch.sh --help   # 전체 옵션 / tmux 조작법
```

동작 확인 (Teleop PC 에서):

```bash
ros2 topic list | grep camera
ros2 topic hz /camera/head/color/image_raw
ros2 topic hz /camera/left/color/image_raw
ros2 topic hz /camera/right/color/image_raw
```

> 개별 실행이 필요하면 스트리밍 보드에 직접 접속해 `ros2 launch aidin_rby1_teleop_bringup rs_multi.launch.py` 를 실행할 수도 있습니다. 시리얼 매핑·해상도·FPS 등 상세는 `rs_multi.launch.py` / `rs_camera.launch.py` 또는 [`aidin_rby1_teleop_bringup`](https://github.com/aidin-dohands/aidin_rby1_teleop_bringup) README 를 참고하세요.

## 3. VIVE 트래커

[사전 준비](../../hardware-setup/vive-tracker/#사전-준비--steamvr-설치--vt_toolkit) (SteamVR 설치 + 트래커 전용 모드 설정)가 끝난 상태에서 3개 트래커 (좌·우 손목 + 허리) 를 ROS 2 토픽으로 띄웁니다. `vt_toolkit` 이 headless vrserver 를 직접 띄우므로 SteamVR 을 따로 실행하지 않습니다.

```bash
ros2 launch aidin_rby1_vive_teleop tracker_bringup.launch.py tracker_type:=vive
```

동작 확인:

```bash
ros2 topic hz /tracker/left_hand/pose
ros2 topic hz /tracker/right_hand/pose
ros2 topic hz /tracker/waist/pose
```

세 토픽이 모두 100 Hz 내외로 들어오면 정상입니다. 트래커를 교체했다면 `waist_serial:=` / `left_serial:=` / `right_serial:=` 로 시리얼을 지정합니다. 트래커 인식·페어링이 안 되면 [VIVE Tracker 셋업](../../hardware-setup/vive-tracker/) 을 다시 확인하세요.

## 4. MANUS 글러브

MANUS 동글이 연결되고 SDK 라이선스 udev 규칙이 적용된 상태에서 ([MANUS Glove 셋업](../../hardware-setup/manus/) 참고) 글러브 raw 데이터 publisher 를 띄웁니다.

```bash
ros2 run manus_ros2 manus_data_publisher
```

동작 확인:

```bash
ros2 topic hz /manus_glove_0
ros2 topic echo /manus_glove_0 --once
```

`No compatible license found` 경고가 뜨면 [Manus udev 규칙](../../hardware-setup/manus/#usb-권한--라이선스-인식용-udev-rule) 단계를 다시 확인합니다.

## 5. Meta Quest 원격 영상 수신

1인칭 영상은 별도 노드를 띄우는 것이 아니라, [§2 카메라](#2-카메라-스트리밍-pc) 의 `camera_launch.sh` 가 스트리밍 PC 에서 송출하는 **ZED 스테레오 SBS 영상(RTP / H.264 over UDP, 포트 `5600`)** 을 **Meta Quest 의 Unity 앱**으로 수신하는 방식입니다.

Unity 앱은 수신한 side-by-side 영상을 좌/우로 분할해 **양쪽 눈 디스플레이에 각각 ZED 좌·우 이미지**를 띄워 1인칭 스테레오 뷰를 제공합니다.

절차:

1. 영상 **송출 대상을 Quest 의 IP(`192.168.2.6`)** 로 지정해 `camera_launch.sh` 를 실행합니다 (`camera_launch.sh --host 192.168.2.6 --port 5600`).
2. Meta Quest 에서 Unity 앱을 실행합니다 (UDP:5600 자동 수신, 별도 주소 입력 불필요).
3. 앱 화면에 양쪽 눈으로 ZED 스테레오 영상이 들어오면 정상입니다.

> 전송·수신 상세(양방향 채널 구조, 인헤드셋 영상 튜닝·IP 설정 조작)는 [Meta Quest 셋업](../../hardware-setup/meta-quest/) 을 참고하세요. 영상이 안 들어오면 Quest 와 스트리밍 PC 가 같은 네트워크에 있는지, 송출 `--host` 가 Quest 실제 IP 와 일치하는지 먼저 확인하세요.

## 6. MCAP 로거

녹화 노드를 단독 실행해 토픽 자동 검출이 정상 동작하는지 확인합니다.

```bash
ros2 launch aidin_rby1_teleop_bringup logger.launch.py
```

노드 로그에 `모든 타겟 토픽의 타입을 성공적으로 찾았습니다!` 가 출력되면 정상입니다. 세션은 `session_control`, 에피소드 녹화 시작은 `start_recording`(기록할 토픽 목록 전달, 빈 목록이면 `topics.yaml` 전체), 종료는 `record_control false` 로 제어합니다.

```bash
ros2 service call /dynamic_mcap_recorder/session_control std_srvs/srv/SetBool "{data: true}"
ros2 service call /dynamic_mcap_recorder/start_recording ros2_mcap_recorder/srv/StartRecording "{topics: []}"
# ... 짧게 녹화 후 ...
ros2 service call /dynamic_mcap_recorder/record_control  std_srvs/srv/SetBool "{data: false}"
ros2 service call /dynamic_mcap_recorder/session_control std_srvs/srv/SetBool "{data: false}"
```

`~/data/mcap/session_<ts>/episode_1/episode_1_0.mcap` 가 생성되었는지 확인합니다 (`logger.launch.py` 의 `output_dir` 기본값이 `~/data/mcap` 입니다. `ros2 run ros2_mcap_recorder mcap_recorder` 로 노드를 직접 띄우면 기본값이 실행 위치 기준 `./logs` 입니다). 자세한 사용법은 [데이터 수집 → 녹화 절차](../../data-collection/recording/) 와 [`ros2_mcap_recorder`](https://github.com/aidin-dohands/ros2_mcap_recorder) README 를 참고하세요.

## 7. 통합 실행

위 모듈들이 모두 정상 동작하는 것이 확인되면, 두 줄로 전체 인터페이스를 한 번에 띄울 수 있습니다. (카메라는 [§2](#2-카메라-스트리밍-pc) 의 `camera_launch.sh` 로 스트리밍 PC 에서 별도 실행)

```bash
# Terminal 1 — 입력 디바이스 인터페이스 (MANUS + VIVE + Unity(ROS-TCP) 엔드포인트 + 로거)
ros2 launch aidin_rby1_teleop_bringup teleop_bringup.launch.py

# Terminal 2 — Teleop 제어 (양팔·허리 + 손가락 + (옵션) 머리)
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py hand_model:=aidin_gen2 vr_control:=true
```

> `vr_control:=true` 는 Meta Quest Unity 앱이 ROS-TCP 엔드포인트로 보내는 머리 자세로 머리(헤드) 제어를 활성화합니다. 머리 제어가 필요 없으면 생략하세요.


세션·에피소드 녹화와 HDF5 변환 등 데이터 수집 절차는 [데이터 수집](../../data-collection/) 챕터를 참고하세요.
