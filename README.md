# 우당탕 포탈

현재 버전: **1.1.18**

[메인화면](https://housecats-design.github.io/udangtang-pixel-runners/) · [우당탕 달리기](https://housecats-design.github.io/udangtang-pixel-runners/?game=race) · [우당탕 올림픽](https://housecats-design.github.io/udangtang-pixel-runners/?game=sports)

GitHub Pages에서 포탈과 두 게임을 직접 실행합니다. 다른 도메인으로 자동 이동하지 않습니다. 상단 이름은 우당탕 포탈, 첫 탭은 메인화면으로 변경했습니다. 정규 주소·공유 메타데이터·사이트맵·참가 QR과 초대 링크도 GitHub 주소를 사용합니다.

온라인 방 API와 방 데이터는 기존 Sites Worker/D1을 유지합니다. 따라서 방장 PC와 휴대폰 참가자는 GitHub 화면에서 기존 서버에 연결해 플레이합니다.

`udangtang-game-source.zip`에는 최신 코드·게임 이미지·사운드·테스트·서버 코드를 보관합니다. 압축 해제 후 `npm ci`, `npm test`, `npm run dev`로 실행합니다. 모든 런타임 파일과 제작 메타데이터를 포함하고 대형 원본 제작 이미지·영상 5개는 Sites 소스에 보관합니다. 소스 커밋과 아카이브 해시는 `SOURCE_VERSION.json`에서 확인할 수 있습니다.

검증: 173개 테스트, TypeScript 검사, Vite 정적 빌드, 온라인 Worker 빌드 통과. GitHub Pages 저장소 하위 경로와 초대 링크를 확인했습니다.

1.1.18: 온라인 요청은 JSON 본문을 text/plain 형식으로 전송해 추가 CORS 사전 요청을 줄입니다. 기존 토큰 인증을 유지하고 쿠키 없이 통신합니다. 응답 제한 시간을 15초로 늘리고 네트워크·시간 초과·게이트웨이 오류를 구분합니다.
