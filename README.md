# 타르코프 PvE 퀘스트 맵

Escape from Tarkov **PvE** 퀘스트를 검색하고, 체크한 퀘스트의 목표 위치를 지도에 표시하고, 필요한 아이템을 한곳에 모아 보여 주는 웹페이지입니다.

## 기능

- 퀘스트 검색 (한글 / English), 상인·지도·상태·진영·카파 필터
- 퀘스트 상세: 목표 설명 한국어 + 영어, 필요 열쇠, 선행 퀘스트, 상인 조건, 실패 조건, 보상 전체
- 퀘스트 체크 → 지도에 목표 구역·아이템 위치 표시 (퀘스트별 색 구분, 층 전환, 다른 층 마커는 흐리게)
- ✓ 버튼으로 완료 표시 → "지금 가능" 필터가 레벨과 선행 퀘스트를 보고 할 수 있는 퀘스트만 보여 줌
- 지도에 **탈출구**와 다른 지도로 가는 이동 지점, **지명** 표시. 일부 지도는 **위성 지도**로 전환 가능
- 지도 바로 위 **필요 아이템** 줄: 표시한 퀘스트가 지금 보는 지도에서 쓸 아이템과 열쇠. 누르면 확보 표시
- **필요 아이템** 탭: 미완료 / 지금 가능 / 지도에 표시한 퀘스트 기준으로 전달·설치할 아이템과 열쇠를 합산. 확보한 것은 체크
- **피규어** 탭: Tarko 피규어 41종 보유 수 기록, 위키에 등록된 스폰 위치를 지도별·피규어별로 사진과 함께 보기, 퀘스트에 필요한 것만 보기, 죽은 스캐브·여행 가방·더플백 위치를 지도에 표시
- 지도 옆에 위키 위치 사진 (클릭하면 크게 보기)
- 체크·완료·확보 상태는 브라우저에 저장됨 (사람마다 따로)

## 쓰는 법

- GitHub Pages를 켜면 https://dr-747.github.io/pvetarkov/ 로 바로 접속 (저장소 Settings → Pages → Branch `main`)
- 또는 `index.html`을 내려받아 크롬/엣지로 열기

## 데이터 출처

- 퀘스트·아이템 데이터와 아이콘: [tarkov.dev](https://tarkov.dev) (`json.tarkov.dev`, PvE 모드)
- 지도 설정과 이미지: [the-hideout/tarkov-dev](https://github.com/the-hideout/tarkov-dev), [tarkov-dev-svg-maps](https://github.com/the-hideout/tarkov-dev-svg-maps)
- 위치 사진, 피규어 스폰 위치: [Escape from Tarkov Wiki](https://escapefromtarkov.fandom.com) (CC BY-NC-SA)

이 페이지는 팬이 만든 것이며 Battlestate Games와 관련이 없습니다.

## 피드백

버그나 아이디어는 이 저장소의 Issues 탭에 남겨 주세요.
