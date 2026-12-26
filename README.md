# 聲動中文筆順網

給學生練習中文字筆順的網頁，繁體、簡體都可以輸入，並能繁簡對照。

- 筆順示範、一筆一筆、動手寫寫看（寫完給星星）
- 田字格／米字格、描紅輪廓、部首標色、示範速度
- 全字筆順小圖
- 顯示每個字的 TBCL 等級，可依等級、每 20 字一組載入練習
- 列印 A4 寫字練習單：範字、淡色描紅、田字格／米字格／九宮格、筆順步驟；可直接做成 PDF 檔（手機也能下載、分享）
- 一筆一筆看時顯示筆畫名稱：繁體區用台灣教育部「國字筆畫併類表」的名稱（挑、豎曲鉤、橫曲鉤……），簡體區用大陸名稱；資料來自 cnchar（MIT），約 7,400 字

## 檔案

- `index.html`：網頁本身
- `data/s0.json`～`data/s63.json`：筆順資料（約 9,500 字）
- `data/ts.json`：繁簡對應表

## 資料來源與授權

- 筆順資料：[Hanzi Writer](https://hanziwriter.org/) / [Make Me a Hanzi](https://github.com/skishore/makemeahanzi)（Arphic Public License）
- 繁簡對應：[OpenCC](https://github.com/BYVoid/OpenCC)（Apache-2.0）
- 等級：國家教育研究院〈臺灣華語文能力基準漢字表〉111-09-20 版（[下載頁](https://coct.naer.edu.tw/page.jsp?ID=41)，[CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/deed.zh-hant)）。`data/tbcl.json` 只把原表的「漢字、等別、級別」欄位轉成 JSON 格式，內容未修改。

少數繁體字筆順可能與教育部標準不同，教學時請以[教育部筆順學習網](https://stroke-order.learningweb.moe.edu.tw/)為準。
