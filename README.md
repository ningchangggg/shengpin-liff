# 聖品傢俱 LINE 小工具（LIFF 試用版）

客人在 LINE 裡打開：樣品屋 → 案例拆解 → 上傳自家照片 → 輸入尺寸即時估價 → 預約免費丈量。
送出時用 liff.sendMessages 把預約內容傳進聖品官方帳號的聊天室（不用後端、不扣推播額度）。
在 LINE 以外的瀏覽器打開，最後一頁改成顯示文字讓客人複製。

- 設定都在 index.html 最上面：LIFF_ID、TRIAL、板材單價、樣品屋清單、櫃子款式。
- 推薦來源：連結加 ?ref=名字，例如 https://liff.line.me/<LIFF_ID>?ref=阿寧IG，會帶進預約訊息。

## 上線步驟
1. 推到 GitHub Pages（ningchangggg/shengpin-liff）。
2. LINE Developers：在聖品官方帳號同一個 Provider 下建 LINE Login 頻道（服務地區選 Taiwan，預設是 Japan 且建立後不能改），連結官方帳號。
3. 加 LIFF：Size Full、Endpoint = GitHub Pages 網址、Scope 勾 profile 與 chat_message.write、Bot link 選 On (Aggressive)。
4. 把 LIFF ID 填進 index.html 的 LIFF_ID，再推一次；頻道按 Publish（沒 Publish 只有管理員能開）。
5. 官方帳號圖文選單放「我家也要這樣」按鈕連到 https://liff.line.me/<LIFF_ID>。
