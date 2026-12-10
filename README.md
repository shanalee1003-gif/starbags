# starbags 公開展示版

- 純靜態網站，無伺服器程式，適用 Render 免費 Static Site，亦已透過 GitHub Pages 發佈。
- 設計與原庫存空間一致的唯讀公開版：儀表盤、包包（按型號分組）、配貨、篩選（搜尋、系列、票據）及物品詳情彈窗（相冊＋燈箱）。
- 公開版欄位：編號、描述、刻印、票據、標價（HKD/CNY）、照片、系列／型號分組、鞋碼／首飾尺寸。
- 已剔除內部欄位：備註（寄賣方／結算／成本／同行價）、存放位置、寄賣狀態、已售物品、操作／出入庫記錄。
- 部署：將本儲存庫連接至 Render → New → Static Site（或以 render.yaml 建立 Blueprint），
  Build Command 留空、Publish Directory 為 `.`，即可免費發佈。
- 本頁為 2026-12-10 的庫存快照，在庫 253 件（包包 80 件、配貨 173 件）；主系統更新後需重新匯出才會同步。
- 圖片資料分存於 images_data.js、images_data2.js、images_data3.js 三個檔案（因單次推送有大小限制），頁面會一併載入。
