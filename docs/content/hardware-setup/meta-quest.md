+++
title = "Meta Quest 셋업"
weight = 4
+++

Meta Quest 3 는 전용 **Unity 앱**을 통해 RB-Y1 의 양방향 저지연 VR 원격조작을 담당합니다. 한 앱 안에서 **영상 수신(다운링크)** 과 **포즈 송신(업링크)** 두 스트림이 독립 채널로 동작합니다.

## 초기 설정

1. Quest 부팅 후 동일 네트워크의 Wi-Fi (5GHz) 접속 — 고정 IP `192.168.2.6` 권장 ([네트워크 구성](../../architecture/network/) 참고)
2. 개발자 모드 활성화 (Meta Quest 개발자 계정 필요)
3. VR 원격조작 **Unity 앱** 설치·실행

## 스트리밍 구조 (양방향)

| 방향 | 데이터 | 전송 | 포트 |
| --- | --- | --- | --- |
| **다운링크** (스트리밍 PC → Quest) | 스테레오 카메라 영상 (SBS) | **RTP / H.264 over UDP** | `5600` |
| **업링크** (Quest → 제어 PC) | 헤드셋 + 손 포즈 | **ROS-TCP (TCP)** | `10000` |

영상(UDP)과 포즈(TCP)는 **의도적으로 채널이 분리**되어 있습니다 (대역폭·지연 특성이 다름).

```text
[스트리밍 PC]                                  [Meta Quest 3 앱]
 ZED SBS ─ H.264 ─ RTP/UDP:5600 ─────────────▶ 영상 수신 → SBS 를 좌/우 눈으로 분리
 헤드셋 + 손 포즈 ─ ROS-TCP:10000 ────────────▶ 제어 PC (ROS-TCP-Endpoint)
                                                /vr/hmd_pose, /vr/{left,right}_hand_pose
```

## 시점 영상 수신 (다운링크)

로봇의 1인칭 영상은 스트리밍 PC 가 송출하는 **ZED 스테레오 SBS 를 RTP/H.264 로 UDP 포트 5600** 에 보내면, Quest Unity 앱이 이를 수신해 side-by-side 영상을 좌/우로 분리하여 **양쪽 눈 디스플레이에 각각 표시**합니다.

1. 스트리밍 PC 에서 [`camera_launch.sh`](../../introduction/quick-start/#2-카메라-스트리밍-pc) 가 실행 중인지 확인합니다 (ZED SBS 를 H.264 로 인코딩해 송출).
2. 영상 **송출 대상 IP 를 Quest 의 IP(`192.168.2.6`)** 로, 포트를 `5600` 으로 지정합니다.

   ```bash
   ./camera_launch.sh --host 192.168.2.6 --port 5600
   ```

3. Quest 에서 Unity 앱을 실행하면 UDP:5600 을 수신해 양쪽 눈으로 스테레오 영상이 표시됩니다.

<!-- TODO: Meta Quest Unity 앱 스테레오 수신 화면 스크린샷 추가 (quest_unity_stream.png) -->

{{% notice style="note" title="영상이 안 들어올 때" %}}
- Quest 와 스트리밍 PC 가 **같은 네트워크**에 있고, 송출 `--host` 가 Quest 의 실제 IP 와 일치하는지 확인하세요.
- 화면이 자주 끊기면(패킷 손실) 근본 원인은 대개 Wi-Fi 손실입니다 → 유선 백홀 + 전용 5GHz/Wi-Fi 6 AP 권장.
- 앱 수신부는 **raw RTP/UDP** 만 받습니다 (RTSP 아님). 송출 파이프라인 끝이 `rtph264pay ! udpsink` (payload type 96) 여야 합니다.
{{% /notice %}}

## 포즈 송신 (업링크)

Quest Unity 앱은 헤드셋과 양손 포즈를 **약 60 Hz** 로 제어 PC 의 ROS-TCP-Endpoint(포트 `10000`)로 발행합니다. Unity→ROS `FLU` 좌표 변환과 `frame_id = vr_origin` 이 적용됩니다.

| 토픽 | 타입 | 내용 |
| --- | --- | --- |
| `/vr/hmd_pose` | `geometry_msgs/PoseStamped` | 헤드셋 위치 + 자세 |
| `/vr/left_hand_pose` | `geometry_msgs/PoseArray` | 왼손 관절 포즈 |
| `/vr/right_hand_pose` | `geometry_msgs/PoseArray` | 오른손 관절 포즈 |

제어 PC 측 엔드포인트는 `teleop_bringup.launch.py` 가 `use_tcp_endpoint:=true`(기본)로 함께 띄웁니다. 단독 확인은 다음과 같습니다.

```bash
ros2 launch aidin_rby1_vr_teleop ros_tcp_endpoint.launch.py   # ROS_IP=0.0.0.0, ROS_TCP_PORT=10000
ros2 topic hz /vr/hmd_pose
```

{{% notice style="note" title="ROS-TCP-Endpoint 는 외부 패키지입니다" %}}
`ros_tcp_endpoint` 는 [Unity Robotics Hub](https://github.com/Unity-Technologies/ROS-TCP-Endpoint) 의 오픈소스 패키지로, `aidin_rby1_teleop` 메타 저장소에 포함되어 있지 않습니다. 위 launch 는 이 패키지의 `default_server_endpoint` 노드를 실행할 뿐이므로, 워크스페이스에 별도로 clone·빌드해야 합니다 ([외부 저장소 / SDK](../../software-install/dependencies/#외부-저장소--sdk)).
{{% /notice %}}

> 머리(헤드) 자세로 로봇 머리를 제어하려면 [원격제어](../../teleoperation/operation/) 에서 `teleop_control.launch.py hand_model:=aidin_gen2 vr_control:=true` 로 실행합니다.

## 인헤드셋 조작

컨트롤러 버튼·엄지스틱으로 영상 표시와 ROS 발행 IP 를 **헤드셋 안에서 직접** 조정할 수 있습니다.

### 영상 튜닝

| 입력 | 손 | 동작 |
| --- | --- | --- |
| **X** (홀드) | 왼손 | 스테레오 컨버전스 감소 |
| **Y** (홀드) | 왼손 | 스테레오 컨버전스 증가 |
| **A** (홀드) | 오른손 | 영상 패널 가까이 |
| **B** (홀드) | 오른손 | 영상 패널 멀리 |
| **엄지스틱** ↕↔ | 오른손 | 영상 패널 상하/좌우 이동 (팬) |
| **엄지스틱 클릭** | 오른손 | 패널 위치·거리 초기화 |

### ROS 발행 IP 설정

재빌드 없이 앱 안에서 포즈 송신 대상(제어 PC) IP 를 변경합니다. (영상 수신 UDP 와 무관 — 바뀌는 것은 업링크뿐이며, 변경값은 앱 재실행 후에도 유지됩니다.)

| 입력 | 손 | 동작 |
| --- | --- | --- |
| **Menu** | 왼손 | IP 편집기 열기 / 닫기(취소) |
| **엄지스틱** ←/→ | 왼손 | 편집할 자리(옥텟) 선택 |
| **엄지스틱** ↑/↓ | 왼손 | 선택한 옥텟 값 +/− (0~255) |
| **트리거** | 왼손 | 확인 → 즉시 재연결 + 저장 |

> IP 편집기가 열리면 영상 오버레이가 잠시 숨겨졌다가 확인/취소 시 복원됩니다.
