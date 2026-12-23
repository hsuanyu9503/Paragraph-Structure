# Paragraph Structure（讀懂文章結構）

國文課自然段、意義段的互動教學網頁。用瀏覽器打開 `index.html` 就能上課，也可以放在 GitHub Pages：
<https://hsuanyu9503.github.io/Paragraph-Structure/>

## 教材庫

- 網頁打開時會先顯示 **教材庫首頁**，每一課是一張卡片（有封面圖會顯示封面），點卡片就開始上課。每一課各自保存課文設定和課堂紀錄。上課中按頂部「教材庫」或左上角標誌就回到首頁。
- 教材庫存在這台裝置的瀏覽器裡。在首頁按 **連接 Google 雲端同步** 後，換電腦或用 iPad 打開同一個網址，課文設定和課堂紀錄會自動同步。
  - 同步沿用 Teaching Studio 的 Google 登入（兩個網站都在 `hsuanyu9503.github.io`），不需要另外設定。
  - 只要求 `drive.appdata` 權限：資料存在雲端硬碟中這個 App 的隱藏資料夾（檔名 `rs-library.json`），看不到你的其他檔案，Teaching Studio 的同步也不會動到它。
  - Google 每小時需要重新確認一次；過期後回到首頁按「重新連線並同步」即可。
  - 只能在 GitHub Pages 網址使用，Claude 的分享連結不能同步。沒有連接時，請用「匯出/匯入」搬移。
- 每一課都有自己的連結（教材庫裡的 **複製連結**），網址結尾是 `#lesson=…`，打開就會直接進入那一課。這個連結只在同一台裝置、同一個瀏覽器有效。

## 搭配電子白板 Teaching Studio

課文 PDF 放在 [Teaching Studio](https://hsuanyu9503.github.io/Teaching-Studio/) 裡，那裡可以書寫、遮住答案、投影。兩邊這樣接起來：

- **從白板打開分段活動**：在教材庫按「複製連結」，貼到 Teaching Studio 課文那一頁的「網址」備註（選「App」）。上課時點那個按鈕，就會在白板上疊一層打開這一課；按「回到白板」就回到課文。
- **從分段活動回到課文**：在 Teaching Studio 打開這一課的教材，複製網址（結尾是 `#m-…`），貼到「課文設定」的「電子白板的課文」欄位。上課時按頂部的 **課文全文** 就會打開它。

兩個網站都放在 `hsuanyu9503.github.io` 底下，所以從白板裡打開時，用的是同一份教材庫。

## 第三方元件

- [芫荽字型 Iansui](https://github.com/ButTaiwan/iansui)：SIL Open Font License 1.1，已內嵌在 `index.html`。
