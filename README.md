# 讀懂文章結構

國文課自然段、意義段的互動教學網頁。用瀏覽器打開 `index.html` 就能上課，也可以放在 GitHub Pages：
<https://hsuanyu9503.github.io/test/>

## 教材庫與課文全文

- 頂部的 **教材庫** 可以存放多課，每一課各自保存課文設定、課堂紀錄和課文 PDF。
- 在教材庫裡按 **匯入 PDF**，把課本頁面的 PDF 存進這一課。
- 上課時按 **課文全文**，就會顯示這一課的 PDF 原頁面。可以用 ←／→ 翻頁、放大縮小，按 Esc 關閉。
- 教材庫存在這台電腦的瀏覽器裡。要在別台電腦使用，請用下面的 Google 雲端同步，或用「匯出/匯入」搬移。

## Google 雲端同步

同步會把教材庫和課文 PDF 存到你 Google 雲端硬碟的「讀懂文章結構」資料夾。網頁只要求 `drive.file` 權限，所以只能存取它自己建立的檔案，看不到你雲端硬碟裡的其他檔案。

同步只能在 GitHub Pages 網址（或其他 https 網址）使用。Claude 的分享連結不能連到 Google，所以在那裡無法同步。

### 第一次設定：建立 Google OAuth 用戶端 ID（只需做一次）

1. 到 [Google Cloud Console](https://console.cloud.google.com/) 建立一個專案，名稱可以取「讀懂文章結構」。
2. 在「API 和服務 → 程式庫」搜尋 **Google Drive API**，然後按「啟用」。
3. 在「API 和服務 → OAuth 同意畫面」：
   - 使用者類型選「外部」，填寫應用程式名稱和你的電子郵件。
   - 「範圍」加入 `.../auth/drive.file`。
   - 「測試使用者」加入你自己的 Google 帳號。如果其他老師也要用，可以把他們加進來，或把應用程式發布為「正式版」。`drive.file` 不是敏感範圍，發布不需要 Google 審查。
4. 在「API 和服務 → 憑證 → 建立憑證 → OAuth 用戶端 ID」：
   - 應用程式類型選「網頁應用程式」。
   - 「已授權的 JavaScript 來源」填 `https://hsuanyu9503.github.io`。
   - 不需要填重新導向 URI。
5. 複製產生的用戶端 ID（以 `.apps.googleusercontent.com` 結尾）。

> 如果你看到的是新版介面，第 3、4 步的項目在「Google Auth Platform」底下，分別叫「品牌塑造」「目標對象」「資料存取」「用戶端」。

### 填入用戶端 ID

用戶端 ID 不是密碼，可以公開。以下兩種方式擇一：

- **每台電腦各填一次**：打開網頁 → 教材庫 → 把用戶端 ID 貼到「Google 雲端同步」下方的欄位，按儲存。
- **一次設定好所有電腦**：把 `index.html` 裡的 `const GOOGLE_CLIENT_ID = '';` 改成你的用戶端 ID，再推送到 GitHub。

### 平常怎麼用

在家裡電腦打開教材庫，按 **立即同步**；到教室電腦打開同一個網址，再按一次 **立即同步**，就會取得最新的課文和 PDF。兩台電腦改到同一課時，以最後修改的版本為準。

## 第三方元件

- [PDF.js](https://mozilla.github.io/pdf.js/)（`vendor/pdfjs/`）：Apache License 2.0，授權條款見 `vendor/pdfjs/LICENSE`。
- [芫荽字型 Iansui](https://github.com/ButTaiwan/iansui)：SIL Open Font License 1.1，已內嵌在 `index.html`。
