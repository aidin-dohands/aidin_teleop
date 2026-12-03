+++
title = "MANUS Glove 셋업"
weight = 3
+++

## 페어링

1. MANUS 동글을 Teleop PC USB 포트에 연결
2. MANUS Core 또는 자체 브릿지 실행
3. 좌/우 글로브 전원 ON 후 자동 페어링 확인

## USB 권한 — 라이선스 인식용 udev rule

Linux 환경에서 MANUS SDK 가 라이선스 동글을 인식하려면 해당 USB 장치에 대한 권한이 일반 사용자에게 열려 있어야 합니다. MANUS SDK 실행 시 다음과 같은 경고가 뜨면 udev rule 이 누락된 상태입니다.

```
[warning] No compatible license found. Please connect a license with the SDK component.
```

해결 절차:

1. `/etc/udev/rules.d/99.manus.rules` 파일을 생성하고 다음 내용을 작성합니다.

   ```
   SUBSYSTEM=="hidraw", ATTRS{idVendor}=="3325", MODE="0666"
   SUBSYSTEM=="usb",    ATTRS{idVendor}=="3325", MODE="0666"
   SUBSYSTEM=="usb",    ATTRS{idVendor}=="1915", MODE="0666"
   ```

2. udev 규칙을 reload 하고 현재 연결된 장치에 다시 적용합니다.

   ```bash
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

3. 동글이 시스템에서 인식되는지 확인합니다.

   ```bash
   lsusb | grep 3325
   ```

   해당 라인이 표시되지 않으면 USB 포트 / 케이블 / 동글 연결 상태를 먼저 점검하세요.

## MANUS SDK 배치 및 빌드

MANUS SDK 본체는 라이선스 문제로 저장소에 포함되어 있지 않습니다. 개발자 계정으로 내려받아
**`aidin_manus/ManusSDK/`** 아래에 배치합니다 (헤더 `ManusSDK/include` 는 저장소에 이미 포함).

1. [MANUS 다운로드 페이지](https://www.manus-meta.com/resources/downloads) 에서 SDK 를 받고, [Core 2.3 Linux SDK 사전 설정 문서](https://www.manus-meta.com/knowledge-articles/software-core-2-3-linux-sdk) 를 따릅니다.
2. `ManusSDK_v3.X.X/ROS2/ManusSDK` 의 내용이 저장소의 `aidin_manus/ManusSDK/` 에 오도록 복사합니다.
3. `.so` 파일은 용량 때문에 zip 으로만 커밋되어 있으므로 **`ManusSDK/lib` 안에서 그대로** 풉니다.

   ```bash
   cd ~/Workspace/aidin_ws/src/aidin_rby1_teleop/aidin_manus/ManusSDK/lib
   unzip libManusSDK_Integrated.zip   # 기본(integrated) 빌드에 필요
   unzip libManusSDK.zip              # MANUSSDK_USE_INTEGRATED=OFF 로 빌드할 때만
   ```

4. 빌드합니다.

   ```bash
   cd ~/Workspace/aidin_ws
   colcon build --packages-select manus_ros2_msgs manus_ros2
   ```

{{% notice style="note" title="SDK 경로 주의" %}}
SDK 는 `aidin_manus/ManusSDK` (저장소 루트 바로 아래) 입니다. `manus_ros2/ManusSDK` 가 아닙니다.
{{% /notice %}}

## 캘리브레이션

### 1. 글로브 자체 캘리브레이션 (MANUS Core)

착용자 손에 글로브를 맞추는 절차(자세 시퀀스, 검증 단계, 재캘리 기준 등)는 MANUS 공식 기술 문서를 따라 진행합니다.

- [MANUS Prime 3 Mocap — Calibration (공식 가이드)](https://docs.manus-meta.com/2.3.0/Products/Prime%203%20Mocap/Calibration/)

### 2. 글로브 → AIDIN Hand Gen2 매핑 캘리브레이션 (선택)

`manus_to_aidin_gen2.py` 는 관절마다 아래 1차식으로 글로브 각도를 로봇 손 관절로 옮깁니다.

```
cmd_rad = clip((manus_rad[SRC] * SCALE + OFFSET) * MASKING, JOINT_MIN, JOINT_MAX)
```

팀 공용 기본 계수(`profiles/calib/aidin_gen2__default__{left,right}.npz`)가 저장소에 포함되어 있으므로 **별도 캘리브레이션 없이 바로 동작**합니다. 손 크기가 많이 달라 추종이 어색할 때만 개인 계수를 만듭니다.

```bash
source ~/Workspace/aidin_ws/install/setup.bash
# (권장) 프로파일 저장 위치 고정 — colcon build 시 설치 트리가 덮이는 것을 방지
export AIDIN_MANUS_PROFILE_DIR=~/aidin_manus_profiles

# [1] 로봇 손 자세집합 — 핸드 모델당 1회, 팀 공용
ros2 run manus_ros2 capture_hand_state.py --hand aidin_gen2 --side left
ros2 run manus_ros2 capture_hand_state.py --hand aidin_gen2 --side right

# [2] 같은 자세를 글로브로 캡처 — 사용자마다
ros2 run manus_ros2 capture_manus_state.py --user jm --side left
ros2 run manus_ros2 capture_manus_state.py --user jm --side right

# [3] 자세 이름끼리 짝지어 관절별 회귀 → profiles/calib/aidin_gen2__jm__<side>.npz
ros2 run manus_ros2 calibrate_scale_offset.py --hand aidin_gen2 --user jm
```

만든 계수는 원격제어 실행 시 `manus_user` 인자로 고릅니다.

```bash
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py hand_model:=aidin_gen2 manus_user:=jm
```

- **자세 이름이 로봇 손 프로파일과 글로브 프로파일을 잇는 유일한 키**입니다. [1] 과 [2] 에서 같은 이름을 쓰세요.
- 개인 `*.npz` 는 커밋하지 않는 **사용자별 산출물**입니다.
- 계수 파일을 찾지 못하면 경고 후 기본 계수(또는 항등 매핑)로 동작합니다. 시작 로그의 `[left] 캘리브 로드: ...` 줄로 실제 적용된 계수를 확인하세요.
- Gen2 는 촉각 기반이라 촉각 → 글로브 진동(햅틱) 매핑은 아직 없습니다.
- 전체 절차는 저장소의 [`manus_ros2/client_scripts/CALIBRATION.md`](https://github.com/aidin-dohands/aidin_manus/blob/main/manus_ros2/client_scripts/CALIBRATION.md) 를 참고하세요.
