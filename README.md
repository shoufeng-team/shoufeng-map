# 壽豐村冒險地圖

**維護說明（給接手的社區夥伴）：https://shoufeng-team.github.io/shoufeng-map/guide.html**

花蓮縣壽豐鄉壽豐村的互動式 RPG 風格地圖網站（非官方）。

- 地標、任務、問答題的資料放在 Google 試算表，網站開啟時會自動讀取；讀不到時改用這裡內建的 `places.json`、`osm.json`、`quiz.json`。
- 試算表連結寫在 `index.html` 裡的 `const SHEET = "..."`。
- 地標照片放在 `img/` 資料夾，試算表的「照片檔名」欄填檔名即可。

## 授權

- 地圖資料 © OpenStreetMap 貢獻者，採 ODbL 授權（網站底部標示請保留）。
- 村界 © 內政部國土測繪中心。
- 字型：俐方體11號（Cubic 11），SIL Open Font License，見 `fonts/OFL.txt`。
- 照片為本站自行拍攝。
