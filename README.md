# AI 教學活動共創

師資生可以上傳一張 AI 輔助構思的活動成果圖，填寫活動名稱、心得與選填的小組／暱稱。勾選同意公開並送出後，教學活動與心得會出現在作品牆。上傳與觀看都免登入。

## 檔案

| 檔案 | 用途 |
| --- | --- |
| `google-backend/Code.gs` | Google Apps Script。建立作品紀錄、儲存圖片及提供作品牆資料。 |
| `github-pages/index.html` | 網站。包含上傳頁及作品牆，可以直接放在 GitHub Pages。 |

## 1. 建立 Google 後台

1. 建立一份空白 Google 試算表，命名為「AI 教學活動共創」。
2. 選擇 **擴充功能 → Apps Script**。刪除編輯器預設的範例內容，把 `Code.gs` 全部貼進去並儲存。
3. 上方函式下拉單選 **`setup`**，按 **執行** 並依畫面授權。執行成功後，原試算表會出現「作品紀錄」，雲端硬碟會出現「AI 教學活動共創 - 活動圖片」資料夾。
4. 選擇 **部署 → 新增部署作業**，類型選 **網頁應用程式**。**執行身分**選「我」，**誰可以存取**選「任何人」。按 **部署**，複製以 `/exec` 結尾的**網頁應用程式網址**。
5. 在無痕視窗開啟 `/exec` 網址。看到 `"ok":true` 代表部署已能供未登入的訪客讀取。

如果機構帳號的部署選單沒有「任何人」，請向資訊管理員確認是否能開放匿名網頁應用程式。也可以在一個允許這項設定的 Google 帳號下，用新的試算表完成相同步驟。

## 2. 發布 GitHub Pages

1. 用文字編輯器開啟 `github-pages/index.html`，將剛複製的網址填到檔案開頭的引號內並儲存。

   ```js
   const GOOGLE_WEB_APP_URL = "在這裡貼上以 /exec 結尾的網址";
   ```

2. 在 GitHub 建立新的公開 repository，例如 `ai-teaching-activities`。把修改過的 **`index.html`** 上傳到 repository 最外層並提交到 `main`。
3. 前往 **Settings → Pages**，選 **Deploy from a branch**，分支選 **main**，資料夾選 **/(root)**，儲存。部署完成後，Pages 設定畫面會顯示網站網址。

| 要分享給誰 | 網址 |
| --- | --- |
| 師資生上傳作品 | Pages 網址 |
| 全班瀏覽或講師投影 | Pages 網址後面加上 `#gallery` |

## 3. 講座前試收一件作品

1. 用無痕視窗開啟 GitHub Pages 網址，上傳一張測試圖片並填寫心得。請等到畫面顯示「作品已上傳」。
2. 前往作品牆，點開測試作品，確認看得到大圖與完整心得。若投影頁已經開著，按 **更新作品**。
3. 回到「作品紀錄」，確認多出一列，且從**圖片連結**能開啟 Drive 圖片。
4. 將測試作品的**展示狀態**改為「隱藏」。更新作品牆後，測試作品就會撤下。之後也可用這個欄位管理其他作品。

活動圖片支援 20 MB 以內的 JPG、PNG 和 WebP。網站會將圖片轉為 JPEG 並保留最長邊至多 2,560 像素的清晰版。試算表與 Drive 資料夾由講師保管，作品牆會讀取展示狀態為「公開」的作品。試算表與資料夾可以維持原有分享設定。

如日後要更新 `Code.gs`，儲存後在 **部署 → 管理部署作業** 編輯原部署並選擇「新版本」，可以沿用原本的 `/exec` 網址。

## 官方操作說明

- [Google Apps Script 網頁應用程式](https://developers.google.com/apps-script/guides/web?hl=zh-tw)
- [GitHub Pages 發布來源設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
