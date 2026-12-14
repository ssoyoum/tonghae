<div align="center">
  <img src="assets/app/1.0.4/icon.png" width="96" height="96" alt="통해 로고">
  <h1>통해 · Tonghae</h1>
  <p><strong>중요한 한국어 대화, 무슨 말부터 할지 함께 준비해요.</strong></p>
  <p>한국에 사는 이주민을 위한 생활 대화 도우미</p>
  <p>
    <a href="https://apps.apple.com/kr/app/id6832434690"><strong>App Store</strong></a>
    · <a href="https://play.google.com/store/apps/details?id=io.github.ssoyoum.tonghae">Google Play</a>
    · <a href="https://ssoyoum.github.io/tonghae/">프로젝트 소개</a>
  </p>
</div>

## 번역하기 전에, 무엇을 물어볼지부터

월급이 밀렸을 때 어떤 날짜와 금액을 확인해야 할까요? 집 계약을 앞두고 보증금 반환은 어떻게 물어봐야 할까요? 통해는 한국어 문장을 번역하는 데서 그치지 않고, **무엇을 확인하고 어떻게 말할지**부터 안내합니다.

| 미리 준비 | 현장에서 대화 | AI 연습 |
|:---:|:---:|:---:|
| <img src="assets/app/1.0.4/prep.png" width="200" alt="상황별 체크리스트 화면"> | <img src="assets/app/1.0.4/live.png" width="200" alt="대화 모드 화면"> | <img src="assets/app/1.0.4/practice.png" width="200" alt="AI와 대화하는 연습 화면"> |
| 상황별 체크리스트와 한국어 표현을 모국어와 함께 확인해요. | 준비한 한국어 문장을 음성으로 들려주고, 필요한 내용을 입력해요. | 실제 상황을 앞두고 상대 역할을 맡은 AI와 미리 연습해요. |

*iPhone용 통해 1.0.4의 실제 앱 화면입니다. AI 연습 속 인물과 답변은 가상의 대화 예시입니다.*

## 모바일 앱에서 할 수 있는 일

- **준비:** 임금·일터, 원룸 월세, 병원, 출입국, 은행 등 상황별로 꼭 물어볼 말을 확인해요.
- **현장:** 상대의 한국어를 모국어로 보고, 내가 고른 표현을 한국어로 들려줘요. 금액과 날짜는 화면에서 다시 확인해요.
- **AI 연습:** 실제 대화 전에 상황별 역할을 맡은 AI와 한국어로 연습해요.
- **정리:** 대화가 끝나면 확인한 금액과 날짜, 아직 확인하지 못한 것, 다음에 할 일을 정리해요.

**앱 안내 기준 지원 언어:** 중국어 · 베트남어 · 태국어 · 크메르어 ↔ 한국어. 금액·날짜는 원본 서류로 확인하고, 신분증 번호나 계좌 비밀번호는 입력하지 마세요.

## 프로젝트 자료

- [프로젝트 소개 웹페이지](https://ssoyoum.github.io/tonghae/) · [통해 앱 시연 영상 (김다영, 1분 22초)](https://www.youtube.com/watch?v=-R_XJaRdVTk)
- [공개 프로토타입 화면 모음](docs/screenshots/) · [초기 화면 캡처](screenshots/)
- [개인정보 처리방침](https://ssoyoum.github.io/tonghae/privacy.html) · [이용약관](https://ssoyoum.github.io/tonghae/terms.html)

**팀 통해**의 공개 쇼케이스입니다. 이 저장소는 프로젝트 소개·공개 웹 프로토타입 자료를 담고 있으며, 출시 앱과 운영 서버의 소스는 포함하지 않습니다.

### 공개 웹 프로토타입 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 기획 설명 화면과 앱 전체 (단일 파일) |
| `manifest.webmanifest` | 앱 이름·아이콘·바로가기 (홈 화면 설치용) |
| `sw.js` | 오프라인 캐시 |
| `icons/`, `og.png` | 앱 아이콘, 링크 미리보기 이미지 |
| `docs/screenshots/` | README용 화면 캡처 |
| `screenshots/` | README용 화면 캡처 |

2026 모두의 AI 실험실 AI 서비스 개발 프로젝트 제출용으로 만들었습니다.

## 팀 · 기여

- 박소영 — 기획, 서버/백엔드(API·RAG·번역·음성), 모바일 빌드 파이프라인 및 iOS 배포, 다국어, 문서 등
- 김다영 — 앱 화면 UI/UX·디자인(시안 G), 프론트엔드, 안드로이드 테스터 운영·배포, 다국어, 문서 등

## 저작권 안내 (Copyright)

© 2026 통해(Tonghae) 팀. All rights reserved.

이 저장소는 모두의 AI 실험실 제출용 공개(쇼케이스) 저장소입니다. 여기에 담긴 코드·디자인·화면·문구·이미지의 저작권은 통해 팀과 각 기여자에게 있습니다.

- 학습·참고 목적의 열람은 환영합니다.
- 코드·디자인·에셋의 무단 복제, 재배포, 상업적 이용, 2차적 저작물 작성을 금합니다.
- 전체 개발 소스와 작업 이력(커밋·PR)은 비공개 저장소에서 관리됩니다. 이 공개 저장소는 배포 프로토타입과 소개 문서만 담고 있습니다.

---

This repository is a public showcase for the "모두의 AI 실험실" submission. All code, design, UI, copy, and images are © 2026 the Tonghae team and its contributors. All rights reserved. You are welcome to view this for learning or reference, but copying, redistribution, commercial use, or derivative works are not permitted without written permission. The full development source and history are kept in a private repository.
