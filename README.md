# 井字遊戲（BDD Tic Tac Toe）

[線上遊玩](https://bdd-tic-tac-toe.vercel.app/)

繁體中文井字遊戲：雙人、人機三種難度、勝負／平手判定、重設及最近五場紀錄。採中文 Gherkin 規格與自訂輕量 BDD 測試。

Node.js 18+：

```sh
npm install --package-lock-only
npm run serve
npm run test:bdd
```

開啟 http://localhost:4173/。規格位於 `features/tic_tac_toe.feature`，靜態網站在 `public/`；Actions 依測試結果建置並部署 Vercel。自行發布需設定自己的 Vercel Token、Org ID、Project ID。

[MIT License](LICENSE)。
