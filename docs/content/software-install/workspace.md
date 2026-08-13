+++
title = "워크스페이스 구성 및 빌드"
weight = 2
+++

시스템은 두 호스트에서 ROS 2 워크스페이스를 운영합니다.

- **RBY1 UPC** (`nvidia@192.168.2.21`, 워크스페이스 `~/Workspace/aidin_ws`): 실기 하드웨어 인터페이스와 컨트롤러를 구동하는 로봇측 호스트
- **Teleop PC** (`cobot-ai@192.168.2.31`, 워크스페이스 `~/Workspace/aidin_ws`): 입력 디바이스 드라이버·텔레오퍼레이션·MCAP 녹화 등 데이터 수집을 구동하는 작업자측 호스트

## RBY1 UPC

### 디렉토리 구조

```
~/Workspace/aidin_ws/
└── src/
    ├── aidin_rby1_description
    ├── aidin_rby1_hardware
    ├── aidin_rby1_controller     # DG5F 핸드 컨트롤러 프로파일(config/hands/tesollo_dg5f.yaml) 포함
    └── tesollo_hand_ros2         # tesollo_hand_description + tesollo_hand_hardware
```

> DG5F 는 별도의 손 컨트롤러 패키지 없이 `aidin_rby1_controller` 의 핸드 프로파일과 표준 ros2_control 컨트롤러로 구동됩니다. `tesollo_hand_ros2` 는 메쉬(`dg5f_description`)와 TCP 통신 라이브러리(`delto_tcp_comm`)를 외부 의존성으로 요구하므로, 함께 준비되어 있어야 빌드됩니다.

### 소스 가져오기

```bash
mkdir -p ~/Workspace/aidin_ws/src && cd ~/Workspace/aidin_ws/src
git clone https://github.com/aidin-dohands/aidin_rby1_description.git
git clone https://github.com/aidin-dohands/aidin_rby1_hardware.git
git clone https://github.com/aidin-dohands/aidin_rby1_controller.git
git clone https://github.com/aidin-dohands/tesollo_hand_ros2.git
# DG5F 외부 의존성: 메쉬(dg5f_description) · TCP 통신 라이브러리(delto_tcp_comm)
# 도 src/ 에 함께 배치 (참고: https://github.com/tesollodelto/dg5f_ros2)
```

### 의존성 해소 · 빌드

```bash
cd ~/Workspace/aidin_ws
colcon build --symlink-install
source install/setup.bash
```

### 빌드 검증

```bash
ros2 pkg list | grep -E 'aidin|tesollo'
ros2 launch aidin_rby1_description description.launch.py   # URDF 확인 (hand_model:=tesollo_dg5f 기본)
```

## Teleop PC

### 디렉토리 구조 — `aidin_ws` (텔레오퍼레이션 / 데이터 수집)

```
~/Workspace/aidin_ws/
└── src/
    └── aidin_rby1_teleop/        # 메타 저장소 (하위 6개는 모두 git submodule)
        ├── aidin_rby1_teleop_bringup # 통합 launch 진입점 (robot_launch.sh, camera_launch.sh, teleop_bringup.launch.py 등)
        ├── aidin_rby1_vr_teleop      # VR HMD 입력 
        ├── aidin_rby1_vive_teleop    # VIVE Tracker 입력 + 키보드/페달 상태머신
        ├── aidin_manus               # MANUS Glove 손가락 입력 노드 
        ├── vive_tracker_ros2         # OpenVR/SteamVR 트래커 드라이버
        └── ros2_mcap_recorder        # MCAP 녹화 · HDF5/LeRobot 변환 도구
```

### 소스 가져오기

```bash
mkdir -p ~/Workspace/aidin_ws/src && cd ~/Workspace/aidin_ws/src
git clone --recursive https://github.com/aidin-dohands/aidin_rby1_teleop.git
```

메타 저장소에 포함되지 않는 항목은 따로 준비합니다.

```bash
# Unity 앱(ROS-TCP) 업링크를 쓸 때 필요 — 외부 오픈소스 패키지 (Unity Robotics Hub)
git clone -b main-ros2 https://github.com/Unity-Technologies/ROS-TCP-Endpoint.git

# MANUS SDK 본체는 저장소에 포함되지 않음 → aidin_manus/ManusSDK 아래에 배치 후 lib 압축 해제
cd aidin_rby1_teleop/aidin_manus/ManusSDK/lib
unzip libManusSDK_Integrated.zip
```

상세는 [MANUS Glove 셋업](../../hardware-setup/manus/#manus-sdk-배치-및-빌드) 과 [의존성 설치](../dependencies/#외부-저장소--sdk) 를 참고하세요.

### 의존성 해소 · 빌드

```bash
cd ~/Workspace/aidin_ws
colcon build --symlink-install
source install/setup.bash
```

### 빌드 검증

```bash
ros2 pkg list | grep aidin
ros2 topic list   # UPC 측 컨트롤러 토픽이 보이는지 확인 (ROS_DOMAIN_ID 동일 필요)
```
