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

### 2. 글로브 → DG5F 매핑 캘리브레이션 (선택)

운영 기본 구성인 `manus_to_tesollo_dg5f.py` 는 스크립트 상단의 매핑 상수를 그대로 사용하므로 별도
캘리브레이션 파일이 필요 없습니다.

사용자 손 크기에 맞춰 관절별 SCALE/OFFSET 을 회귀로 구하고 싶을 때만 `manus_to_tesollo_son.py`
계열을 사용합니다. 이 스크립트들은 `ros2 run` 으로 설치되지 않으므로
`aidin_manus/manus_ros2/client_scripts/` 에서 `python3` 로 직접 실행합니다.

```bash
cd ~/Workspace/aidin_ws/src/aidin_rby1_teleop/aidin_manus/manus_ros2/client_scripts

# 캘리브레이션 수행 → left_cal.npz 생성
python3 calibrate_son_scale_offset.py --side left  --out left_cal.npz
python3 calibrate_son_scale_offset.py --side right --out right_cal.npz

# 생성된 캘리브 파일로 실행
python3 manus_to_tesollo_son.py --left-cal left_cal.npz --right-cal right_cal.npz
```

- `*.npz` 는 저장소에 포함되지 않는 **사용자별 산출물**입니다. 위 절차로 각자 생성합니다.
- 자세 추가 캡처·재캡처(`recapture_manus.py`) 등 전체 절차는 저장소의 [`manus_ros2/client_scripts/CALIBRATION.md`](https://github.com/aidin-dohands/aidin_manus/blob/main/manus_ros2/client_scripts/CALIBRATION.md) 를 참고하세요.
- npz 로드에 실패하면 스크립트가 경고 후 하드코딩된 기본값으로 폴백합니다.


