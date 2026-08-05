+++
title = "설치 및 실행"
weight = 1
+++

Web UI 는 **빌드된 실행물(ROS 2 오버레이)** 형태로 배포됩니다. 소스 빌드 없이 `install/` 을 source 해서 사용합니다.

## 요구 사항

| 항목 | 값 |
| --- | --- |
| OS | Ubuntu 22.04 |
| ROS 2 | Humble |
| Python | **3.10 (필수)** |
| 브라우저 | Chrome / Edge 등 최신 버전 (WebGL 2 필요) |

{{% notice style="warning" title="Python 3.10 이어야 합니다" %}}
백엔드가 바이트코드(`.pyc`)로 배포되고 바이트코드는 파이썬 버전에 묶여 있어, **3.11 이상에서는 임포트 자체가 실패**합니다. 실행 전 `python3 --version` 으로 확인하세요.
{{% /notice %}}

## 의존 라이브러리

```bash
sudo apt update
sudo apt install -y \
  ros-humble-rosbridge-suite \
  ros-humble-robot-state-publisher \
  python3-pip
pip3 install pyyaml
```

- `rosbridge-suite` — 브라우저가 ROS 토픽을 구독하는 WebSocket 서버. **없으면 3D 뷰·카메라·그래프가 모두 비어 있습니다.**
- `robot-state-publisher` — URDF 를 `/tf` 로 방송 (3D 로봇 표시에 필요).
- (선택) **Offline viewer** 는 Lichtblick 웹앱을 임베드합니다. 사용하려면 빌드된 Lichtblick 경로를 `webui.yaml` 의 `lichtblick_dir` (또는 환경변수 `LICHTBLICK_DIR`)로 지정합니다. 쓰지 않으면 해당 페이지만 동작하지 않습니다.

## 설치

```bash
git clone -b release https://github.com/aidin-dohands/aidin_rby1_webui.git aidin_rby1_webui_release
cd aidin_rby1_webui_release
source install/setup.bash          # 셸을 새로 열 때마다 필요
ros2 pkg prefix aidin_rby1_webui   # install 경로가 나오면 정상
```

## 설정 (실행 전 반드시 확인)

동작은 설정 파일 하나로 결정됩니다: `install/share/aidin_rby1_webui/config/webui.yaml`

| 항목 | 위치 | 설명 |
| --- | --- | --- |
| 로봇/장비 IP | `monitor.hosts`, `launchers` | 내부망 주소 |
| SSH 계정 | `launchers` 의 `script`·`via` | 원격 실행 대상 계정 |
| 카메라 토픽 | `visualize.image_topics` | 실제 발행 중인 토픽명 |
| 감시 토픽/노드 | `monitor.topics`, `monitor.nodes` | 대시보드 초록/빨강 판정 대상 |
| MCAP 경로 | `control_server.mcap_dir` | 녹화 파일 폴더 |
| 기능 on/off | 최상단 `features:` | 메뉴·버튼 노출 |

토픽·노드 이름은 실제 시스템에서 `ros2 topic list` / `ros2 node list` 로 확인하는 것이 확실합니다. 설정은 **기동 시 한 번** 읽으므로, 수정 후 launch 를 재시작해야 반영됩니다.

## 실행 및 접속

```bash
source install/setup.bash
ros2 launch aidin_rby1_webui webui.launch.py
```

브라우저에서 **`http://<이 PC 의 IP>:8080`** 으로 접속합니다.

| 포트 | 용도 |
| --- | --- |
| **8080** | 웹 UI (브라우저 접속) |
| 8000 | 백엔드 API (`/api/*`) |
| 8081 | Offline viewer 용 Lichtblick 정적 서버 |
| 9090 | rosbridge WebSocket (브라우저 ↔ ROS) |

다른 PC 에서 접속하려면 방화벽에서 **8080 · 8000 · 9090** (Offline viewer 사용 시 8081 까지) 을 열어야 합니다. 포트는 launch 인자로 바꿀 수 있습니다.

```bash
ros2 launch aidin_rby1_webui webui.launch.py ui_port:=9000 rosbridge_port:=9091
```

> Web UI 는 `/robot_description` 과 `/tf` 가 이미 발행 중이라고 가정합니다 (로봇 제어기 또는 `robot_state_publisher` 가 발행). 3D 로봇이 안 보이면 이 두 가지부터 확인하세요.
