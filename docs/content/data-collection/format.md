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
| `/vive_left/vive_tracker_ros/raw_pose` | `nav_msgs/Odometry` | 작업자 좌 손목 트래커 (자세 + twist) |
| `/vive_right/vive_tracker_ros/raw_pose` | `nav_msgs/Odometry` | 작업자 우 손목 트래커 (자세 + twist) |
| `/vive_waist/vive_tracker_ros/raw_pose` | `nav_msgs/Odometry` | 작업자 허리 트래커 (기준 좌표계) |

> Vive 트래커는 캘리브레이션 전 단계인 `raw_pose` 를 기록합니다. 부착 위치·용도는 [하드웨어 설정 → Vive Tracker](../../hardware-setup/vive-tracker/#부착-위치) 참고.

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
| `/left_ft_sensor_broadcaster/wrench` | `sensor_msgs/MultiDOFJointState` | 좌 손가락 FT (5 손가락 묶음) |
| `/right_ft_sensor_broadcaster/wrench` | `sensor_msgs/MultiDOFJointState` | 우 손가락 FT (5 손가락 묶음) |

### 컨트롤러 명령

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/aidin_rby1_joint_controller/joint_state_command` | `sensor_msgs/JointState` | 관절-공간 직접 명령 (팔·토르소·머리) |
| `/aidin_rby1_bimanual_controller/pose_array_command` | `geometry_msgs/PoseArray` | 좌 EE / 우 EE / 토르소 명령 |
| `/aidin_rby1_mobile_controller/cmd_vel_unstamped` | `geometry_msgs/Twist` | 모바일 베이스 속도 명령 |
| `/aidin_rby1_mobile_controller/odom` | `nav_msgs/Odometry` | 모바일 베이스 오도메트리 |
| `/aidin_rby1_joint_controller/command_interfaces` | — | 컨트롤러 → 하드웨어 인터페이스 chained 명령 |

### 손가락 관절 명령 — Tesollo DG5F

손가락 목표값은 팔 명령과 분리되어, ros2_control `pid_controller` 의 **reference 토픽** 으로 들어옵니다. 손당 20 DoF (손가락 5개 × 관절 4개) 입니다.

| 토픽 | 메시지 | 비고 |
| --- | --- | --- |
| `/tesollo_dg5f_left_pid_controller/reference` | `control_msgs/MultiDOFCommand` | 좌 손가락 명령 (DG5F 20 DoF) |
| `/tesollo_dg5f_right_pid_controller/reference` | `control_msgs/MultiDOFCommand` | 우 손가락 명령 (DG5F 20 DoF) |

`control_msgs/MultiDOFCommand` 구조:

| 필드 | 타입 | 내용 |
| --- | --- | --- |
| `dof_names` | `string[]` | DoF 이름 배열 (`lj_dg_1_1` … `lj_dg_5_4`) |
| `values` | `float64[]` | 목표 **위치** [rad] — 기록·변환의 기본 필드 |
| `values_dot` | `float64[]` | 목표 **속도** [rad/s] — 위치만 추종하는 컨트롤러는 비워서 발행 |

DoF 이름 규칙은 `/joint_states` 의 손 관절 이름과 동일합니다 (`{l,r}j_dg_<f>_<j>`).

- `l`/`r` = 좌/우, `<f>` = 손가락 (1 엄지 · 2 검지 · 3 중지 · 4 약지 · 5 소지)
- `<j>` = 관절 (1 벌림 · 2 MCP 굽힘 · 3 PIP 굽힘 · 4 DIP 굽힘)
- 예: `lj_dg_1_2` = 왼손 엄지 MCP, `rj_dg_3_4` = 오른손 중지 DIP

전체 관절 목록은 [시스템 구조 → 소프트웨어](../../architecture/software/#tesollo-dg5f-손-손당-20-dof-좌우-합-40) 참고.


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
        │   ├── action_hand_L              # (N, 20)  DG5F 좌 손가락 명령
        │   ├── action_hand_R              # (N, 20)  DG5F 우 손가락 명령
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
            ├── joint_hand_L               # (N, 20)  DG5F 20 DoF (lj_dg_*)
            ├── joint_hand_R               # (N, 20)  DG5F 20 DoF (rj_dg_*)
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

`actions/action_hand_L` · `action_hand_R` 은 `mcap_to_hdf5.yaml` 의 `command_streams` 항목 중 `kind: multi_dof_command` 로 변환된 결과입니다.

| 항목 | 값 |
| --- | --- |
| shape | `(N, 20)` — 손당 20 DoF |
| 열 순서 | 매핑 YAML 의 `dof_names` 순서로 **고정** (비우면 메시지의 `dof_names` 순서) |
| `field` | `values`(위치, 기본) 또는 `values_dot`(속도) |
| 단위 | `rad` (`values_dot` 은 `rad/s`) |
| attrs | `dof_names` / `joint_names` 에 열별 DoF 이름 기록 (관절 상태 dataset 과 attr 이름 통일) |

- `dof_names` 목록에 있으나 메시지에 없는 이름은 경고와 함께 `0` 으로 채워집니다.
- 위치만 추종하는 컨트롤러에서 `field: values_dot` 을 뽑으면 `values` 폭에 맞춘 0 행렬이 나옵니다.
- 손가락 reference 토픽이 MCAP 에 없으면 경고만 남기고 해당 항목을 건너뛰므로, `actions_vec` 폭이 40 만큼 줄어듭니다. 변환 후 `actions_vec` 의 `layout` / `source_dims` attribute 로 확인하세요.

LeRobot 포맷으로 변환하는 경우 두 손가락 명령은 `mcap_to_lerobot.yaml` 의 `action.sources` 를 통해 `action` 벡터 뒤에 20 열씩 concat 되고, 각 열의 DoF 이름이 `meta/info.json` 의 `features["action"].names` 에 그대로 기록됩니다 (`field: values_dot` 이면 이름에 `_values_dot` 접미사가 붙습니다).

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
