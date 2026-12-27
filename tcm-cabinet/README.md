# 百子櫃中醫書房

繁體中文的中藥與中醫經典網站：60 味藥材、42 種食材、32 道料理，以及 11 部醫書的原文、白話與解析。

網頁：https://cyanlee1147.github.io/tcm-cabinet/

## 檔案

- `index.html`：網頁本體，不需要建置
- `art.js`：每味藥材、食材的 SVG 插圖
- `herbs.json`、`foods.json`、`recipes.json`：藥材、食材、料理
- `qa.json`：症狀喝什麼、常見問答
- `books.json`：經典精讀（原文、白話、解析）
- `suwen.json`、`nanjing.json`、`yaoxing.json`：全文

本機預覽請先執行 `python3 -m http.server`，直接點開 `index.html` 會讀不到資料。

## 來源

- 古籍原文為公有領域，以 [TCM-Ancient-Books](https://github.com/xiaopangxia/TCM-Ancient-Books) 數位文本為底轉為繁體；《素問》《難經》《靈樞》《大醫精誠》另以 [Kanripo 漢籍リポジトリ](https://github.com/kanripo) 所收古本比對，□ 表示底本缺字。
- 「每日限量」取自衛生福利部 2026 年預告的《得供食品原料使用之中藥材品項及其產品屬性認定基準》草案，正式內容以公告為準。
- 白話、解析、藥材整理、食譜與插圖由 Claude 製作，未逐條查證，僅供閱讀參考，不能取代醫師、中醫師或藥師的診斷與處方。
