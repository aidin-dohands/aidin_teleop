+++
title = "RBY1 + AIDIN Hand Gen2 조립"
weight = 1
+++

RBY1 양 손목에 [AIDIN Hand Gen2](../../architecture/hardware/#aidin-hand-gen2) (좌·우 각 1개)를 장착합니다. Gen2 는 **손 하나당 CAN-FD 버스 하나**로 통신하므로, 손마다 USB to CAN FD adapter 1개와 DC 12 V 전원이 필요합니다. 본 시스템에서 양손은 UPC 의 **`can2` · `can3`** 을 사용합니다.

> 핸드 단품의 구성품·마운트·배선 상세는 제조사 문서 [aidin-hand2-ros2 → Hardware setup](https://github.com/aidinrobotics/aidin-hand2-ros2/blob/main/docs/ko/02_hardware_setup.md) 을 기준으로 합니다. 이 페이지는 RBY1 에 붙일 때 필요한 내용만 정리합니다.

## 준비물 (손당)

| 항목 | 규격 | 비고 |
| --- | --- | --- |
| AIDIN Hand Gen2 | Captive cable 300 mm 일체형 | 좌/우 각 1 |
| Extension cable | 3000 mm, `MR30-FB` · `204532-0201` 커넥터 | 핸드에 동봉 |
| 마운팅 어댑터 · 평행 핀 · 볼트 | Ø63 × 8.9 mm 어댑터, Ø6 핀, M6 × 12 ×4, M3 × 6 ×8 | 핸드에 동봉 |
| 전원 공급기 | DC 12 V (10 A 급 권장) | |
| USB to CAN FD adapter | 권장 PEAK PCAN-USB FD (`peak_usb` 드라이버) | 손마다 1개 → UPC 에서 `can2` / `can3` 으로 잡힘 |
| 종단저항 | 120 Ω | 손마다 1개 (adapter 쪽) |

## 조립 순서

1. RBY1 양 손목 플랜지에서 기본 그리퍼 제거 — [Rainbow Robotics 공식 가이드: Detaching Guide](https://rainbowrobotics.github.io/rby1-dev/maintenance/detaching_guide_prev.html) 절차를 따를 것
2. 마운팅 어댑터 체결 — 손목(`link_*_arm_6`) 플랜지 핀 구멍에 평행 핀을 끼우고, 어댑터를 핀에 맞춰 놓은 뒤 M6 × 12 볼트 4개로 고정
3. 핸드 체결 — 핸드 손목부를 어댑터에 끼우고 옆면을 M3 × 6 볼트 8개로 고정

   {{% notice style="note" title="좌/우 구분" %}}
   좌·우 핸드는 서로 다른 모델입니다. 왼손은 왼쪽 손목에, 오른손은 오른쪽 손목에 장착하세요. 소프트웨어는 CAN ID 로 좌/우를 구분합니다 (왼손 `0x2xx`, 오른손 `0x1xx`).
   {{% /notice %}}

4. 케이블 체결 — Captive cable 의 `MR30-M` ↔ Extension cable 의 `MR30-FB`, `214525-2021` ↔ `204532-0201` 을 연결
5. 케이블 라우팅 (어깨 → 팔뚝 → 손목)
6. Extension cable 끝단 배선 — **전원 공급기 출력을 끈 상태에서** 진행

   | 신호 | 선 색 | 연결 대상 |
   | --- | --- | --- |
   | `V+` | 빨강 | 전원 공급기 `+` |
   | `FG` | 흰색 | 프레임 접지 |
   | `V-` | 검정 | 전원 공급기 `-` |
   | `CANH` | 노랑 | CAN adapter `CAN_H` |
   | `CANL` | 초록 | CAN adapter `CAN_L` |

7. CAN 종단 — 핸드 안에 120 Ω 이 내장되어 있으므로 **adapter 쪽 `CAN_H`–`CAN_L` 사이에만** 120 Ω 을 하나 더 연결
8. CAN adapter 를 RBY1 UPC 의 USB 포트에 연결 (좌/우 각각 다른 adapter)

{{% notice style="warning" title="종단저항 확인" %}}
전원을 켜기 전에 `CANH`–`CANL` 사이 저항이 **약 60 Ω** 인지 측정하세요. 약 40 Ω 이면 종단저항이 하나 더 들어간 것이므로 adapter 의 내장 종단저항을 끕니다.
{{% /notice %}}

## 장착 위치 (URDF)

Gen2 는 RBY1 의 손목 커넥터 스택을 거치지 않고 `link_{left,right}_arm_6` 플랜지에 바로 장착됩니다. URDF 의 기본 장착 자세는 다음과 같습니다 (`aidin_rby1_description` 의 `hand_dispatcher.xacro`).

| 항목 | 좌 | 우 |
| --- | --- | --- |
| parent | `link_left_arm_6` | `link_right_arm_6` |
| xyz [m] | `0 0 -0.126` | `0 0 -0.126` |
| rpy [rad] | `0 3.14159 1.5708` | `0 3.14159 -1.5708` |

> 어댑터가 최종 확정 전이라 장착 자세는 launch 인자(`left_hand_xyz` / `left_hand_rpy` 등)로 바꿀 수 있게 되어 있습니다. 바꿀 때는 `aidin_rby1_description` 과 `aidin_rby1_controller` 의 launch 기본값을 함께 맞추세요.

## UPC 의 CAN-FD 설정

UPC 의 CAN 인터페이스 배정은 다음과 같습니다.

| 이름 | 장치 | 용도 |
| --- | --- | --- |
| `can0` / `can1` | UPC 온보드 CAN (`mttcan`, udev 로 이름 고정) | **핸드용 아님** |
| `can2` / `can3` | PEAK PCAN-USB FD ×2 (`peak_usb`) | **AIDIN Hand Gen2 좌·우** |

CAN 인터페이스는 부팅 시 `DOWN` 상태이고 비트레이트도 설정되지 않습니다. 핸드가 붙은 `can2` · `can3` 을 **arbitration 1 Mbit/s / data 5 Mbit/s** 로 올려야 합니다.

```bash
for i in can2 can3; do
  sudo ip link set $i down 2>/dev/null || true
  sudo ip link set $i type can \
    bitrate 1000000 sample-point 0.875 sjw 10 \
    dbitrate 5000000 dsample-point 0.875 dsjw 2 \
    fd on restart-ms 100
  sudo ip link set $i up
  sudo ip link set $i txqueuelen 1000
done
```

재부팅마다 자동으로 올리려면 `aidin_rby1_hardware` 의 [`tools/canfd/`](https://github.com/aidin-dohands/aidin_rby1_hardware/tree/main/tools/canfd) 에 있는 udev 규칙과 `canfd@.service` 를 설치합니다. 절차는 [`docs/aidin_hand_gen2_setup.md`](https://github.com/aidin-dohands/aidin_rby1_hardware/blob/main/docs/aidin_hand_gen2_setup.md) 를 참고하세요.

{{% notice style="note" title="PCAN-USB FD 두 개를 쓸 때" %}}
PCAN-USB FD 두 개는 시리얼 번호까지 같아 **USB 포트 경로로만 구분**됩니다. adapter 를 다른 포트에 꽂으면 `can2` / `can3` 의 순서가 바뀔 수 있으므로 포트를 고정해서 쓰세요. 로봇 제어기의 `left_hand_interface` / `right_hand_interface` 기본값은 `auto` 이며, 이때 SDK 가 CAN ID 로 좌/우 채널을 찾아 붙으므로 순서가 바뀌어도 동작합니다. 채널을 고정하려면 `left_hand_interface:=can2 right_hand_interface:=can3` 처럼 넘기세요 (어느 쪽이 왼손인지는 아래 `candump` 로 확인).
{{% /notice %}}

## 체크리스트

- [ ] 좌/우 핸드가 맞는 손목에 장착됨
- [ ] 손마다 `CANH`–`CANL` 저항이 약 60 Ω
- [ ] 전원 전압(DC 12 V)·극성 확인 후 전원 ON
- [ ] CAN 인터페이스가 FD 모드로 UP

  ```bash
  ip -details link show can2 | grep -E '<FD>|bitrate'   # <FD> 와 bitrate 두 줄 (can3 도 동일)
  candump -n 5 can2                                     # 0x2xx → 왼손, 0x1xx → 오른손
  candump -n 5 can3
  ```

{{% notice style="warning" title="손이 붙지 않을 때" %}}
`candump` 에 프레임이 없으면 전원·배선·종단저항을 먼저 확인하세요. 로봇 제어기 실행 후에는 `/{side}_diagnostics_broadcaster/hand_diagnostics` 의 `lifecycle` 이 `Running` 인지로 연결 상태를 판단합니다.
{{% /notice %}}
