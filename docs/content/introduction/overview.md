+++
title = "시스템 개요"
weight = 1
+++

## 한눈에 보기

### 원격제어 워크플로우

![Teleop Workflow](/images/teleop_workflow.png)

## 구성 요소 요약

- **휴머노이드 로봇**: Rainbow Robotics **RBY1**
- **엔드이펙터**: AIDIN Hand Gen2 다지 로봇 핸드 (손당 21 DoF = active 16 + passive 5, 촉각 센서 143점)
- **상체 위치 추적**: HTC **VIVE Tracker** (양 손목, 허리)
- **손가락 모션**: **MANUS Glove**
- **1인칭 시점 / 머리 자세**: **Meta Quest** 시리즈 (스트리밍 영상 + Head pose)

## 원격제어 → 데이터 수집 파이프라인

작업자가 착용한 트래킹 장비 입력을 로봇으로 송출해 원격제어하고, 그 과정의 모든 ROS2
토픽을 기록해 학습에 사용할 수 있는 데이터셋으로 변환하는 흐름입니다.

```text
원격제어 → MCAP(raw) → HDF5 데이터셋
```

| 단계 | 수행 | 산출물 |
|---|---|---|
| 1. 원격제어 | 작업자가 HMD·글로브·트래커를 착용하고 로봇을 직접 조종 | 실시간 ROS2 토픽 (관절·포즈·이미지) |
| 2. 데이터 기록 | 작업 중 모든 토픽을 MCAP 으로 저장 (세션 → 에피소드) | `*.mcap` (raw 데이터) |
| 3. 데이터 변환 | MCAP 을 RoboMimic 스타일 공통 HDF5 로 변환 | `dataset.hdf5` |

단계별 상세 절차는 [데이터 수집](../../data-collection/) 챕터에서 확인하세요.
