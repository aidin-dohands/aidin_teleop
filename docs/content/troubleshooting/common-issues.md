+++
title = "자주 발생하는 문제"
weight = 1
+++

## RBY1 UPC 가 부팅되지 않음

- **RPC 가 이미 켜져 있지 않은지 확인**하세요. RBY1 은 **UPC 를 먼저 켠 뒤 RPC 를 켜야** 합니다.
- 순서가 바뀌어 RPC 가 먼저 켜져 있으면 UPC 가 부팅되지 않을 수 있습니다. 이 경우 RPC 를 끄고, **UPC 를 먼저 부팅한 뒤 RPC 를 켜세요.**

## VIVE Tracker 가 녹색으로 연결되지 않음

- **원인 후보**: Lighthouse 시야 가림, 채널 충돌, 배터리 부족
- **조치**: 베이스 위치 재조정, 채널 재설정, 트래커 장치 페어링

## 원격제어를 시작해도 로봇으로 명령이 나가지 않음

`aidin_rby1_vive_teleop` 는 아래 **네 토픽이 모두 들어와야** PoseArray 명령을 발행합니다. 하나라도 없으면 TELEOP 상태로 들어가도 명령이 나가지 않습니다.

- [ ] `/vive_left/vive_tracker_ros/raw_pose` (좌 손목)
- [ ] `/vive_right/vive_tracker_ros/raw_pose` (우 손목)
- [ ] `/vive_waist/vive_tracker_ros/raw_pose` (**허리 — 기준 좌표계 캡처에 필수**)
- [ ] `/torso_pose_broadcaster/pose` (로봇 측 torso 자세)

```bash
ros2 topic hz /vive_waist/vive_tracker_ros/raw_pose
ros2 topic hz /torso_pose_broadcaster/pose
```

MANUS 글로브와 HMD 는 각각 손가락·머리 제어에만 관여하므로, 없어도 팔·허리 텔레옵 자체는 활성화됩니다.

## 글로브를 움직여도 로봇 손이 안 움직임

- `teleop_control.launch.py` 의 `hand_model` 이 로봇 컨트롤러를 띄울 때 선택한 손과 같은지 확인하세요 (기본 `tesollo_dg5f`).
- `ros2 topic hz /manus_glove_0` 으로 글로브 데이터가 흐르는지 먼저 확인합니다.

## 머리 카메라(ZED)가 연결 끊김으로 표시됨

- 이미지 스트리밍 서버에서 머리 카메라(ZED 스테레오)가 **연결 끊김** 으로 지속 표시되면, 스트리밍 PC 의 **ZED USB 케이블을 뽑았다가 다시 연결**한 뒤 재시도하세요.

## MCAP 파일 크기가 비정상적으로 작음

- 녹화 시 토픽 화이트리스트가 잘못되었을 가능성 → `ros2_mcap_recorder/config/topics.yaml` 을 검토하세요 ([기록 대상 토픽](../../data-collection/format/#기록-대상-토픽)).
- 목록에 없는 토픽은 기록되지 않고, 존재하지 않는 토픽은 경고 후 건너뜁니다.
- 발행 주기는 정상인데 **페이로드가 비어 있는** 토픽일 수도 있습니다. 녹화 전 `ros2 topic bw <토픽>` 으로 대역폭이 0 이 아닌지 확인하세요 (특히 RealSense 의 `color/image_raw/compressed` 는 데이터가 비어 있어 `image_comp/compressed` 를 대신 씁니다).

## ROS-TCP-Endpoint 관련 launch 오류

`teleop_bringup.launch.py` 실행 시 `package 'ros_tcp_endpoint' not found` 가 나오면 외부 패키지가 설치되지 않은 것입니다.

- Unity 앱을 사용한다면 [의존성 설치 → 외부 저장소 / SDK](../../software-install/dependencies/#외부-저장소--sdk) 절차로 clone·빌드하세요.
- 사용하지 않는다면 `use_tcp_endpoint:=false` 로 끄고 실행합니다.
