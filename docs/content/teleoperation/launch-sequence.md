+++
title = "부팅 시퀀스"
weight = 1
+++

## 권장 순서

1. **로봇 플랫폼**
   - RBY1 UPC 전원 ON
   - RBY1 RPC 전원 ON (**반드시 UPC 부팅 후** — 순서가 바뀌면 UPC 가 부팅되지 않을 수 있음)
   - Tesollo DG5F 전원 ON · 이더넷 링크 확인
   - 로봇 제어기 실행
   ```bash
   ros2 launch aidin_rby1_controller bimanual_controller.launch.py
   ```

   {{% notice style="warning" title="Homing 자세 이동 시 안전 확인" %}}
   위 launch 실행 시 로봇이 [`initial_positions.yaml`](https://github.com/aidin-dohands/aidin_rby1_description/blob/main/model/urdf/initial_positions.yaml) 에 정의된 초기화 자세로 즉시 Homing 합니다. 양 팔·허리·헤드가 모두 동시에 움직이므로 **실행 전 로봇 주변과 이동 경로상에 사람·장애물이 없는지 반드시 확인**하고, E-Stop 이 손에 닿는 위치에 있는지 점검하세요.
   {{% /notice %}}

2. **트래킹 장비**
   - VIVE Lighthouse 베이스 ON
   - SteamVR 실행 후 3개 트래커 (좌 손목 / 우 손목 / 허리) 모두 녹색 확인

     ![SteamVR 트래커 상태](/images/streamvr.png?width=300px)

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
