# 가위바위보 게임

가위·바위·보 중 하나를 골라 한 판씩 진행하는 React 웹 게임입니다. 판마다 결과와 점수를 확인할 수 있고, 다시 시작하면 기록과 점수가 초기화됩니다. [브라우저에서 플레이](https://rkdals0301.github.io/rock-paper-scissors-game/)

## 실행과 검사

Node.js 22.13 이상인 22.x 또는 Node.js 24 이상이 필요합니다.

```sh
npm ci
npm start
```

```sh
npm run build
npx playwright install chromium
npm test
```

게임 화면은 [App.jsx](src/App.jsx), 한 판의 결과 기록·점수 갱신·초기화는 [브라우저 테스트](tests/game.spec.mjs)에서 확인할 수 있습니다.
