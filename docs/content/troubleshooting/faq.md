+++
title = "FAQ"
weight = 2
+++

## Q. 트래커 캘리브레이션은 왜 필요 없나요?

본 시스템은 허리 트래커를 RBY1 `base_footprint` 와 고정 변환으로 연결하여, Lighthouse(OpenVR) 절대 좌표계에 의존하지 않습니다.

## Q. 로봇손(AIDIN Hand Gen2)을 다른 핸드로 변경할 수 있나요?

가능합니다. 본 시스템은 `ros2_control` 의 표준 `hardware_interface` 추상화 위에 구축되어 있어, 동일한 텔레옵 스택을 유지한 채 **로봇손만 다른 그리퍼·핸드로 교체**할 수 있습니다. 실제로 손 모델은 `aidin_rby1_description` 의 `hand_dispatcher.xacro` 가 `hand_model` 인자로 분기해 로드하며, 매칭되는 `aidin_rby1_controller/config/hands/<hand_model>.yaml` 프로파일과 함께 선택됩니다.

교체는 다음 단계로 이루어집니다.

1. 교체할 핸드용 `SystemInterface` 플러그인을 [`ros2_control` 의 hardware_interface 규격](https://control.ros.org/rolling/doc/ros2_control/hardware_interface/doc/writing_new_hardware_component.html) 에 맞춰 제작합니다 (Gen2 의 경우 `aidin_hand2_hardware`, CAN-FD).
2. `hand_dispatcher.xacro` 에 새 `hand_model` 분기를 추가해 URDF `<ros2_control>` 블록이 새 플러그인을 로드하도록 하고, `config/hands/<name>.yaml` 컨트롤러 프로파일을 추가합니다.

command/state interface 이름과 컨트롤러 프로파일을 규약대로 맞추면 텔레옵 스택은 `hand_model` 값만 바꿔 그대로 동작합니다. 자세한 작성법과 라이프사이클 규약은 [ros2_control 공식 문서](https://control.ros.org/rolling/index.html) 를 참고하세요.

> 단, 손의 관절 구성(DOF)이 달라지면 수집되는 손 관절 데이터의 차원도 바뀌므로, 새 핸드로
> 데이터를 다시 수집해야 합니다. (Gen2 는 손당 active 16 / 전체 21 관절, 이전 Tesollo DG5F 는 손당 20 DoF)

## Q. 카메라 변경이 가능한가요?

가능합니다. 카메라는 `ros2_control` 로 통합되어 있지 않고 일반 ROS 2 토픽으로 데이터가 흐르므로, 하드웨어 인터페이스를 새로 만들 필요가 없습니다. 다음 두 가지만 맞추면 됩니다.

1. 새 카메라가 발행하는 **이미지 토픽 이름**을 [`ros2_mcap_recorder/config/topics.yaml`](../../data-collection/format/#기록-대상-토픽) 의 녹화 화이트리스트에 추가합니다.
2. 수집한 데이터를 사용하는 다운스트림(학습 등)에서도 **동일한 토픽 이름**을 사용하도록 맞춥니다 (수집 시 토픽 이름과 동일하게 유지).

토픽 이름만 일관되게 맞추면 카메라 제조사·드라이버 (Realsense / ZED / 일반 USB 등) 와 무관하게 동일한 데이터 수집 파이프라인이 동작합니다.
