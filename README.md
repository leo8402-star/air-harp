# Air Harp Studio

웹캠(및 스마트폰 카메라)으로 양손과 손가락을 실시간 인식하여 공중에 빛나는 네온 현(줄)을 만들고, 손가락으로 튕겨 연주하는 단일 HTML 파일 기반 인터랙티브 웹 애플리케이션입니다.

## 주요 기능
- **MediaPipe Hands** 기반 양손(최대 42개 랜드마크) 실시간 추적 및 뼈대 오버레이
- **양손 Pinch 제스처**로 공중에 줄 생성 및 실시간 길이/음계 조절 (`C3 ~ C6` C 메이저 펜타토닉)
- **선분 교차(Line Segment Intersection)** 및 속도 기반 줄 튕기기(Flick) 인식
- **감쇠 진동(Damped Sine Wave)** 물리 효과, 네온 글로우(`shadowBlur`), 스파크 파티클
- **Web Audio API Karplus-Strong** 알고리즘 기반 현악 공명 사운드 합성
- 전면/후면 카메라 전환 지원 및 실시간 `live tracking` 디버그 HUD
