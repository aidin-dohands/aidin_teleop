+++
title = "데이터 포맷"
weight = 1
+++

## 

| 포맷 | 역할 | 이유 |
| --- | --- | --- |
| **MCAP** | Raw 기록 | ROS2 네이티브, 토픽 다양성·시간 정렬·스트리밍 친화 |
| **HDF5** | 학습용 데이터셋 | 랜덤 액세스, 청크/압축, NumPy/PyTorch 친화 |


## 기록 대상 토픽

녹화 대상은 `ros2_mcap_recorder/config/topics.yaml` 의 토픽 화이트리스트에 따라 결정됩니다. 기본 구성의 토픽은 다음과 같습니다.

### TF / 모델 / 관절 상태

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/tf` | `tf2_msgs/TFMessage` | 동적 TF |
| `/tf_static` | `tf2_msgs/TFMessage` | 정적 TF (latched) |
| `/robot_description` | `std_msgs/String` | URDF (latched) |
| `/joint_states` | `sensor_msgs/JointState` | 전체 관절 상태 |

### 입력 디바이스

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/hmd_pose` | `geometry_msgs/PoseStamped` | Meta Quest HMD 머리 자세 |
| `/tracker/left_hand/pose` | `geometry_msgs/PoseStamped` | 작업자 좌 손목 트래커 — 원격제어 입력 (REP-103 world · 몸 축) |
| `/tracker/right_hand/pose` | `geometry_msgs/PoseStamped` | 작업자 우 손목 트래커 — 원격제어 입력 |
| `/tracker/waist/pose` | `geometry_msgs/PoseStamped` | 작업자 허리 트래커 (기준 좌표계) — 원격제어 입력 |
| `/vive/{left_hand,right_hand,waist}/pose` | `geometry_msgs/PoseStamped` | `vt_ros2` 원본 포즈 (OpenVR Y-up 좌표계) |
| `/vive/{left_hand,right_hand}/twist` | `geometry_msgs/TwistStamped` | `vt_ros2` 원본 속도 (좌·우 손목) |

