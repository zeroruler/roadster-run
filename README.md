# Roadster Run

![Roadster Run](cover.png)

흰 스튜디오 도로를 달리며 사고 차량, 빌런 SUV, 타이어 더미, 트레일러를 점프와 킥플립으로 넘는 3D 장애물 게임입니다.
2026년 10월 공개된 신형 로드스터의 콜드가스 스러스터 점프·킥플립 시연을 모티브로 했습니다.

- 플레이: https://zeroruler.github.io/roadster-run/
- 조작: Space / ↑ / W 또는 화면 탭으로 점프, 공중에서 한 번 더 누르면 킥플립
- 터널: 10km 지점에서 첫 터널(1km)이 나오고, 그 뒤로는 가끔 나옵니다. 안에서는 화면이 어두워지고 바리케이드, 엔진에서 연기가 나는 채로 차로에 멈춰 선 컨테이너 트럭(킥플립으로 길이째 넘어야 함), 점프하면 부딪히는 천장 표지판이 나옵니다. 최고 속도 제한은 없어서 계속 빨라집니다. 두 번째 표지판부터는 가끔 차가 다가올 때 앞에서부터 떨어져서, 이번엔 점프로 넘어야 합니다. 로컬(localhost/파일)에서 열면 첫 터널이 500m에 나옵니다.

## 파일

- `index.html` — 게임 전체 (Three.js r128)
- `roadster.js` / `roadster.glb` — 플레이어 로드스터 모델. ["teala roadster 2027"](https://sketchfab.com/3d-models/teala-roadster-2027-22a1e0d904644f00849a253bc904cf01) by [yarifmx](https://sketchfab.com/socolouy), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 크기를 맞추고, 색을 다시 입히고, 안 보이는 면을 지워 수정했습니다
- `car.js` — 장애물로 나오는 차 모델(GLB)을 base64로 담은 스크립트, 페이지가 비동기로 불러옵니다
- `car.glb` — 텍스처를 1024px로 줄인 장애물 차 모델 원본
- `suv.js` / `suv.glb` — 장애물용 SUV 모델 (같은 방식)
- `truck.js` / `truck.glb` — 킥플립으로 넘는 컨테이너 트럭 모델 (같은 방식)
- `flatbed.js` / `flatbed.glb`, `coil.js` / `coil.glb` — 코일을 싣고 지나가는 평판 트럭과 굴러오는 강철 코일 (같은 방식)
- `barricade.js` / `barricade.glb` — 터널 안 바리케이드 모델 (같은 방식)
- `sign.js` / `sign.glb` — 터널 천장에 매달린(가끔 떨어지는) 초록 LED 차로 신호판 모델 (같은 방식)
- `cover.png` — 커버 이미지 (1200×630, 게임 장면을 렌더링한 것)
