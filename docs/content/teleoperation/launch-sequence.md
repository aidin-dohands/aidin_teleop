+++
title = "부팅 시퀀스"
weight = 1
+++

## 권장 순서

1. **로봇 플랫폼**
   - RBY1 UPC 전원 ON
   - RBY1 RPC 전원 ON
   - AIDIN Hand Gen2 전원(DC 12 V) ON · CAN-FD 인터페이스 UP 확인 (`candump -n 5 can2` / `can3`)
   - 로봇 제어기 실행
   ```bash
   ros2 launch aidin_rby1_controller bimanual_controller.launch.py \
     use_left_hand:=true use_right_hand:=true
   ```

   `hand_model` 기본값이 `aidin_gen2` 이지만 `use_left_hand` / `use_right_hand` 기본값은 `False` 이므로, 손을 쓰려면 두 인자를 반드시 `true` 로 넘겨야 합니다.

   {{% notice style="warning" title="핸드 자동 Homing" %}}
   `auto_home` 기본값이 `True` 이므로 launch 직후 **AIDIN Hand Gen2 의 손가락이 hard stop 까지 움직여 원점을 잡습니다.** 손가락 주변을 비우고 완료될 때까지 손에 닿지 마세요 (막힌 지점이 원점으로 잡혀 틀어진 채 성공으로 보고될 수 있음). 나중에 수동으로 하려면 `auto_home:=false` 로 띄운 뒤 `ros2 service call /{side}_hand_control/home std_srvs/srv/Trigger` 를 호출합니다. 완료 여부는 `/{side}_diagnostics_broadcaster/hand_diagnostics` 의 `homing_state` 가 `Succeeded` 인지로 확인합니다.
   {{% /notice %}}

   {{% notice style="warning" title="Homing 자세 이동 시 안전 확인" %}}
   위 launch 실행 시 로봇이 [`initial_positions.yaml`](https://github.com/aidin-dohands/aidin_rby1_description/blob/main/model/urdf/initial_positions.yaml) 에 정의된 초기화 자세로 즉시 Homing 합니다. 양 팔·허리·헤드가 모두 동시에 움직이므로 **실행 전 로봇 주변과 이동 경로상에 사람·장애물이 없는지 반드시 확인**하고, E-Stop 이 손에 닿는 위치에 있는지 점검하세요.
   {{% /notice %}}

2. **트래킹 장비**
   - VIVE Lighthouse 베이스 ON
   - 3개 트래커 (좌 손목 / 우 손목 / 허리) 모두 녹색 확인
   - MANUS Glove ON, Core 에서 페어링 확인
   - Meta Quest 부팅 후 브라우저 앱 실행 (Ego-view 원격제어 모드 시)
3. **원격제어 PC**
   - 입력 장치 인터페이스 + MCAP 로거 실행
   ```bash
   cd ~/Workspace/aidin_ws && source install/setup.bash
   ros2 launch aidin_rby1_teleop_bringup teleop_bringup.launch.py
   ```

   `teleop_bringup.launch.py` 는 MANUS 글로브 publisher · VIVE 트래커 3개 · ROS-TCP 엔드포인트(포트 10000) · MCAP 로거를 함께 띄웁니다. 녹화 없이 입력 장치만 확인하려면 `teleop_interface.launch.py` 를 대신 실행합니다 (로거 제외).

   > 카메라는 이 단계에 포함되지 않으며, 스트리밍 PC 에서 `camera_launch.sh` 로 따로 띄웁니다 ([Quick Start §2](../../introduction/quick-start/#2-카메라-스트리밍-pc)).


## 사전 점검 체크리스트

- [ ] 모든 트래커 추적 상태 정상 (LED 녹색)
- [ ] MANUS 글로브 양손 연결됨
- [ ] RBY1 안전 영역 내에 사람/장애물 없음
- [ ] E-Stop 위치 확인

부팅 후 네트워크·토픽·장비가 정상인지 항목별로 확인하려면
[시스템 초기화 체크리스트](../system-check/)로 진행하세요.