> `/tracker/*/pose` 는 `tracker_bridge` 가 `vt_ros2` 원본(`/vive/*`)을 REP-103 좌표계로 변환한 값으로, 원격제어가 실제로 사용한 입력입니다. 부착 위치·토픽 구성은 [하드웨어 설정 → VIVE Tracker](../../hardware-setup/vive-tracker/#토픽-구성) 참고.

{{% notice style="note" title="구 트래커 토픽" %}}
이전 드라이버(`vive_tracker_ros2`)로 녹화한 데이터에는 `/vive_{left,right,waist}/vive_tracker_ros/raw_pose` (`nav_msgs/Odometry`)가 들어 있습니다. `aidin_rby1_vive_teleop` 의 `vive_replay` 는 새 토픽이 없으면 이 구 토픽을 변환해 재생합니다.
{{% /notice %}}

{{% notice style="note" title="HMD 토픽 이름" %}}
`topics.yaml` 의 항목은 `/hmd_pose` 이지만, 현재 텔레옵 스택이 실제로 사용하는 HMD 자세 토픽은 `/vr/hmd_pose` 입니다 (`vr_controller.py` 의 `hmd_pose_topic` 기본값). HMD 자세를 녹화하려면 `topics.yaml` 의 해당 항목을 `/vr/hmd_pose` 로 맞춰야 합니다.
{{% /notice %}}

### 카메라 — RealSense (Head / Wrist L / Wrist R)

컬러는 `realsense2_camera` 의 `/compressed`(페이로드가 비어 있음) 가 아니라 `rs_republish.launch.py` 가 재발행하는 실제 JPEG 스트림 **`image_comp/compressed`** 를 기록합니다.

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/camera/head/color/camera_info` | `sensor_msgs/CameraInfo` | 머리 컬러 intrinsic |
| `/camera/head/color/image_comp/compressed` | `sensor_msgs/CompressedImage` | 머리 컬러 (JPEG) |
| `/camera/head/depth/camera_info` | `sensor_msgs/CameraInfo` | 머리 depth intrinsic |
| `/camera/left/color/camera_info` | `sensor_msgs/CameraInfo` | 좌 손목 컬러 intrinsic |
| `/camera/left/color/image_comp/compressed` | `sensor_msgs/CompressedImage` | 좌 손목 컬러 (JPEG) |
| `/camera/left/depth/camera_info` | `sensor_msgs/CameraInfo` | 좌 손목 depth intrinsic |
| `/camera/right/color/camera_info` | `sensor_msgs/CameraInfo` | 우 손목 컬러 intrinsic |
| `/camera/right/color/image_comp/compressed` | `sensor_msgs/CompressedImage` | 우 손목 컬러 (JPEG) |
| `/camera/right/depth/camera_info` | `sensor_msgs/CameraInfo` | 우 손목 depth intrinsic |

{{% notice style="note" title="raw depth 는 기본 녹화 목록에서 제외됩니다" %}}
`/camera/*/depth/image_rect_raw` 는 대역폭이 커서 기본 `topics.yaml` 에 포함되지 않습니다 (`camera_info` 만 intrinsic 복원용으로 남겨 둠). 따라서 변환 시 depth 항목(`obs/image_head_depth`, LeRobot `head_depth`)은 경고와 함께 스킵됩니다. depth 를 학습에 쓰려면 `topics.yaml` 에 해당 토픽을 추가한 뒤 다시 녹화하세요.
{{% /notice %}}

### 카메라 — ZED 스테레오 (Head)

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/zed/zed_node/left/color/rect/image/compressed` | `sensor_msgs/CompressedImage` | ZED 좌 rectified 컬러 (JPEG) |
| `/zed/zed_node/left/color/rect/image/camera_info` | `sensor_msgs/CameraInfo` | ZED 좌 intrinsic |
| `/zed/zed_node/right/color/rect/image/compressed` | `sensor_msgs/CompressedImage` | ZED 우 rectified 컬러 (JPEG) |
| `/zed/zed_node/right/color/rect/image/camera_info` | `sensor_msgs/CameraInfo` | ZED 우 intrinsic |

### 로봇 상태 — 포즈 브로드캐스터

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/torso_pose_broadcaster/pose` | `geometry_msgs/PoseStamped` | 토르소 자세 |
| `/left_eef_pose_broadcaster/pose` | `geometry_msgs/PoseStamped` | 좌 EE 자세 |
| `/right_eef_pose_broadcaster/pose` | `geometry_msgs/PoseStamped` | 우 EE 자세 |

### 힘/토크 — FT 브로드캐스터

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/left_wrist_ft_sensor_broadcaster/wrench` | `geometry_msgs/WrenchStamped` | 좌 손목 6-DoF FT |
| `/right_wrist_ft_sensor_broadcaster/wrench` | `geometry_msgs/WrenchStamped` | 우 손목 6-DoF FT |

> AIDIN Hand Gen2 에는 손가락 F/T 센서가 없습니다. 손의 접촉 정보는 아래 [핸드 상태 — AIDIN Hand Gen2](#핸드-상태--aidin-hand-gen2) 의 촉각 배열로 기록합니다.

### 컨트롤러 명령

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/aidin_rby1_joint_controller/joint_state_command` | `sensor_msgs/JointState` | 관절-공간 직접 명령 (팔·토르소·머리) |
| `/aidin_rby1_bimanual_controller/pose_array_command` | `geometry_msgs/PoseArray` | 좌 EE / 우 EE / 토르소 명령 |
| `/aidin_rby1_mobile_controller/cmd_vel_unstamped` | `geometry_msgs/Twist` | 모바일 베이스 속도 명령 |
| `/aidin_rby1_mobile_controller/odom` | `nav_msgs/Odometry` | 모바일 베이스 오도메트리 |
| `/aidin_rby1_joint_controller/command_interfaces` | — | 컨트롤러 → 하드웨어 인터페이스 chained 명령 |

### 손가락 관절 명령 — AIDIN Hand Gen2

Gen2 손가락 목표값은 별도 토픽이 아니라 팔·허리와 같은 **`/aidin_rby1_joint_controller/joint_state_command`** (`sensor_msgs/JointState`) 로 들어옵니다. `manus_to_aidin_gen2.py` 가 양손 active 관절 32 개(손당 16)를 한 메시지에 담아 보내고, 컨트롤러는 **관절 이름으로** 매칭합니다. 손이 하나만 연결되어 있으면 그 손의 이름만 실립니다.

| 필드 | 내용 |
| --- | --- |
| `name` | `{side}_thumb_joint0~3`, `{side}_{index,middle,ring,baby}_joint1~3` (손당 16) |
| `position` | 목표 관절 각도 [rad] |

관절 이름 규칙과 전체 목록은 [시스템 구조 → 소프트웨어](../../architecture/software/#aidin-hand-gen2-손-손당-21-관절--active-16--passive-5-좌우-합-42) 참고.

### 핸드 상태 — AIDIN Hand Gen2

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/left_hand_state_broadcaster/hand_state` | `aidin_hand2_msgs/HandState` | 좌 핸드 관측 스냅샷 (컨트롤러 주기 200 Hz) |
| `/right_hand_state_broadcaster/hand_state` | `aidin_hand2_msgs/HandState` | 우 핸드 관측 스냅샷 |
| `/left_diagnostics_broadcaster/hand_diagnostics` | `aidin_hand2_msgs/HandDiagnostics` | 좌 lifecycle · homing · fault (20 Hz) |
| `/right_diagnostics_broadcaster/hand_diagnostics` | `aidin_hand2_msgs/HandDiagnostics` | 우 lifecycle · homing · fault (20 Hz) |

`aidin_hand2_msgs/HandState` 주요 필드:

| 필드 | 타입 | 내용 |
| --- | --- | --- |
| `joint_position` | `float64[21]` | 관절 각도 [rad] (passive `*_joint4` 포함) |
| `actuator_position` / `actuator_velocity` / `actuator_current` | `int32[16]` / `int32[16]` / `int16[16]` | encoder count / rpm / mA |
| `tactile_{thumb,index,middle,ring,baby}` | `int32[17]` ×5 | 손가락 촉각 (무단위 raw, bias 설정 시 bias 와의 차이) |
| `tactile_palm1_upper` / `tactile_palm1_lower` / `tactile_palm2` | `int32[20]` / `int32[20]` / `int32[18]` | 손바닥 촉각 |
| `command_state` | `CommandState` | 이번 cycle 에 적용된 명령 (입력 모드 · 목표값 · 명령 경로) |

> 촉각 센서 번호와 배열 인덱스 대응은 제조사 문서 [Specification → Tactile 센서](https://github.com/aidinrobotics/aidin-hand2-ros2/blob/main/docs/ko/01_specification.md#3-tactile-센서) 를 참고하세요. 녹화 전에 `/{side}_hand_control/set_tactile_bias` 로 무부하 상태를 0 으로 잡아 두면 세션 간 비교가 쉬워집니다.

{{% notice style="warning" title="녹화기 설정 갱신 필요" %}}
현재 `ros2_mcap_recorder` 의 `config/topics.yaml` 과 `config/mcap_to_hdf5.yaml` 은 **아직 Tesollo DG5F 기준**입니다 (`/tesollo_dg5f_*_pid_controller/reference`, 손당 20 DoF). Gen2 로 수집하려면 다음을 반영해야 합니다.

- `topics.yaml` 에 `/{left,right}_hand_state_broadcaster/hand_state` 와 `/{left,right}_diagnostics_broadcaster/hand_diagnostics` 추가 (`/aidin_rby1_joint_controller/joint_state_command` 는 이미 포함)
- `mcap_to_hdf5.yaml` 의 `joint_hand_L/R` 관절 이름을 Gen2 이름으로 교체하고, `action_hand_L/R` 을 `joint_state_command` 에서 손 관절 이름으로 뽑도록 변경
- 촉각 배열을 HDF5 로 내보내는 매핑 추가
{{% /notice %}}

### 하드웨어 인터페이스 명령 echo

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/rby1_hw_node/joint_commands` | `sensor_msgs/JointState` | RBY1 HW 인터페이스에 적용된 관절 명령 |
| `/rby1_hw_node/wheel_velocity_commands` | — | RBY1 HW 인터페이스에 적용된 휠 속도 명령 |

> 토픽을 추가·제거하려면 `ros2_mcap_recorder/config/topics.yaml` 을 수정하고 패키지를 재빌드하세요. 자세한 latched 처리·QoS 자동 검출 동작은 [`ros2_mcap_recorder`](https://github.com/aidin-dohands/ros2_mcap_recorder) README 를 참고합니다.

## HDF5 스키마

`ros2_mcap_recorder` 의 `convert_session_to_hdf5` / `convert_mcap_to_hdf5` 변환기는 RoboMimic 호환 구조로 HDF5 를 생성합니다. 한 파일에 여러 에피소드가 `demo_0`, `demo_1`, … 그룹으로 누적됩니다.

```text
dataset.hdf5
└── data/                                 # attrs: total, env_args, ...
    └── demo_0/                           # attrs: num_samples, model_file, task_description, init_state, ...
        ├── actions/                      # 명령 스트림 (source 별로 분리 저장)
        │   ├── action_joint               # (N, J)   joint_state_command (팔·토르소·머리)
        │   ├── action_pose                # (N, 7*K) pose_array_command
        │   ├── action_hand_L              # (N, 16)  Gen2 좌 손가락 명령 (active 16)
        │   ├── action_hand_R              # (N, 16)  Gen2 우 손가락 명령 (active 16)
        │   │     attrs: description, field, dof_names, joint_names, units, source_topic
        │   ├── action_twist               # (N, 6)   cmd_vel_unstamped
        │   ├── command_joint              # (N, J)   command_interfaces (HW 전달값)
        │   └── command_wheel              # (N, 2)   wheel_velocity_commands
        ├── actions_vec                   # (N, A)        attrs: layout, sources, source_dims
        ├── states                        # (N, S)        attrs: layout, sources, source_dims
        ├── rewards                       # (N,)
        ├── dones                         # (N,)
        └── obs/
            │  # ── 관절 (proprioception) ──
            ├── joint_arm_L                # (N, 7)
            ├── joint_arm_R                # (N, 7)
            ├── joint_hand_L               # (N, 21)  Gen2 21 관절 (left_*_joint*, passive 포함)
            ├── joint_hand_R               # (N, 21)  Gen2 21 관절 (right_*_joint*, passive 포함)
            ├── joint_head                 # (N, 2)
            ├── joint_torso                # (N, 6)
            │     attrs: description, field, joint_names, units, source_topic
            │
            │  # ── 포즈 ──
            ├── pose_eef_L                 # (N, 7)
            ├── pose_eef_R                 # (N, 7)
            ├── pose_torso                 # (N, 7)
            ├── pose_hmd                   # (N, 7)
            │     attrs: description, layout="x,y,z,qx,qy,qz,qw", frame_id, source_topic
            │
            │  # ── 모바일 베이스 ──
            ├── odom_base                  # (N, 7)
            │     attrs: description, layout, frame_id, child_frame_id, source_topic
            │
            │  # ── 힘/토크 ──
            ├── wrench_arm_L               # (N, 6)
            ├── wrench_arm_R               # (N, 6)
            ├── wrench_wrist_L             # (N, 6)
            ├── wrench_wrist_R             # (N, 6)
            │     attrs: description, layout="fx,fy,fz,tx,ty,tz", units, frame_id, source_topic
            │
            │  # ── 카메라 ──
            ├── image_head_color           # (N, H, W, 3)
            ├── image_head_depth           # (N, H, W)
            ├── image_stereo_L             # (N, H, W, 3)
            ├── image_stereo_R             # (N, H, W, 3)
            ├── image_wrist_L_color        # (N, H, W, 3)
            └── image_wrist_R_color        # (N, H, W, 3)
                  attrs: description, height, width, channels, encoding,
                         fps, frame_id, intrinsics_K, distortion, source_topic
```

### 손가락 명령 열 구성

위 트리의 손 항목 차원(`action_hand_*` 16, `joint_hand_*` 21)은 Gen2 기준 **목표 레이아웃**입니다. 녹화기 매핑이 갱신되기 전까지 실제 변환 결과는 [녹화기 설정 갱신 필요](#핸드-상태--aidin-hand-gen2) 상태를 따릅니다. 변환 후에는 `actions_vec` · `states` 의 `layout` / `source_dims` attribute 로 실제 열 구성을 반드시 확인하세요.

| 항목 | 값 |
| --- | --- |
| shape | `(N, 16)` — 손당 active 16 DoF |
| 열 순서 | 매핑 YAML 의 이름 순서로 **고정** (thumb 0~3 → index 1~3 → middle 1~3 → ring 1~3 → baby 1~3 권장) |
| 단위 | `rad` |
| attrs | `joint_names` 에 열별 관절 이름 기록 |

- 이름 목록에 있으나 메시지에 없는 관절은 경고와 함께 `0` 으로 채워집니다.
- Tesollo DG5F(손당 20 DoF)로 수집한 기존 데이터와는 손 차원·관절 의미가 다르므로 **같은 데이터셋에 섞지 마세요.**

### 네이밍 규칙

| 모달리티 | 접두사 | 형식 | 예 |
| --- | --- | --- | --- |
| 관절 상태 | `joint_` | `joint_<part>[_<side>]` | `joint_arm_L`, `joint_torso` |
| 포즈 | `pose_` | `pose_<part>[_<side>]` | `pose_eef_R`, `pose_hmd` |
| 힘/토크 | `wrench_` | `wrench_<part>_<side>` | `wrench_wrist_L` |
| 이미지 | `image_` | `image_<location>[_<side>]_<stream>` | `image_head_color`, `image_head_depth` |
| 오도메트리 | `odom_` | `odom_<part>` | `odom_base` |
| 명령 (사용자 입력) | `action_` | `action_<part>[_<side>]` | `action_hand_L`, `action_joint` |
| 명령 (HW 전달값) | `command_` | `command_<part>` | `command_joint`, `command_wheel` |

- `<side>`: `L` / `R`
- `<part>`: `arm`, `hand`, `head`, `torso`, `wrist`, `base`
- `<stream>`: `color`, `depth`, (필요 시) `ir`, `disparity`

### 공통 attribute

모든 dataset 에 다음이 공통으로 부여됩니다.

- `description` *(str)* — 한 줄 설명
- `source_topic` *(str)* — 원본 ROS 2 토픽
- `source_msg_type` *(str)* — 원본 메시지 타입 (예: `sensor_msgs/JointState`)
- `time_unit` *(str)* — `"ns"` / `"s"` 등

> 모달리티별 추가 attribute, `mcap_to_hdf5.yaml` 매핑 규칙(`joint_groups`, `poses`, `wrenches`, `command_streams`, `concat` 으로 `actions_vec`/`states` 생성), LeRobot 출력 포맷은 [`ros2_mcap_recorder`](https://github.com/aidin-dohands/ros2_mcap_recorder) README §3-3, §3-4 를 참고하세요.

## 변환 도구

변환기는 모두 `ros2_mcap_recorder` 패키지가 제공합니다.

```bash
# 세션 일괄 변환 (권장) — 최신 session_* 자동 선택, <session>/dataset.hdf5 에 demo_* 누적
ros2 run ros2_mcap_recorder convert_session_to_hdf5

# 단일 MCAP → HDF5
ros2 run ros2_mcap_recorder convert_mcap_to_hdf5 \
    --mcap ~/data/mcap/session_<ts>/episode_1/episode_1_0.mcap \
    --out  ~/data/mcap/session_<ts>/episode_1/dataset_demo_0.hdf5

# 단일 MCAP → LeRobot 데이터셋
ros2 run ros2_mcap_recorder convert_mcap_to_lerobot \
    --mcap       ~/data/mcap/session_<ts>/episode_1/episode_1_0.mcap \
    --output-dir ~/data/mcap/session_<ts>/lerobot_dataset_ep0 \
    --episode-index 0
```

매핑 규칙은 패키지의 `config/mcap_to_hdf5.yaml` · `config/mcap_to_lerobot.yaml` 에 정의되어 있으며 `--config` 로 다른 파일을 지정할 수 있습니다. 전체 절차는 [후처리 및 검증](../../data-collection/postprocessing/) 을 참고하세요.
