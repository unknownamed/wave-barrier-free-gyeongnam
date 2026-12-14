# W.A.V.E · 경남 무장애 여행 플래너

휠체어를 이용하는 여행자에게는 유명한 관광지 목록보다 "내가 들어갈 수 있는가"가 먼저입니다. W.A.V.E는 경남 관광지의 편의시설 정보를 확인하고, 갈 수 있는 장소를 골라 일정과 지도에 담는 여행 플래너입니다. 한국관광공사 관광데이터 활용 공모전 참가작입니다.

<img src="docs/demo/walkthrough.gif" width="700" alt="편의시설 선택부터 여행 일정 저장까지 웹 서비스 시연">

[시연 영상](https://cdn.jsdelivr.net/gh/unknownamed/wave-barrier-free-gyeongnam@c31078cf6db507738e440cd87649b668709c6795/docs/demo/walkthrough.mp4) · [서비스 체험](https://wave-barrier-free-gyeongnam.vercel.app/)

`TypeScript` · `React` · `Vite` · `PostgreSQL (Neon)` · `Leaflet` · `Vercel`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026년 8월 ~ 9월 (제 PR은 8월 18일부터 9월 28일까지) |
| 형태 | 공모전 팀 프로젝트 |
| 맡은 부분 | 화면 개선, 접근성 보완, AI 도우미 나루 화면, 시연 데이터 |

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 여행지 찾기 | 경남 지역과 필요한 편의 조건으로 장소를 좁히고, 공식 편의정보와 추천 근거를 확인합니다. |
| 일정과 지도 | 날짜·방문 순서를 편집하고, 지도에서 장소와 이동 경로를 함께 봅니다. 저장하고 공유할 수 있습니다. |
| 여행 도우미 나루 | 같은 일정을 대화로 편집합니다. 일정·지도·저장 화면에 연결된 여행 도구가 28개 있습니다. |
| 여행 기록 | 예시 여행집, 사진 코스, 커뮤니티 후기를 열어 볼 수 있습니다. |

## 내가 한 일

[팀 저장소](https://github.com/jeongiryang/wave-barrier-free-gyeongnam)에서 제가 올린 PR 44개가 병합되었습니다. 주요 작업은 다음과 같습니다.

| 영역 | 내용 |
| --- | --- |
| 화면 구조 | 플래너를 4단계 여정으로 단순화 ([#220](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/220)), 인트로와 디자인 시스템 도입 ([#15](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/15)) |
| 접근성 | 어두운 화면의 대비 복원, 44px 조작 영역, 입력 오류와 입력칸 연결 등 ([#189](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/189)~[#206](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/206)) |
| 나루 | 모바일 키보드 대응과 대화 중심 화면 ([#692](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/692)), 나루의 여행 도구 28개를 일정·지도·저장 화면에 연결 ([#742](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/742)) |
| 시연 데이터 | 커뮤니티 시연 글 360개와 댓글 720개 ([#678](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/678)), 예시 일정 5건과 사진 코스 3건 ([#752](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/752)) |

일정에서 장소를 빼면 지도의 도착지도 함께 바뀌어야 합니다. 이를 사용자가 수정하는 경로 그대로 검사하는 브라우저 테스트가 있습니다. [일정과 지도 경로 테스트](e2e/itinerary-route-sync.spec.ts)

## 실행 방법

Node.js 22.13 이상이 필요합니다. Node.js 24에서 의존성 설치와 빌드가 끝나는 것, 개발 서버가 시작되어 첫 화면이 응답하는 것을 확인했습니다.

```sh
npm ci
npm run build
npm run dev
```

관광공사 API 키, DB, AI 서버 주소 등은 `.env.example`에 있는 환경 변수로 설정합니다. 키 없이 실행한 상태에서 데이터 화면이 어떻게 나오는지는 확인하지 못했습니다. 키가 연결된 화면은 [서비스 체험](https://wave-barrier-free-gyeongnam.vercel.app/)에서 볼 수 있습니다.

## 구조

```text
app/        화면 라우트 (planner, travel-book, community, photo-course 등)
features/   기능별 화면 로직 (tourism, planner, trips, community)
server/     서버 로직 (tourism, assistant, trips, transport, weather)
e2e/        Playwright 브라우저 테스트
tests/      단위 테스트
migrations/ DB 마이그레이션
docs/       설계·운영 문서와 시연 영상
```

## 참고

- 팀 원본 저장소: [jeongiryang/wave-barrier-free-gyeongnam](https://github.com/jeongiryang/wave-barrier-free-gyeongnam)
- 기존 팀 README: [보기](https://github.com/unknownamed/wave-barrier-free-gyeongnam/blob/5b27317ebd316041beec515ec89387e72473e253/README.md)
