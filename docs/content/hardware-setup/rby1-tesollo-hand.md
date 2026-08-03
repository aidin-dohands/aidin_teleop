+++
title = "RBY1 + Tesollo DG5F 조립"
weight = 1
+++

RBY1 양 손목에 [Tesollo DG5F](../../architecture/hardware/#tesollo-dg5f) 다지 그리퍼(좌 DG5F-L / 우 DG5F-R)를 장착합니다. 기존 AIDIN Hand 와 달리 DG5F 는 **Modbus TCP/IP(이더넷)** 로 통신하므로 EtherCAT 허브·필드버스 배선이 필요 없습니다.

## 조립 순서

1. RBY1 양 손목 플랜지에서 기본 그리퍼 제거 — [Rainbow Robotics 공식 가이드: Detaching Guide](https://rainbowrobotics.github.io/rby1-dev/maintenance/detaching_guide_prev.html) 절차를 따를 것
2. DG5F 부착 — 좌/우 손목의 FT 센서 플랜지(`FT_sensor_L` / `FT_sensor_R`)에 각각 DG5F-L / DG5F-R 을 체결

   <!-- TODO: DG5F 손목 체결 사진으로 교체 (dg5f_connection.png 추가 필요) -->
   ![DG5F 체결](/images/dg5f_connection.png?width=400px)

   {{% notice style="note" title="좌/우 모델 구분" %}}
   DG5F 는 좌·우가 물리적으로 다른 모델입니다. **좌측 = DG5F-L (모델 ID 24338)**, **우측 = DG5F-R (모델 ID 24354)** 를 해당 손목에 장착하세요. 모델 ID 에 좌/우 정보가 인코딩되어 있어 소프트웨어가 자동으로 구분합니다.
   {{% /notice %}}

3. DG5F 전원 케이블 체결 <!-- TODO: DG5F 전원 규격(전압/커넥터) 확인 후 기입 -->
4. DG5F 이더넷(LAN) 케이블을 RBY1 UPC 의 일반 LAN 포트에 연결 (좌/우 각각)
5. 통신·전원 케이블 라우팅 (어깨→팔뚝→손목)

## 네트워크 설정 (link-local 이더넷)

DG5F 는 link-local 대역의 고정 IP 로 통신합니다. UPC 이더넷 인터페이스가 아래 하드웨어 IP 와 같은 서브넷(`169.254.0.0/16`)에 있어야 합니다.

| 항목 | 좌 (DG5F-L) | 우 (DG5F-R) |
| --- | --- | --- |
| 기본 IP | `169.254.186.73` | `169.254.186.72` |
| 포트 (Modbus TCP) | `502` | `502` |
| 모델 ID | `24338` (`0x5F12`) | `24354` (`0x5F22`) |

> IP·포트·모델 ID 는 로봇 제어기 실행 시 launch 인자(`left_delto_ip` / `right_delto_ip` / `delto_port` / `left_delto_model` / `right_delto_model`)로 전달됩니다. 배선·IP 가 위 값과 다르면 손이 연결되지 않습니다.

## 체크리스트

- [ ] 좌/우 손 페어 식별 — 좌측에 DG5F-L(24338), 우측에 DG5F-R(24354) 장착
- [ ] 좌/우 이더넷 케이블이 UPC LAN 포트에 연결됨
- [ ] UPC 이더넷 IP 가 `169.254.0.0/16` 서브넷에 있고, `ping 169.254.186.73` / `ping 169.254.186.72` 응답 확인

{{% notice style="warning" title="통신 확인 — 손이 안 움직일 때" %}}
DG5F 가 동작하지 않으면 먼저 **이더넷 링크와 IP 서브넷**을 확인하세요. 로봇 제어기 실행 후 하드웨어 인터페이스가 노출하는 `connection_status` 상태(1.0 = 연결됨)로 연결 여부를 판단할 수 있습니다. 연결 실패 시 소프트웨어는 1초 간격으로 재접속을 시도합니다.
{{% /notice %}}

- [ ] DG5F용 전원 인가 확인 <!-- TODO: DG5F 전원 규격 확인 후 기입 -->
