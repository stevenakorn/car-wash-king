# 路邊洗車王

3D 洗車遊戲，手機和電腦的瀏覽器都能玩。

**開始玩：https://stevenakorn.github.io/car-wash-king/**

- 12 台車、12 位客人，有對話和語音
- 潔淨度評分、車輛圖鑑、工具和場地升級
- 突發意外：鳥群、狗、貓
- 公平競賽：人人用初始工具、同一份髒污，95% 才能完賽，還能傳戰帖給朋友

進度存在玩家自己的瀏覽器裡。網站用 Vercel Web Analytics 統計不記名的遊玩人次（開啟、開始洗車、完賽等），不使用 cookie，也不記錄暱稱。

## 檔案

- `index.html`：遊戲本體
- `people/`：人物模型和貼圖
- `cars/`：車輛模型（自製）
- `voice/`：語音
- `stats/`：人次統計頁

## 使用的素材

- 3D 引擎：three.js（MIT）
- 人物基礎模型：MakeHuman（CC0）
- 語音：Kokoro（Apache 2.0）合成

遊戲中的車款和店名皆為虛構。
