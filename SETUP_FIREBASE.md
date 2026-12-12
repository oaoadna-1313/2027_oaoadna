# 1313入口網｜Firebase Firestore 串接與部署教學

本資料夾包含 **1313入口網** 的完整檔案：

| 檔案 | 用途 |
| :--- | :--- |
| `index.html` | 網站前端主程式（含教學風介面、搜尋、分類標籤、排序、QR Code、線上編輯與管理者解鎖） |
| `firestore.rules` | Firebase Firestore 資料庫安全規則（公開瀏覽教材，僅限管理者寫入與刪除） |
| `SETUP_FIREBASE.md` | 本份設定與部署說明 |

> 💡 **先試用看看！**  
> 在尚未填入 Firebase 設定前，直接用瀏覽器開啟 `index.html` 會自動進入「**本機預覽模式**」，內建 4 份範例教材，你可以立刻體驗搜尋、分類篩選、排序、管理者解鎖、新增、線上編輯與 QR Code 功能。

---

## 步驟一：建立 Firebase 專案與 Firestore 資料庫

1. 前往 [Firebase Console](https://console.firebase.google.com/) 並登入 Google 帳號。
2. 點選「**新增專案**」（例如命名為 `portal-1313`），Google Analytics 可先關閉，點擊「建立專案」。
3. 在左側選單點擊「**建置** → **Firestore Database**」→「**建立資料庫**」。
4. 位置選擇離台灣最近的區域（例如 `asia-east1 (Taiwan)`）。
5. 安全規則選擇「**以正式環境模式啟動**」，點選「建立」。

---

## 步驟二：啟用管理者登入驗證（Firebase Authentication）

為了避免學生或訪客繞過介面亂改／刪除資料庫內容，後端透過 Firebase Authentication 驗證老師身分：

1. 在左側選單點擊「**建置** → **Authentication**」→「**開始使用**」。
2. 在「登入方式（Sign-in method）」中點選「**電子郵件/密碼**」，開啟第一個開關並儲存。
3. 切換到上方的「**使用者（Users）**」分頁 → 點選「**新增使用者**」。
4. 輸入一組老師專用的信箱與密碼（例如信箱填 `admin@1313.edu`，密碼填您預先設定的管理者密碼，至少 6 碼），點選「新增使用者」。

> ✨ **貼心設計**：只要在 `index.html` 中填好 `ADMIN_AUTH_EMAIL`，老師平時在「1313入口網」點擊右上角「🔒 管理者解鎖」時，**只需要輸入密碼**即可解鎖，不用每次重打信箱！

---

## 步驟三：套用安全規則（`firestore.rules`）

1. 回到左側「**Firestore Database**」→ 點選上方的「**規則（Rules）**」分頁。
2. 打開本資料夾中的 `firestore.rules`，全選複製並覆蓋掉 Firebase 網頁上的預設規則。
3. 確認規則中的管理者信箱（預設為 `admin@1313.edu`）與你在步驟二建立的信箱完全一致。
4. 點選「**發布（Publish）**」。

---

## 步驟四：取得 `firebaseConfig` 並貼回 `index.html`

1. 在 Firebase Console 左上角點選「專案總覽」旁的 **⚙️ 齒輪** →「**專案設定**」。
2. 往下捲動到「您的應用程式」，點選網頁圖示 `</>`（新增 Web 應用程式），輸入暱稱（如 `1313入口網`）並註冊（不用勾選 Hosting）。
3. 複製畫面中顯示的 `firebaseConfig` 物件（包含 `apiKey`、`authDomain`、`projectId` 等 6 個欄位）。
4. 用文字編輯器開啟本資料夾的 `index.html`，找到頂部的 `【系統設定區】`，貼上剛複製的設定：

```js
const FIREBASE_CONFIG = {
    apiKey: "貼上您的 apiKey",
    authDomain: "您的專案ID.firebaseapp.com",
    projectId: "您的專案ID",
    storageBucket: "您的專案ID.firebasestorage.app",
    messagingSenderId: "貼上您的 messagingSenderId",
    appId: "貼上您的 appId"
};

// 確認與步驟二建立的老師信箱一致
const ADMIN_AUTH_EMAIL = "admin@1313.edu";
```

5. 存檔後重新整理網頁，頂部標籤變成 `☁️ Firebase 雲端` 即表示串接成功！

---

## 步驟五：發布到 GitHub Pages

1. 將 `index.html`（以及本資料夾其他檔案）上傳至您的 GitHub Repository。
2. 進入 GitHub Repository 的 **Settings → Pages**。
3. **Source** 選擇 `Deploy from a branch`，Branch 選 `main`（資料夾選 `/ (root)`）並點 **Save**。
4. 等待約 1～2 分鐘，即可透過 `https://<你的帳號>.github.io/<倉庫名稱>/` 開啟「1313入口網」！

---

## 常見問題 Q&A

- **Q：線上編輯 HTML 後，原本印在學習單上的 QR Code 會失效嗎？**  
  不會！線上編輯與「選新檔案覆蓋」都會保留原本的 `ID`，分享網址（`?id=xxx`）與 QR Code 完全不變。
- **Q：很長的互動 HTML 網頁（超過 1 MB）存得進去嗎？**  
  可以！程式已內建 **UTF-8 安全自動分塊儲存**，會將大型 HTML 自動切分存入 `pages/{id}/chunks` 子集合，單檔最高可支援約 10 MB。
- **Q：之後想修改管理者密碼怎麼辦？**  
  - **Firebase 雲端模式**：直接到 Firebase Console → Authentication → Users 裡重設老師帳號的密碼即可。
  - **本機預覽模式**：點網頁右上角「📖 設定說明」→ 使用內建的「SHA-256 密碼雜湊產生器」計算新雜湊值，再取代 `index.html` 中的 `ADMIN_PASSWORD_HASH`。
