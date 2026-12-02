# W.A.V.E · 경남 무장애 여행 플래너

휠체어를 이용하는 여행자에게는 유명한 관광지 목록보다 ‘내가 들어갈 수 있는가’가 먼저입니다. W.A.V.E는 경남 관광지의 편의시설 정보를 확인하고, 갈 수 있는 장소를 골라 일정과 지도에 담는 여행 플래너입니다.

여행자는 필요한 시설을 선택해 장소를 좁힌 뒤 추천 근거를 읽습니다. 마음에 드는 장소를 일정에 담으면 지도에서도 위치를 확인할 수 있고, 예시 여행집을 열어 다른 코스도 살펴볼 수 있습니다. 한국관광공사 관광데이터 활용 공모전 참가작입니다(미수상).

<a href="https://cdn.jsdelivr.net/gh/unknownamed/wave-barrier-free-gyeongnam@c31078cf6db507738e440cd87649b668709c6795/docs/demo/walkthrough.mp4"><img src="docs/demo/walkthrough.gif" width="700" alt="실제 웹 시연 · 편의시설 선택부터 여행 일정 저장까지"></a>

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/wave-barrier-free-gyeongnam@c31078cf6db507738e440cd87649b668709c6795/docs/demo/walkthrough.mp4) · 실제 웹 시연 · 편의시설 선택부터 여행 일정 저장까지

[서비스 체험](https://wave-barrier-free-gyeongnam.vercel.app/)

## 황대겸이 연결한 여행 흐름

1. **찾기** · 필요한 편의시설로 여행지를 좁히고, 추천 근거를 확인합니다.
2. **계획하기** · 여행 도구 28개를 일정·지도·저장 화면에 연결했습니다. 화면을 오갈 때도 입력한 내용과 여행 상태가 이어집니다.
3. **둘러보기** · 로그인 전에도 예시 일정 5건과 사진 코스 3건을 확인할 수 있도록 시연 데이터를 연결했습니다.

[여행 도구 연결 PR #742](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/742) · [시연 데이터 PR #752](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/752)

## 웹 앱 빌드

Node.js 24에서 아래 빌드를 확인했습니다. 직접 경로를 탐색하려면 개발 서버를 열고 터미널에 표시되는 주소로 접속합니다. 운영 데이터가 연결된 예시 여행 코스는 위의 서비스 체험에서 열 수 있습니다.

```sh
npm ci
npm run build
npm run dev
```

[팀 원본 저장소](https://github.com/jeongiryang/wave-barrier-free-gyeongnam) · [기존 팀 README](https://github.com/unknownamed/wave-barrier-free-gyeongnam/blob/5b27317ebd316041beec515ec89387e72473e253/README.md)
