+++
title = "의존성 설치"
weight = 1
+++

## ROS2 시스템 패키지

```bash
sudo apt update
sudo apt install -y \
    build-essential cmake git python3-pip \
    libeigen3-dev libopencv-dev \
    ros-humble-desktop-full \
    ros-humble-ros2-control ros-humble-ros2-controllers
```

## NVIDIA / CUDA (ZED SDK)

- 드라이버: NVIDIA 535+
- CUDA Toolkit 12.x (ZED SDK 요구 버전에 맞춤)

## Python 패키지 (데이터 수집·변환)

```bash
pip install numpy scipy h5py zarr pandas \
    mcap mcap-ros2-support
```

> 위는 핵심 패키지만 나열한 것이며, 추가 의존 라이브러리·버전 핀 등은 각 패키지의 공식 README / 설치 가이드를 참조하세요.
> - [mcap-ros2-support](https://github.com/foxglove/mcap/tree/main/python/mcap-ros2-support)

## ROS 2 추가 패키지

```bash
sudo apt install -y \
    ros-humble-rosbag2-storage-mcap \
    ros-humble-rmw-zenoh-cpp \
    ros-humble-image-transport ros-humble-compressed-image-transport \
    ros-humble-realsense2-camera \
    python3-pynput
```

- `rosbag2-storage-mcap` — MCAP 녹화 백엔드 (`ros2_mcap_recorder`)
- `rmw-zenoh-cpp` — UPC ↔ Teleop PC 통신 ([통신 설정](../configuration/))
- `image-transport` / `compressed-image-transport` — RealSense color 압축 재발행
- `python3-pynput` — 텔레옵 전역 키보드 입력 (`keyboard_mode:=global`)

## AIDIN Hand Gen2 (RBY1 UPC)

```bash
sudo apt install -y \
    can-utils python3-vcstool ros-dev-tools ros-humble-ros2controlcli
```

- `can-utils` — `candump` 등 CAN-FD 수신 확인 도구
- `python3-vcstool` — `aidin_hand2.repos` 로 검증된 SDK 버전 받기 (`vcs import`)
- `ros2controlcli` — `ros2 control list_controllers` / `list_hardware_components`
- AIDIN Hand Gen2 SDK 는 CMake 로 따로 설치합니다 → [워크스페이스 구성 → AIDIN Hand Gen2 SDK 설치](../workspace/#aidin-hand-gen2-sdk-설치)

## SteamVR / MANUS / Quest

- [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) (VIVE Tracker 인식용). **설치만 필요**하며, 실행은 [`vt_toolkit`](https://github.com/aidinrobotics/vt_toolkit) 이 headless vrserver 로 대신합니다 (Steam 클라이언트·SteamVR 창 불필요). 트래커 전용 모드 설정은 [VIVE Tracker 셋업](../../hardware-setup/vive-tracker/#사전-준비--steamvr-설치--vt_toolkit) 참고.
- [MANUS Core 2.3 Linux SDK](https://www.manus-meta.com/resources/downloads) (글로브 데이터 브릿지). 개발자 계정 필요
- [ZED SDK](https://www.stereolabs.com/developers/release) (스트리밍 PC 의 ZED 스테레오 카메라)

## 외부 저장소 / SDK

아래 항목은 `aidin_rby1_teleop` 메타 저장소에 포함되지 않으므로 별도로 준비해야 합니다.

| 항목 | 출처 | 필요한 경우 |
| --- | --- | --- |
| `ros_tcp_endpoint` | [Unity-Technologies/ROS-TCP-Endpoint](https://github.com/Unity-Technologies/ROS-TCP-Endpoint) (`main-ros2` 브랜치) | Meta Quest Unity 앱에서 머리·손 포즈를 받을 때 (기본 구성) |
| MANUS SDK (`ManusSDK/`) | MANUS 개발자 포털 (`ManusSDK_v3.X.X/ROS2/ManusSDK`) | `manus_ros2` 빌드 시 항상 |
| `aidin-hand2-ros2` · `aidin-hand2-sdk` | [aidinrobotics/aidin-hand2-ros2](https://github.com/aidinrobotics/aidin-hand2-ros2) · [aidinrobotics/aidin-hand2-sdk](https://github.com/aidinrobotics/aidin-hand2-sdk) | **RBY1 UPC** 에서 핸드를 구동할 때 항상 ([워크스페이스 구성](../workspace/#rby1-upc)) |

```bash
# ROS-TCP-Endpoint — 워크스페이스 src/ 아래에 clone 후 함께 빌드
cd ~/Workspace/aidin_ws/src
git clone -b main-ros2 https://github.com/Unity-Technologies/ROS-TCP-Endpoint.git
colcon build --packages-select ros_tcp_endpoint
```

- ROS-TCP-Endpoint 는 `aidin_rby1_vr_teleop/launch/ros_tcp_endpoint.launch.py` 가 `ros_tcp_endpoint` 패키지의 `default_server_endpoint` 를 `ROS_IP=0.0.0.0`, `ROS_TCP_PORT=10000` 으로 실행합니다. 패키지가 없으면 `teleop_bringup.launch.py` 실행 시 이 include 가 실패하므로, Unity 앱을 쓰지 않는다면 `use_tcp_endpoint:=false` 로 끄세요.
- MANUS SDK 배치와 `.so` 압축 해제 절차는 [MANUS Glove 셋업](../../hardware-setup/manus/#manus-sdk-배치-및-빌드) 을 참고하세요.
