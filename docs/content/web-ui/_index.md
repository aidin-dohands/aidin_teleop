+++
title = "Web UI"
type = "chapter"
weight = 7
+++

## 이 챕터에서 다루는 내용

브라우저에서 RBY1 을 모니터링·원격제어하는 **AIDIN RBY1 Web UI** 사용법입니다.

- **설치·실행** — 요구 사항, 의존성, 설정 파일, 실행·접속 포트
- **화면별 사용법** — 대시보드 · Teleop · 제어 · Offline viewer · 실행 로그

> Web UI 는 `rosbridge` 로 실시간 토픽을 브라우저로 스트리밍해 3D 로봇·카메라·관절 그래프를 표시하고, 로봇 프로그램 실행/정지와 MCAP 재생·데이터셋 변환까지 한 화면에서 다룹니다. 브라우저는 three.js + urdf-loader 로 로봇을 직접 렌더링합니다.
