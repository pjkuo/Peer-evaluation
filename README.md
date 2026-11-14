完全在 GitHub Pages 上執行（不依賴 Firebase 後端），評分後立即計算總分並即時輸出畫面，且能加總計分、完整彙整於 HTML 中。
以下提供一個 純前端 + localStorage 儲存 的版本，支援：

三個科系切換（環工1A、植醫1A、養殖1A）

每個小組卡片顯示即時平均分與評分人數

每人每組僅能評分一次（使用隨機產生的評分者 ID 儲存於 localStorage）

評分後立即更新畫面，所有資料存在瀏覽器中

「匯出統計報表」功能（CSV）

額外提供「總分加總與排名」區域（顯示各組加總分數、平均分數，並依平均排序）

## peer-sp.html — 期末報告互評表（3×4 SP・AI 賦能 KPI）（2026-11-14）

https://pjkuo.github.io/Peer-evaluation/peer-sp.html（與 ai-empower/peer-sp.html 同一份程式）

- 3 階段（P1 HITL／P2 HOTL／P3 HOOTL）× 4 步驟（S1 心智圖／S2 IPO 表／S3 演算法／S4 模擬驗證）＝12 格，每格 3–4 個檢核點；勾選自動帶出 0／1／2 分，可手動調整（記入 `detail.manual`）
- 閘門：各階段 ≥6/8 且無 0 分＝通過；總分 ≥18 且三閘門通過＝KPI 達標
- 文字回饋：1 亮點、1 風險、1 提問；互評不可評本組，自評鎖定本組
- 資料：寫入「ai-empower 評量資料庫」（Hub GAS，`kind=peer-sp`），透過 `pjkuo.github.io/ai-empower/assets/cloud.js` 的佇列與退避重試；學號只上傳後 4 碼＋`detail.sh` 假名雜湊；本機另存備份，可複製／下載 CSV
- 「填入示範資料」送出的紀錄只存本機、不上傳

