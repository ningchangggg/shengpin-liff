# OBIS 歐必斯 × SUNPINA 尚品宅配 LINE 小工具（LIFF 試用版）

客人在 LINE 裡打開：選套餐（一房／兩房／三房）→ 上傳牆面照片 → 官網快速估價規則加櫃子 → 預約免費丈量。
價格規則照官網（2026-12-22）：套餐 98,000／158,000／198,000 起；櫃體＝寬×高 m² × 7,990；按壓把手 250／支、斜切免拉手 10／cm、抽屜 2,500／個。本機預覽加 ?preview 可跳過 LINE 登入。
送出時用 liff.sendMessages 把預約內容傳進官方帳號的聊天室（不用後端、不扣推播額度）。
在 LINE 以外的瀏覽器打開，最後一頁改成顯示文字讓客人複製。

- 設定都在 index.html 最上面：LIFF_ID、TRIAL、套餐、櫃型與單價。
- 推薦來源：連結加 ?ref=名字，例如 https://liff.line.me/<LIFF_ID>?ref=阿寧IG，會帶進預約訊息。

## 上線步驟
1. 推到 GitHub Pages（ningchangggg/shengpin-liff）。
2. LINE Developers：在官方帳號同一個 Provider 下建 LINE Login 頻道（服務地區選 Taiwan，預設是 Japan 且建立後不能改），連結官方帳號。
3. 加 LIFF：Size Full、Endpoint = GitHub Pages 網址、Scope 勾 profile 與 chat_message.write、Bot link 選 On (Aggressive)。
4. 把 LIFF ID 填進 index.html 的 LIFF_ID，再推一次；頻道按 Publish（沒 Publish 只有管理員能開）。
5. 官方帳號圖文選單放「我家也要這樣」按鈕連到 https://liff.line.me/<LIFF_ID>。
