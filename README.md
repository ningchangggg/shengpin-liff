# OBIS 歐必斯 × SUNPINA 尚品宅配 LINE 小工具（LIFF 試用版）

客人在 LINE 裡打開：選套餐（一房／兩房／三房）→ 看 iPhone 內建「測距儀」App 的教學 → 每面牆大概量一次寬（頂天櫃再量一次高），照官網快速估價規則即時算出**初步報價** → 送出到聊天室，可勾「想約師傅到府精準丈量」。正式報價以師傅用 measure.html 丈量後為準。
不想自己量的客人，可直接預約免費到府丈量。

- 放套餐櫃子的牆勾「放套餐裡的衣櫃／鞋櫃／電視櫃」：套餐那座不另計價，剩下的寬度可勾「做滿」照尺寸加價；超過套餐座數會擋。
- 讀數單位預設「自動」：小於 10 當公尺、1000 以上當公釐、其餘當公分；也可以手動選。
- 資料存在客人手機（localStorage），關掉再開還在。
價格規則照官網（2026-12-22）：套餐 98,000／158,000／198,000 起；櫃體＝寬×高 m² × 7,990；按壓把手 250／支、斜切免拉手 10／cm、抽屜 2,500／個。本機預覽加 ?preview 可跳過 LINE 登入。
送出時用 liff.sendMessages 把報價單／預約內容傳進官方帳號的聊天室（不用後端、不扣推播額度）。
在 LINE 以外的瀏覽器打開，最後一頁改成顯示文字讓客人複製。

- 設定都在 index.html 最上面：LIFF_ID、TRIAL、套餐、櫃型與單價。
- 推薦來源：連結加 ?ref=名字，例如 https://liff.line.me/<LIFF_ID>?ref=阿寧IG，會帶進預約訊息。

## 上線步驟
1. 推到 GitHub Pages（ningchangggg/shengpin-liff）。
2. LINE Developers：在官方帳號同一個 Provider 下建 LINE Login 頻道（服務地區選 Taiwan，預設是 Japan 且建立後不能改），連結官方帳號。
3. 加 LIFF：Size Full、Endpoint = GitHub Pages 網址、Scope 勾 profile 與 chat_message.write、Bot link 選 On (Aggressive)。
4. 把 LIFF ID 填進 index.html 的 LIFF_ID，再推一次；頻道按 Publish（沒 Publish 只有管理員能開）。
5. 官方帳號圖文選單放「我家也要這樣」按鈕連到 https://liff.line.me/<LIFF_ID>。

## 師傅丈量模式（measure.html）
LINE 連結：https://liff.line.me/2013362117-EyXGdtEy/measure.html （本機預覽：measure.html?preview）
- 藍牙測距儀開「鍵盤模式」：點一格、按測距儀，數字自動填入；測距儀送 Enter／Tab 會跳到下一格。可讀 mm／cm／m（有寫單位照單位，沒寫照頁面設定）。
- 每面牆：寬量上中下、頂天櫃的天花板量左中右＋樑下高，一律取最小值；差 ≥ 1 cm 提醒牆面不正。
- 超過櫃型高度上限自動做到上限並提醒封板；低於下限擋住不能送。
- 確認價照官網規則算，跟客人網頁預估價比差額；在客戶的 LINE 聊天室或群組打開，按鈕直接把確認價傳進去。
- 資料存在這支手機（localStorage），關掉再開還在。
