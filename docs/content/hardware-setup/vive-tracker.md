+++
title = "VIVE Tracker 셋업"
weight = 2
+++

## 사전 준비 — SteamVR 설치 + vt_toolkit

트래커 인식·페어링·자세 스트리밍은 [`vt_toolkit`](https://github.com/aidinrobotics/vt_toolkit) 이 담당합니다. vt_toolkit 은 SteamVR 의 `vrserver` 를 **headless 로 직접 띄우므로 Steam 클라이언트나 SteamVR 창을 실행할 필요가 없습니다.** 다만 SteamVR 설치 파일(`~/.local/share/Steam/steamapps/common/SteamVR`)은 그대로 필요합니다.

1. Steam 을 통해 [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) 을 한 번 설치 (설치 후에는 Steam 을 띄워 둘 필요 없음)
2. vt_toolkit 빌드 → [워크스페이스 구성 → Teleop PC](../../software-install/workspace/#teleop-pc)
3. SteamVR 을 **트래커 전용 모드**로 설정 (1회, SteamVR 이 꺼진 상태에서)

   ```bash
   ros2 run vt_core steamvr_tracker_mode.py --disable-vrlink
   ```

   HMD 없이 동작하도록 `requireHmd=false`, `forcedDriver=null` 등을 설정하며, 기존 설정은 `steamvr.vrsettings.bak-<시각>` 으로 백업됩니다.

4. 트래커·동글을 꽂은 뒤 `lsusb | grep 28de` 로 인식 확인

{{% notice style="note" title="SteamVR 을 따로 켜지 마세요" %}}
vt_toolkit 노드가 vrserver 를 띄우고, 노드가 종료되면 vrserver 도 함께 종료됩니다. vrserver 가 죽으면 노드가 2초 간격으로 다시 연결합니다. SteamVR 을 GUI 로 따로 실행해 둘 필요는 없습니다.
{{% /notice %}}

## 베이스 스테이션 배치

- 최소 2개, 권장 4개 (대각선 배치, 약 2~2.5m 높이, 추적 영역을 안쪽으로 향하게)
- 베이스 간 시야가 서로 직접 보이지 않도록 함 (Lighthouse 2.0 채널 충돌 회피)

## 트래커 페어링

동글을 쓰는 무선 트래커만 해당합니다 (USB 케이블로 직접 연결하면 불필요). 페어링은 vt_toolkit 웹 매니저에서 합니다.

1. 동글을 Teleop PC USB 포트에 연결
2. 웹 매니저 실행 후 브라우저에서 `http://<Teleop PC IP>:8090` 접속

   ```bash
   ros2 launch vt_web_manager web_manager.launch.py
   ```

3. **새 트래커 페어링** 선택 → 트래커 전원 버튼을 LED 가 파란색으로 깜빡일 때까지 길게 눌러 페어링

웹 매니저에서는 트래커 전용 모드 설정, 트래커 전원 끄기, 베이스 스테이션 켜기/대기도 할 수 있습니다.

## 부착 위치

| 트래커 | 부착 위치 | 용도 | 역할 이름 |
| --- | --- | --- | --- |
| Left Wrist | 작업자 좌 손목 | 좌 EE 목표 | `left_hand` |
| Right Wrist | 작업자 우 손목 | 우 EE 목표 | `right_hand` |
| Waist | 작업자 허리 | RBY1 `base_footprint` 와 고정 변환 | `waist` |

트래커는 **시리얼 번호(`LHR-xxxxxxxx`)로 역할에 배정**됩니다. 현재 리그의 기본 배정은 `tracker_bringup.launch.py` 에 들어 있으며, 트래커를 교체했다면 launch 인자로 시리얼을 넘깁니다.

| 역할 | 기본 시리얼 | launch 인자 (`teleop_bringup.launch.py`) |
| --- | --- | --- |
| 허리 | `LHR-0ED8DE87` | `waist_tracker_serial:=<SN>` |
| 왼손 | `LHR-BA8FF7BD` | `left_tracker_serial:=<SN>` |
| 오른손 | `LHR-ED7A19FF` | `right_tracker_serial:=<SN>` |

트래커 시리얼은 웹 매니저의 장치 목록이나 `ros2 run vt_core vive_probe` 로 확인할 수 있습니다.

{{% notice style="warning" title="허리 트래커 부착 방향" %}}
**허리 트래커는 LED(상태 표시등)가 위쪽을 향하도록 부착해야 합니다.** 본 시스템은 별도의 트래커-로봇 캘리브레이션 없이 허리 트래커의 로컬 좌표계를 기준으로 변환을 적용하므로, 부착 방향이 다르면 사용자가 앞으로 손을 뻗어도 로봇이 옆/뒤로 움직이는 등 비정상 동작이 발생합니다.
{{% /notice %}}

![허리 트래커 부착 방향 참고](/images/vive_waist.png?width=300px)


## 동작 점검

트래커는 `teleop_bringup.launch.py`(또는 `teleop_interface.launch.py`)가 함께 띄웁니다. 트래커만 따로 띄우려면 다음을 실행합니다.

```bash
ros2 launch aidin_rby1_vive_teleop tracker_bringup.launch.py tracker_type:=vive
```

- 세 역할 토픽이 모두 들어오는지 확인 (기본 100 Hz)

  ```bash
  ros2 topic hz /tracker/left_hand/pose
  ros2 topic hz /tracker/right_hand/pose
  ros2 topic hz /tracker/waist/pose
  ```

- 웹 매니저(`:8090`)에서 세 트래커가 모두 추적 중(녹색)인지 확인
- 트래커 자세 출력 값에 jitter / dropout 이 생기면 베이스 위치 재조정

### 토픽 구성

| 토픽 | 메시지 | 발행 | 내용 |
| --- | --- | --- | --- |
| `/vive/{waist,left_hand,right_hand}/pose` | `geometry_msgs/PoseStamped` | `vt_ros2` (`vive_tracker_node`) | 원본 포즈. OpenVR 좌표계(Y-up), frame `vive_world` |
| `/vive/{waist,left_hand,right_hand}/twist` | `geometry_msgs/TwistStamped` | `vt_ros2` | 선속도·각속도 |
| `/tracker/{waist,left_hand,right_hand}/pose` | `geometry_msgs/PoseStamped` | `aidin_rby1_vive_teleop` (`tracker_bridge.py`) | **원격제어 입력.** REP-103(Z-up) world, 몸 축(x 정면, y 왼쪽, z 위)으로 변환한 포즈 |

`vive_teleop` 은 `/tracker/*/pose` 만 사용합니다. `tracker_bridge` 가 트래커 종류별 토픽 이름·좌표 규약 차이를 흡수하므로, VIVE Ultimate Tracker(`tracker_type:=ultimate`, `vut_toolkit`)로 바꿔도 원격제어 쪽 설정은 그대로입니다.

> 본 시스템은 별도의 **트래커-로봇 캘리브레이션 절차가 없습니다**. 장착한 허리 트래커가 로봇 베이스 기준점이 되며, 변환 관계는 설정 파일의 고정 오프셋으로 처리됩니다.
