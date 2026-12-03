+++
title = "데이터 플로우 / 네트워크"
weight = 3
+++

## 데이터 플로우 (런타임)

```
VIVE Tracker ─┐
MANUS Glove ──┼─▶ Teleop PC ──ROS2──▶ RBY1 + AIDIN Hand Gen2
Meta Quest  ──┘                 │
                                └─▶ MCAP Recorder ─▶ /data/raw/*.mcap
```

## 데이터 플로우 (오프라인)

```
*.mcap ──▶ MCAP→HDF5 변환기 ──▶ *.hdf5 (학습 데이터셋)
```

## 네트워크 토폴로지

- **유선**: Teleop PC ↔ RBY1 (Gigabit, 고정 IP 권장)
- **Wi-Fi (5GHz/Wi-Fi 6)**: Meta Quest 스트리밍 전용 SSID 분리 권장
- **USB**: VIVE 베이스 동기화(케이블), MANUS 동글
- **CAN-FD**: RBY1 UPC ↔ AIDIN Hand Gen2 (손당 버스 1개, PCAN-USB FD → UPC `can2` · `can3`)

## 시스템 하드웨어 간 네트워크 기본 설정

| 장비 | IP 주소 | ID / PW |
| --- | --- | --- |
| RBY1 RPC | `192.168.30.1` | — |
| 공유기 | `192.168.2.1` | `admin` / `admin` |
| Meta Quest 3 | `192.168.2.6` | — |
| RBY1 UPC | `192.168.2.21` | `nvidia` / `nvidia` |
| Teleop PC | `192.168.2.31` | `cobot-ai` / `a` |
| 스트리밍 PC (NVIDIA Jetson) | `192.168.2.41` | `nvidia` / `nvidia` |

- **RBY1 RPC**: Rainbow Robotics 측 내부 실시간 제어기.
- **RBY1 UPC**: 사용자 PC 와 직접 통신하는 RBY1 측 상위 PC.
- **Teleop PC**: 사용자(작업자) 측 워크스테이션. ROS 2 노드와 텔레오퍼레이션 / 데이터 수집 파이프라인이 실행되는 메인 호스트
- **스트리밍 PC (NVIDIA Jetson)**: ZED·RealSense 카메라가 연결된 보드. `camera_launch.sh` 로 카메라 노드를 구동하고 ZED 스테레오 SBS 영상을 **RTP / H.264 over UDP (포트 5600)** 로 송출

> 모든 호스트는 같은 `192.168.2.0/24` 서브넷에 고정 IP 로 묶이며, ROS 2 통신이 정상 동작하려면 양 호스트의 `ROS_DOMAIN_ID`(default: 1) 와 `RMW_IMPLEMENTATION`(`rmw_zenoh_cpp`) 이 동일해야 합니다. 자세한 설정은 [통신 설정](../../software-install/configuration/) 을 참고하세요.
