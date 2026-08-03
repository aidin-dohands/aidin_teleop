+++
title = "원격제어 실행 및 조작법"
weight = 3
+++

## 원격제어 실행

Teleop PC 에서 다음 launch 를 실행하면 트래커 입력을 받아 로봇으로 송출하는 노드가 기동됩니다.

```bash
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py
```

머리(헤드) 자세 제어를 함께 사용하려면 `vr_control:=true` 인자를 추가합니다. Meta Quest Unity 앱이 ROS-TCP 엔드포인트로 보내는 머리 자세를 사용합니다. (로봇 카메라 영상 수신은 이와 별개 채널로 이루어집니다 — [아래 원격 영상 수신](#원격-영상-수신-meta-quest) 참고)

```bash
ros2 launch aidin_rby1_teleop_bringup teleop_control.launch.py vr_control:=true
```

시작/일시정지/긴급 정지는 키보드 `a` / `c` / `b` 또는 발판 페달로 제어합니다. 상태 전이 상세는 [아래 원격제어 및 녹화 작업 프로세스](#원격제어-및-녹화-작업-프로세스) 또는 [`aidin_rby1_vive_teleop`](https://github.com/aidin-dohands/aidin_rby1_vive_teleop) README 참고.

## 원격제어 및 녹화 작업 프로세스

원격제어 시작부터 종료까지의 전체 흐름은 다음과 같이 키보드(또는 발판 페달)로 진행됩니다. 한글 IME 상태에서도 동일하게 인식됩니다 (`ㅁ` = `a`, `ㅊ` = `c`, `ㅠ` = `b`).

1. **1차 `a` — 세션 시작 및 로봇 초기화**
   녹화 세션이 열리고 (`session_control(True)`), 로봇이 초기화 자세로 Homing 합니다. 이 단계까지는 아직 트래커 입력이 로봇으로 송출되지 않습니다.

2. **2차 `a` — 에피소드 녹화 시작 및 로봇 제어 시작**
   세션 안에 새로운 `episode_<N>/` 폴더와 MCAP 파일이 생성되고 (`record_control(True)`), 작업자의 트래커·HMD 입력이 로봇 명령으로 송출되기 시작합니다 (publish ON). 이 시점에 허리(및 머리) reference frame 이 캡처됩니다.

3. **`c` — 에피소드 종료**
   현재 에피소드의 녹화가 닫히고 로봇 제어가 정지되며, 초기화 자세로 복귀합니다. 세션 자체는 유지되므로 동일 세션 내에서 다음 에피소드를 이어 녹화할 수 있습니다.

4. **추가 에피소드** — 2단계(`a` 한 번 더)부터 반복하면 `episode_2`, `episode_3`, … 가 같은 세션 폴더 안에 생성됩니다.

5. **세션 종료** — 모든 에피소드 작업이 끝나면 한 번 더 `c` 를 눌러 세션을 닫고 노드를 종료합니다.

6. **`b` — 긴급 정지** — 위 어느 단계에서든 `b` (또는 가운데 페달) 를 누르면 `emergency_stop` 호출 + 세션·녹화 OFF + 노드 종료까지 한 번에 수행됩니다. 자세한 동작은 [안전 절차 / E-Stop](../safety/#원격-제어시-e-stop) 참고.

이렇게 수집된 세션 폴더는 [데이터 수집 → 후처리 및 검증](../../data-collection/postprocessing/) 의 `convert_session_to_hdf5` 명령으로 RoboMimic 호환 HDF5 로 일괄 변환할 수 있습니다.

## 제어 시작 전 작업자의 시작 자세

{{% notice style="warning" title="작업 시작 자세 — 활성화 직전 반드시 확인" %}}
시작 시점의 허리(및 머리) 트래커 자세가 reference frame 으로 캡처되므로, 자세가 어긋난 상태로 활성화하면 의도하지 않은 로봇 움직임이 발생할 수 있습니다.

- 사용자는 **로봇의 초기 자세에 맞춰** 자신의 자세를 잡은 뒤 원격제어를 시작합니다. 사용자가 로봇과 같은 방향을 바라볼 필요는 없습니다 (어느 방향을 향해 서 있어도 로봇 `base_footprint` 기준의 동일한 움직임이 재현됨).
- 처음에는 **양손을 가슴 앞으로 모은 중립 자세**에서 시작하는 것을 권장합니다.
- **머리 자세 제어(`vr_control:=true`) 모드** 로 동작할 경우, 시작 시점에는 **사용자가 정면을 바라본 상태**에서 활성화해야 머리 제어 reference 가 올바르게 잡힙니다.
{{% /notice %}}

## 원격 영상 수신 (Meta Quest)

로봇의 1인칭 영상은 **스트리밍 PC 가 송출하는 ZED 스테레오 SBS 영상(RTP / H.264 over UDP, 포트 `5600`)** 을 **Meta Quest Unity 앱**으로 수신합니다. Unity 앱은 side-by-side 영상을 좌/우로 분할해 **양쪽 눈 디스플레이에 각각 ZED 좌·우 이미지**를 띄워 1인칭 스테레오 뷰를 제공합니다.

- 영상 송출 대상을 **Quest 의 IP(`192.168.2.6`)** 로 지정해 `camera_launch.sh --host 192.168.2.6 --port 5600` 을 실행합니다.
- 헤드셋/손 포즈 업링크(ROS-TCP, 포트 `10000`)와 인헤드셋 영상 튜닝·IP 설정 조작 등 전체 절차는 [Meta Quest 셋업](../../hardware-setup/meta-quest/) 을 참고하세요.


## 운영 팁

- 원격제어 조작자의 움직임이 VIVE Base station 범위 안에 위치
- 로봇 움직임이 사용자 움직임과 다르게 움직이면 실행중인 프로그램 재시작
