# Firebase 投票功能設置指南

## 步驟 1: 創建 Firebase 項目

1. 前往 [Firebase Console](https://console.firebase.google.com/)
2. 點擊「新增專案」或「Add Project」
3. 輸入專案名稱（例如：taiyue-voting）
4. 按照指示完成專案創建

## 步驟 2: 啟用 Realtime Database

1. 在 Firebase Console 中，點擊左側選單的「Realtime Database」
2. 點擊「建立資料庫」
3. 選擇「以測試模式啟動」（我們稍後會設置安全規則）
4. 選擇資料庫位置（建議選擇離台灣最近的區域，如 asia-east1）

## 步驟 3: 獲取配置資訊

1. 在 Firebase Console 中，點擊左側的「專案設定」（齒輪圖標）
2. 滾動到「您的應用程式」部分
3. 點擊「</>」圖標（網頁應用程式）
4. 輸入應用程式暱稱（例如：台越小吃店投票）
5. 複製顯示的配置資訊

## 步驟 4: 更新 landing.html

打開 `landing.html`，找到以下代碼：

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com/",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

將 `YOUR_API_KEY`、`YOUR_PROJECT_ID` 等替換為您從 Firebase Console 複製的實際值。

## 步驟 5: 設置資料庫安全規則（重要！）

1. 在 Firebase Console 中，點擊「Realtime Database」
2. 點擊「規則」標籤
3. 將規則更新為以下內容（允許讀寫，但可以根據需要調整）：

```json
{
  "rules": {
    "votes": {
      ".read": true,
      ".write": true,
      "$voteId": {
        ".validate": "newData.hasChildren(['choice', 'timestamp'])",
        "choice": {
          ".validate": "newData.val() === 'fresh' || newData.val() === 'fried'"
        }
      }
    }
  }
}
```

4. 點擊「發布」

## 步驟 6: 測試投票功能

1. 在瀏覽器中打開 `landing.html`
2. 滾動到「生春捲 VS 炸春捲」區塊
3. 點擊其中一個選項進行投票
4. 打開另一個瀏覽器視窗或標籤頁，應該能看到投票結果即時更新

## 注意事項

- Firebase 免費方案有配額限制，但對於小型投票應用來說通常足夠
- 如果不想設置 Firebase，投票功能會使用 localStorage 作為備用方案（僅在本地可見）
- 建議定期檢查 Firebase Console 中的使用量

## 疑難排解

**問題：投票後看不到結果**
- 檢查 Firebase 配置是否正確
- 檢查瀏覽器控制台是否有錯誤訊息
- 確認資料庫規則已正確設置

**問題：無法寫入資料庫**
- 檢查資料庫規則是否允許寫入
- 確認 Firebase 配置中的 databaseURL 是否正確

**問題：結果不同步**
- 確認兩個瀏覽器視窗都連接到同一個 Firebase 資料庫
- 檢查網路連線是否正常
