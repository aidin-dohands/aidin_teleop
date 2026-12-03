+++
title = "녹화 절차"
weight = 2
+++

녹화는 [`ros2_mcap_recorder`](https://github.com/aidin-dohands/ros2_mcap_recorder) 패키지의 `dynamic_mcap_recorder` 노드가 담당합니다. 노드를 띄워두고 서비스로 **세션** → **에피소드** 2-단계 구조로 녹화를 제어합니다. 에피소드 녹화는 **기록할 토픽 목록과 함께** 시작합니다 (`~/start_recording`).

## 1. 녹화 노드 기동

통합 bringup(`teleop_bringup.launch.py`)을 실행하면 로거가 함께 기동되므로 보통 따로 띄울 필요가 없습니다. 단독으로 띄울 때는 launch 를 사용합니다.

```bash
ros2 launch aidin_rby1_teleop_bringup logger.launch.py
```

| launch 인자 | 기본값 | 설명 |
| --- | --- | --- |
| `config` | `ros2_mcap_recorder` 의 `config/topics.yaml` | 녹화 대상 토픽 목록 |
| `output_dir` | `~/data/mcap` | 세션 디렉터리를 만들 부모 디렉터리 |
| `image_format` | `compressed` | RealSense color 저장 형식 (`raw` / `compressed`) |

노드를 직접 실행할 수도 있습니다. 이때 `--output-dir` 기본값은 **실행 위치 기준 `./logs`** 로 launch 와 다릅니다.

```bash
ros2 run ros2_mcap_recorder mcap_recorder \
  --config /path/to/topics.yaml \
  --output-dir ~/data/mcap
```

- `--config`: 녹화 대상 토픽 목록 YAML (기본: 패키지의 `config/topics.yaml`). 기본 토픽 구성은 [데이터 포맷 → 기록 대상 토픽](../format/#기록-대상-토픽) 참고.
- `--output-dir`: 세션 디렉터리를 만들 부모 디렉터리 (기본: `./logs`).
- `--image-format`: `raw` / `compressed`. 기본 `topics.yaml` 의 컬러 토픽은 `image_comp/compressed` 라 이 옵션의 적용 대상이 아니므로, 형식을 바꾸려면 `topics.yaml` 을 직접 수정합니다.

토픽 자동 검출이 끝나면 노드 로그에 `모든 타겟 토픽의 타입을 성공적으로 찾았습니다!` 메시지가 출력됩니다.

## 2. 세션 / 에피소드 제어

원격제어 세션 중에는 `aidin_rby1_vive_teleop` 노드가 키보드 `a` / `c` / `b` (또는 발판 페달) 입력에 따라 아래 서비스를 자동으로 호출합니다. 전체 작업 흐름은 [원격제어 → 원격제어 및 녹화 작업 프로세스](../../teleoperation/operation/#원격제어-및-녹화-작업-프로세스) 절을 참고하세요.

| 서비스 | 타입 | 역할 |
| --- | --- | --- |
| `/dynamic_mcap_recorder/session_control` | `std_srvs/SetBool` | `true`: 세션 시작 → `<output-dir>/session_YYYYMMDD_HHMMSS/` 생성, 에피소드 카운터 1로 리셋 / `false`: 세션 종료. 녹화 중이면 에피소드를 먼저 닫음 |
| `/dynamic_mcap_recorder/start_recording` | `ros2_mcap_recorder/StartRecording` | **에피소드 녹화 시작** → 현재 세션 안에 `episode_<N>/` 생성 + MCAP Writer 오픈. 요청한 토픽만 기록 |
| `/dynamic_mcap_recorder/record_control` | `std_srvs/SetBool` | `false`: **에피소드 녹화 종료** + flush 저장 (다음 시작 시 `N+1`) / `true`: config 토픽 전체로 시작 (`start_recording` 에 빈 목록을 보낸 것과 같음) |

### `StartRecording` 서비스

```text
string[] topics          # 이번 에피소드에 기록할 토픽. 비우면 topics.yaml 전체
---
bool success
string message
string episode_path      # 녹화를 시작한 에피소드 디렉터리 (실패 시 빈 문자열)
string[] recording       # 이미 구독 중이라 바로 기록되는 토픽
string[] pending         # 아직 발행자가 없는 토픽 — 발견되는 시점부터 같은 에피소드에 기록
```

- 목록에 든 토픽만 해당 에피소드에 기록됩니다. `topics.yaml` 에 없는 토픽도 넣을 수 있으며, 그때 찾아 구독해 같은 에피소드에 합류시킵니다.
- 끝까지 발행되지 않은 토픽은 녹화 종료 시 에러 로그로 남습니다. 응답의 `pending` 을 확인하세요.
- 원격제어(`aidin_rby1_vive_teleop`)는 Web UI 원격제어 시작 확인창에서 체크한 토픽을 `record_topics` 파라미터로 받아 이 서비스로 보냅니다. 선택이 없으면 빈 목록을 보내 `topics.yaml` 전체를 기록합니다.

수동으로 호출해 디버깅하려면 다음과 같이 사용합니다.

```bash
# 세션 시작
ros2 service call /dynamic_mcap_recorder/session_control std_srvs/srv/SetBool "{data: true}"

# 에피소드 녹화 시작 — 토픽을 골라서
ros2 service call /dynamic_mcap_recorder/start_recording ros2_mcap_recorder/srv/StartRecording \
  "{topics: ['/joint_states', '/camera/head/color/image_comp/compressed']}"
# (topics.yaml 전체로 시작하려면 빈 목록)
ros2 service call /dynamic_mcap_recorder/start_recording ros2_mcap_recorder/srv/StartRecording "{topics: []}"

# 에피소드 녹화 종료
ros2 service call /dynamic_mcap_recorder/record_control  std_srvs/srv/SetBool "{data: false}"

# 세션 종료
ros2 service call /dynamic_mcap_recorder/session_control std_srvs/srv/SetBool "{data: false}"
```

운영 규칙:

- `session_control(True)` 가 호출되지 않은 상태에서 녹화를 시작하면 `success=false` 로 거부됩니다. 이미 녹화 중일 때 다시 시작해도 거부됩니다.
- 같은 세션 안에서 녹화를 시작·종료할 때마다 `episode_1`, `episode_2`, … 순으로 폴더가 생성됩니다.
- 세션 종료 후 다시 `session_control(True)` 를 호출하면 새로운 `session_<timestamp>/` 가 만들어지고 에피소드 카운터는 1로 초기화됩니다.
- 노드를 `Ctrl+C` 로 종료할 때 녹화 중이었다면 자동으로 flush 후 닫힙니다.

## 3. 디렉터리 / 파일 구조

녹화가 끝난 뒤 출력 디렉터리는 다음과 같이 구성됩니다.

```text
~/data/mcap/                        # logger.launch.py 의 output_dir 기본값
└── session_20260524_153000/
    ├── episode_1/
    │   ├── episode_1_0.mcap
    │   └── metadata.yaml
    ├── episode_2/
    │   ├── episode_2_0.mcap
    │   └── metadata.yaml
    └── ...
```

- `session_<YYYYMMDD>_<HHMMSS>/` 는 세션 시작 시각으로 자동 명명되며, 사용자 지정 불가.
- 각 `episode_<N>/` 폴더 안에는 MCAP 파일과 rosbag2 가 생성하는 `metadata.yaml` 이 함께 저장됩니다.
- HDF5 일괄 변환이 끝난 뒤에는 동일 세션 폴더 안에 `dataset.hdf5` 가 추가됩니다 (`bundle` 모드).

## 4. 토픽 화이트리스트 변경

녹화 대상 토픽을 추가·제거하려면 `ros2_mcap_recorder/config/topics.yaml` 을 수정한 뒤 패키지를 재빌드합니다.

```yaml
topics:
  - /joint_states
  - /tf_static
  - /robot_description
  - /camera/head/color/image_raw
  # ...

# 발행자가 TRANSIENT_LOCAL 이 아니어도 시작 stamp 에 한 번 더 기록되도록 강제
latched_topics:
  - /some/custom_latched_topic
```

- `latched_topics` 에 명시된 토픽은 녹화 시작 시점 stamp 로 한 번 더 기록되므로 변환기에서 항상 첫 행에 잡힙니다.
- `topics.yaml` 에 없는 토픽은 MCAP 에 기록되지 않습니다 — 변환에서 필요한 토픽은 모두 포함시키세요.

자세한 QoS 자동 검출·latched 처리·HDF5/LeRobot 변환 매핑은 [`ros2_mcap_recorder`](https://github.com/aidin-dohands/ros2_mcap_recorder) README 를 참고하세요.
