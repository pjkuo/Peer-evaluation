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


## peer-lab.html — 計算機概論實習（4157）系統實作報告同學互評（2026-11-23）

https://pjkuo.github.io/Peer-evaluation/peer-lab.html（QR：`qr/peer-lab.png`；教師彙整：網址加 `#teacher`）

- 依「實習分組名單」22 組（第 X 組＝報告順序），第 12–14 週上台報告使用
- 評分 4 項各 1–10 分，加權總分 100：創新度 40%、完整度 35%、口語表達及台風 15%、Q&A 10%；建議 1 句（選填）
- 學號比對內嵌名單（只存假名雜湊＋遮罩姓名），自動帶出組別；不能評本組；未分組同學顯示最後提醒、暫不能評
- 資料：寫入「ai-empower 評量資料庫」（Hub GAS，`kind=peer-lab`、`detail.unit=cc4157-sysreport`），學號只上傳後 4 碼＋`detail.sh`；本機備份可下載 CSV
- 教師彙整（需教師碼）：同人同組取最後一次、排除名單外／未分組／評本組；評分人數 ≥5 去最高最低各 1 筆後平均；列出未評分同學；三種 CSV
- Google Drive 紀錄：「ai-empower 評量資料庫」試算表 → `peer-lab`（原始，送出即寫入）、`互評明細_4157`（公式解析、標示有效／重評舊版／評本組）、`互評彙整_4157`（各組平均、截尾平均、排名、建議彙整、56 人參與狀況）；另有每日 DB-backup 複本
- 名單異動：改 `build` 資料後重產本檔（組別、遮罩姓名、雜湊），並同步 `互評彙整_4157` 的組員與參與名單
