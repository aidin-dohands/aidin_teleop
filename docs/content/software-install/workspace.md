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
    ├── aidin_rby1_controller     # Gen2 핸드 프로파일(config/hands/aidin_gen2*.yaml) 포함
    ├── aidin-hand2-ros2          # aidin_hand2_{bringup,controllers,description,examples,hardware,msgs}
    └── aidin-hand2-sdk           # C++ SDK (COLCON_IGNORE — colcon 이 아니라 CMake 로 따로 설치)
```

> AIDIN Hand Gen2 는 `aidin-hand2-ros2` wrapper 가 hardware · 컨트롤러 · description 을 모두 제공하고, `aidin_rby1_controller` 의 `config/hands/aidin_gen2.yaml` 프로파일이 이를 본체 체인에 묶습니다. wrapper 는 시스템에 설치된 SDK(`libaidin_hand2.so`)를 `find_package` 로 찾으므로 **SDK 를 먼저 설치**해야 빌드됩니다.

### 소스 가져오기

```bash
mkdir -p ~/Workspace/aidin_ws/src && cd ~/Workspace/aidin_ws/src
git clone https://github.com/aidin-dohands/aidin_rby1_description.git
git clone https://github.com/aidin-dohands/aidin_rby1_hardware.git
git clone https://github.com/aidin-dohands/aidin_rby1_controller.git
git clone https://github.com/aidinrobotics/aidin-hand2-ros2.git
# 검증된 SDK 버전(aidin_hand2.repos 에 고정)을 src/aidin-hand2-sdk 로 받기
cd aidin-hand2-ros2 && vcs import .. < aidin_hand2.repos
```

### AIDIN Hand Gen2 SDK 설치

wrapper 0.8.x 는 SDK 0.8.x 와 짝입니다. `aidin_hand2.repos` 로 받은 버전을 그대로 설치하세요.

```bash
cd ~/Workspace/aidin_ws/src/aidin-hand2-sdk
sudo apt install -y build-essential cmake
cmake -S cpp -B cpp/build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build cpp/build -j"$(nproc)"
sudo cmake --install cpp/build
sudo ldconfig

# 확인
ls /usr/local/lib/cmake/aidin_hand2/aidin_hand2Config.cmake
ldconfig -p | grep aidin_hand2
```

{{% notice style="note" title="hand type" %}}
SDK 빌드 시 핸드의 hand type(A / B / C)을 선택합니다. 핸드 납품 시 안내받은 값을 사용하고, 옵션은 SDK 문서 [SDK build & install](https://github.com/aidinrobotics/aidin-hand2-sdk/blob/v0.8.x/docs/ko/06_sdk_build_and_install.md) 을 따르세요.
{{% /notice %}}

500 Hz 실시간 제어를 위해 UPC 에 PREEMPT_RT 커널과 실시간 실행 권한을 권장합니다 ([Real-time kernel setup](https://github.com/aidinrobotics/aidin-hand2-ros2/blob/main/docs/ko/03_real_time_kernel_setup.md)). CAN-FD 인터페이스 설정은 [RBY1 + AIDIN Hand Gen2 조립 → UPC 의 CAN-FD 설정](../../hardware-setup/rby1-aidin-hand/#upc-의-can-fd-설정) 을 참고하세요.

### 의존성 해소 · 빌드

```bash
cd ~/Workspace/aidin_ws
rosdep install --from-paths src --ignore-src --rosdistro humble -y
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=RelWithDebInfo
source install/setup.bash
```

### 빌드 검증

```bash
ros2 pkg list | grep -E 'aidin'        # aidin_hand2_* 6개 포함
ros2 launch aidin_rby1_description description.launch.py hand_model:=aidin_gen2   # URDF 확인 (이 launch 의 기본값은 aidin_gen1 이므로 명시)
```

## Teleop PC

### 디렉토리 구조 — `aidin_ws` (텔레오퍼레이션 / 데이터 수집)

```
~/Workspace/aidin_ws/
└── src/
    ├── aidin_rby1_teleop/        # 메타 저장소 (하위는 git submodule)
    │   ├── aidin_rby1_teleop_bringup # 통합 launch 진입점 (robot_launch.sh, camera_launch.sh, teleop_bringup.launch.py 등)
    │   ├── aidin_rby1_vr_teleop      # VR HMD 입력
    │   ├── aidin_rby1_vive_teleop    # 트래커 bringup·tracker_bridge + 키보드/페달 상태머신
    │   ├── aidin_manus               # MANUS Glove 손가락 입력 노드
    │   ├── vive_tracker_ros2         # (구) SteamVR 트래커 드라이버 — 현재 미사용, vt_toolkit 으로 대체
    │   └── ros2_mcap_recorder        # MCAP 녹화 · HDF5/LeRobot 변환 도구
    └── vt_toolkit/               # VIVE Tracker 드라이버 (vt_core · vt_ros2 · vt_web_manager), 별도 저장소
```

### 소스 가져오기

```bash
mkdir -p ~/Workspace/aidin_ws/src && cd ~/Workspace/aidin_ws/src
git clone --recursive https://github.com/aidin-dohands/aidin_rby1_teleop.git
git clone https://github.com/aidinrobotics/vt_toolkit.git
```

`vt_toolkit` 은 SteamVR 설치본의 `libopenvr_api.so` 를 링크하므로 SteamVR 이 먼저 설치되어 있어야 빌드됩니다. 다른 경로에 설치했다면 빌드 시 `--cmake-args -DSTEAMVR_ROOT=/path/to/SteamVR` 를 붙이세요. VIVE Ultimate Tracker(`tracker_type:=ultimate`)를 쓸 때만 `vut_toolkit` 도 함께 받습니다.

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
