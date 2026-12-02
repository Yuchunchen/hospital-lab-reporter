# WORKLOG

## 2026-12-02 — sync patterns：玉里 refHistory 起日依 HIS 設定校正（17 筆 → 2025-05-23；GOT 第三版 → 2026-01-19）

- 作者：claude（Claude Code，vhyl；依 `TASK_BRIEF_vhyl_refhistory_his_validfrom`）
- 範圍：sync-script + build（三個 html 重產）
- 變更：修改
- 檔案：hospital-lab-dialysis.html、hospital-lab-ckd.html、hospital-lab-data.html（皆為 sync／build 產出）
- 原因：patterns 依 HIS 參考值設定表 `OPDUSR.EXMLIMT` 的 `BEGINDATE`，把玉里 17 筆 refHistory 的 `validFrom` 由 `2025-06-04`（報告首見日推定）改為 `2025-05-23`，GOT 第三版由 `2026-02-02` 改為 `2026-01-19`。上下限未改。項目：TP、Albumin、GOT、GPT、RGT、TBIL、DBIL、HDLC、GluAC、BUN（兩個年齡層）、CREAT、UA、Ca、Fe、TIBC、AFP。
- 內容：`npm run sync`（`node sync-patterns.js`），未改任何程式。
- 測試：sync 成功；三個 html 的 patterns 區塊各有 `validFrom:'2025-05-23'` 18 處、`'2026-01-19'` 1 處、`validFrom:'2025-06-04'` 與 `'2026-02-02'` 0 處。patterns 端用真實檔跑 `resolveRef`（vhyl）：TP 2025-05-22→{6.6,8.7}、2025-05-23→{6.4,8.3}；CREAT 2025-05-30 女→{0.5,1}；Fe 2025-05-25 男→{65,175}；BUN 2025-05-25 45 歲男→{8.9,20.6}、60 歲女→{9.8,20.1}；GOT 2026-01-18→{11,34}、2026-01-19 與 01-25→{5,34}；AFP 2025-05-23 下限 0.89；民國年 114/05/23、115/01/19 與西元同結果。vhtt 16 個項目 × 8 個日期 × 性別 × 年齡共 1,152 組結果，修改前後雜湊相同。**未在瀏覽器實際開啟驗證**。
- 影響：重新整理 html 生效；只影響玉里 2025-05-23～06-03 上述項目與 2026-01-19～02-01 GOT 的判讀，台東不受影響。
- 相依：patterns 同日 release；viewer 同日 sync。

## 2026-11-25 — sync patterns：ALP 玉里新版參考值起日 2025-06-04 → 2025-05-23

- 作者：claude（Claude Code，vhyl；patterns 由 Cowork 改 catalog、本機 release）
- 範圍：sync-script + build（三個 html 重產）
- 變更：修改
- 檔案：hospital-lab-dialysis.html、hospital-lab-ckd.html、hospital-lab-data.html（皆為 sync／build 產出）
- 原因：patterns 把 ALP 的 vhyl 第二筆 refHistory `validFrom` 由 `2025-06-04` 改為 `2025-05-23`（依 HIS 參考值設定表 `OPDUSR.EXMLIMT` 的生效日；原值是報告首見日推定）。2025-05-23～06-03 的玉里 ALP 報告原本被套舊參考值（男 40–129、女 35–104）。上下限未改。
- 內容：`node sync-patterns.js`，未改任何程式。dialysis、ckd 兩個 html 另帶出 2026-11-08 已在 `core/` 遮蔽、當時未重產的病歷號範例（placeholder、註解、錯誤訊息改為假值 `000000123X`／`123X`），即該則「未做」所列的待重產項目。
- 測試：sync 成功；三個 html 的 patterns 區塊各有 1 處 `validFrom:'2025-05-23'`。patterns 端 `resolveRef('ALP','vhyl',…)`：2025-05-22 男→{40,129}、2025-05-23 男→{50,116}、2025-05-30 女→{46,122}；vhtt 2025-05-30 男→{34,104}。**未在瀏覽器實際開啟驗證**。
- 影響：重新整理 html 生效；只影響玉里 2025-05-23～06-03 的 ALP 判讀，台東不受影響。
- 相依：patterns 同日 release；viewer 同日 sync。

## 2026-11-10 — 規則檔改名 AGENTS.md，CLAUDE.md 改為匯入

- 作者：claude（Claude 桌面對話連結 VHYL；YC 2026-11-10 指示由 Claude 完成）
- 變更：修改
- 範圍：docs（repo 規則檔）
- 檔案：AGENTS.md（自 CLAUDE.md 改名）、CLAUDE.md、README.md
- 原因：Codex 只讀 AGENTS.md，原規則只在 CLAUDE.md，Codex 看不到。依 Claude Code 官方 memory 文件：共用規則寫 AGENTS.md，CLAUDE.md 以 `@AGENTS.md` 匯入，Claude 不會重複載入。
- 內容：`git mv CLAUDE.md AGENTS.md`，規則內文未改，只把「三個 repo CLAUDE.md 共用同一份」改為 AGENTS.md；新 CLAUDE.md 只有 `@AGENTS.md`。 README 檔案樹同步。
- 測試：Claude Code 在本 repo 啟動時載入 CLAUDE.md＋AGENTS.md；未改程式碼與 build 產出。
- 相依：patterns、viewer 同日做同樣改名；不需 sync。

## 2026-11-08 — 隱私：遮蔽病歷號（WORKLOG 與程式註解範例）

- 作者：claude（Claude 雲端工作區，與 YC 共同；YC 2026-11-08 指示「將病歷碼隱匿」）
- 範圍：core + docs（不含 build 產出）
- 變更：修改
- 檔案：WORKLOG.md、CLAUDE.md、core/body.html、core/chart-format.js、core/fetch.js、cache.js、fetcher.js、public/index.html
- 原因：本 repo 為公開 repo，WORKLOG 與程式註解、輸入框提示含真實病歷號（違反本檔「個案 chartNo 不可 commit」）。
- 內容：
  - WORKLOG：每個病歷號（含省略前導 0 的短格式）依檔內出現順序改為 `[病歷號-A]`、`[病歷號-B]`…；標籤只在本檔內一致，不同檔案的同名標籤不是同一人。
  - 程式註解、placeholder、錯誤訊息範例：改為假值 `000000123X`／短格式 `123X`。
  - 工具：`redact_mrn.py`（可重跑、結果固定；只輸出計數不輸出號碼）。
- 未做：`hospital-lab-dialysis.html`、`hospital-lab-ckd.html`、`hospital-lab-data.html` 為 build／sync 產出，其中病歷號來自 patterns catalog 註解與 core/body.html；待 patterns repo 遮蔽並 release 後，跑 `node sync-patterns.js` 一併重產。git 歷史仍含舊值，另案處理。
- 測試：遮蔽後非產出檔掃描「4–9 位數字＋1 英文字母」只剩假值與官方規格 PDF／XLS 內文；`王小明` 為既有假名保留。行為面只改 `core/chart-format.js` 錯誤訊息文字。
- 相依：patterns repo 遮蔽 → release → 本 repo sync。

## 2026-11-05 — extractLabValues 開始吃 catalog `orderNameFilter`（CREAT 不再混入尿 Cr）+ sync patterns

- 作者：claude（Claude Code，vhtt；brief `TASK_BRIEF_reporter_orderNameFilter`，與 YC 共同）
- 範圍：core + sync-script + build（dialysis / ckd 兩個 html 重產）
- 變更：修改
- 檔案：core/lab-extract.js、hospital-lab-dialysis.html、hospital-lab-ckd.html（build）、hospital-lab-data.html（legacy，只有 sync 的 patterns 區塊）
- 原因：patterns `4bbee93` 給 CREAT / eGFR 加了 `orderNameFilter` 排除尿液單（vhtt 腎利先鋒計畫 `Urine Creatinine(TT) URINE` 印 `CREAT: 101` 被當血清 Cr）。但 reporter `extractLabValues()` 從來沒檢查 `orderNameFilter`，catalog 修正只修到 viewer。
- 內容：
  - 內層迴圈在 `text.match(test.pattern)` 前加 `if (test.orderNameFilter && !ORDER_FILTER_EXEMPT.has(test.id) && !test.orderNameFilter.test(orderName)) continue;`
  - `ORDER_FILTER_EXEMPT = new Set(['BUN_pre', 'BUN_post'])`（YC 2026-11-05 選「程式端豁免」）：兩者 catalog filter（`/,/`、`/^BUN$/i`）是 viewer 時代設定；`classifyBUNPrePost()` 需要每筆 BUN 都進兩個 array 再依簽收時間／醫令名重分，開 filter 會改變 URR / KiDiTi。
  - legacy `hospital-lab-data.html` 抽值邏輯**不動**（brief 預設；非 end-user），只有 sync 帶進新 catalog。
- 實際生效範圍：目前 `LAB_TESTS`（兩個 html 都是 resolve 後的 `REPORTER_MANIFEST`）帶 `orderNameFilter` 的只有 BUN_pre / BUN_post / CREAT → 本次行為改變**只有 CREAT**（eGFR 及 staging 由 `computeDerivedValues` 從 CREAT 衍生，跟著修正）。UACR / FreePSA / UrineOB / UrineGlucose 不在 `LAB_TESTS`，brief T5 不適用。
- 測試（node fixture，vm 載入 catalog + reporter manifest + computed + date-utils + lab-extract + compute，新舊 lab-extract 對照）：
  - T1 同日血清 `Creatinine(serum): 0.9` + 尿 Cr 單 `CREAT: 101` → CREAT 只剩 [0.9]（修改前 [0.9, 101]）✓
  - T6 M/72 → eGFR 90.7（reporter 留一位小數；viewer `Math.round` 成 91）、GFRStage 正常 ✓
  - T2 `Urine total protein(TT) URINE` `T.PROT/CREAT`、合併式 `Urine Microalbumin(TT),Urine Creatinine(TT)`、vhyl `Creatinine(U)CRTN(YL)` → 都不進 CREAT ✓
  - T3 空醫令名照抓；vhyl `CR洗後分開印(YL)` 照抓 ✓
  - T4 dialysis fixture（vhtt composite + 單獨 BUN、vhyl 洗後分開印、無時間戳 tie 走 Method B）BUN_pre / BUN_post / URR / CREAT / eGFR 修改前後 snapshot **完全相同** ✓
  - 兩個 build html 內嵌 script `new Function` 解析通過。
  - **未真機驗證（T7）**：需院內網路開 reporter 重抓 brief 所列 vhtt 個案，並抽一位透析病人比對 URR / KiDiTi 匯出。
- 使用者動作：IndexedDB 存的是**抽好的值**（`labDataPut`），raw orders 另存在 orders cache；`fetchAndStore` 每次都對完整 orders 重抽 → 按「全部更新」（增量即可，不需強制重抓）就會換成正確值；沒按之前畫面仍是舊值。
- ⚠️ 順手發現（未修、另開 brief）：CKD html 的 `LAB_TESTS` 也是 `REPORTER_MANIFEST`（透析 41 項），`groups/early-ckd.js` `labManifest` 只決定畫面顯示 → CKD manifest 裡的 **BUN（generic）、UrineProtein、UrineOB、UrineGlucose、UrineCr、UPCR、UACR 七項從未被抽值**；CKD lab 表與腎平台 xlsx 這幾欄應為空，UACRStage / KDIGORisk / TaiwanCKD 缺 damage marker。以 code 閱讀 + fixture 確認 LAB_TESTS 組成，未在真機畫面確認。
- 相依：patterns `4bbee93` 先發版（已完成）；viewer 已 sync（`report.js` / `dashboard.js` 本來就吃 filter）。

---

## 2026-10-16 — sync patterns：WBC / RBC lookahead 擋回溯（尿液兩位數 range 誤抓血液值）

- 作者：claude（與 YC 共同；vhtt Cowork 改 patterns，YC 跑 sync）
- 範圍：sync-script（重跑 sync-patterns.js）
- 變更：修改
- 檔案：hospital-lab-data.html、hospital-lab-dialysis.html、hospital-lab-ckd.html（patterns block，auto-generated）
- 原因：patterns `b8e0832`——WBC / RBC 的 negative lookahead 原本只擋「數字後緊接 -」，`[\d.]+` 回溯後尿液 `WBC: 10-19` 會被截成血液 WBC=1、`RBC: 30-49` 截成 3（vhyl [病歷號-A]）。lookahead 改為 `(?![\d.]|\s*[-–]\s*\d)`。universal。
- 測試：`node sync-patterns.js` 成功；patterns 端 node 驗證血液值照抓、尿液 range 全拒。
- 影響：reload extension 生效；OPD 端 24h 內經 dist/patterns.json 自動拿到。（本條為事後補記，sync commit 當時未寫 WORKLOG）

---

## 2026-10-16 — sync patterns：UACR orderNameFilter 補 Urine Creatinine order（vhtt 拆單）

- 作者：claude（與 YC 共同；vhtt Cowork 改 patterns，YC 跑 sync）
- 範圍：sync-script（重跑 sync-patterns.js）
- 變更：修改
- 檔案：hospital-lab-data.html、hospital-lab-dialysis.html、hospital-lab-ckd.html（patterns block，auto-generated）
- 原因：patterns `e9e5f09`——vhtt 自 115/07/17 起 Microalbumin 與 Urine Creatinine 拆成兩張 order，`ALB/CR:` 印在 `Urine Creatinine(TT)`，原 `orderNameFilter: /microalbumin/i` 把它濾掉，UACR 最新值停在舊值（vhtt [病歷號-B]）。filter 改為 `/microalbumin|urine\s*creatinine|creatinine\(u\)/i`。universal。
- 測試：`node sync-patterns.js` 成功；patterns 端 node 驗證拆單抓到 158.68、合併單不變、Free PSA `RATIO:` 仍被濾。
- 影響：reload extension 生效；OPD 端 24h 內自動拿到。（本條為事後補記）

---

## 2026-07-23 — sync patterns：CBC Hb/Platelet regex 補 HB / PLT label 變體

- 作者：claude（與 YC 共同，Claude Code）
- 範圍：sync-script（重跑 sync-patterns.js，重產 data.html patterns 區塊 +
  dialysis / ckd HTML）
- 變更：修改
- 檔案：hospital-lab-data.html（patterns 區塊）、hospital-lab-dialysis.html、
  hospital-lab-ckd.html（build 產出）
- 原因：patterns 端補上 CBC Hb/Platelet regex 的 `HB:` / `PLT:` 全大寫 label 變體
  （vhyl CBC(YL) 印全大寫 HB: 與 PLT:；vhtt 同症狀）。universal pattern，兩台共用。
  已驗 [病歷號-C] / [病歷號-D] 零回歸。
- 測試：`node sync-patterns.js` 重產成功（dialysis 237.0 KB / ckd 481.8 KB）；
  內嵌 Hb = `(?:Hb|HGB|HB):`、Platelet = `(?:Platelet|PLATE|PLT):`，與 patterns 端一致。
- 相依：需 hospital-lab-patterns 先發版（本輪同步完成）；重新整理瀏覽器載入新 patterns。

## 2026-06-23 — resolveRef 年齡維 sync + age 參數本輪傳 undefined

- 作者:claude(與 YC 共同,Claude Code)
- 範圍:core(`ui-lab-view.js`)+ sync-script(重產 data.html patterns 區塊 + dialysis/ckd HTML)
- 變更:修改
- 檔案:core/ui-lab-view.js、hospital-lab-data.html / -dialysis.html / -ckd.html(build 產出)
- 原因:patterns 端 resolveRef 加第 6 參數 `patientAge`(年齡維)。reporter alarm 上色呼叫補上
  age 參數;依 brief §5 / §9.3 決策**本輪傳 `undefined`**(= age-agnostic、zero-regression)。
- 內容:`resolveRef(test.id, getMachineSource(), d, g, catList, undefined)` + 註明年齡維待補資料來源
  (reporter 的 patient.age 是目前年齡,per-row ageAtReport 串接延後)。`node sync-patterns.js` 重產。
- 測試:`node --check core/ui-lab-view.js` 綠;sync 重產 dialysis(224.8 KB)/ ckd(469.6 KB),
  HTML 內 resolveRef 為新版(grep 含 patientAge / pickEntry / ageOK)。既有透析行為不變(age=undefined)。
- 相依:需 hospital-lab-patterns 先發版(resolveRef);本輪同步完成。

## 2026-06-17 — sync patterns:viewer page 2 layout 收斂(reporter 不受影響)

- 作者:claude(與 YC 共同,Claude Code workspace root 跨 repo)
- 範圍:sync-script(重產 legacy data.html 的 patterns 區塊 + 兩個 disease HTML build)
- 變更:修改(auto-generated)
- 對應 brief:`../hospital-lab-patterns/docs/task-briefs/TASK_BRIEF_viewer_wbc_dc_section_done.md`(brief Open #3 延伸)
- 檔案:
  - `hospital-lab-data.html`:patterns 區塊重出(內含 viewer manifest snapshot,BoneDensity/Endoscopy/AbdSono col:1、DC + HIV col:2)
  - `hospital-lab-dialysis.html`、`hospital-lab-ckd.html`:`buildOne()` chain 重產
- 原因:viewer 端 page 2 layout 改成 col 1 文字報告 + col 2 DC + HIV;catalog 不變,reporter manifest 仍不收 DC / HIV,sync 跑保持 catalog snapshot 一致
- 測試:`node sync-patterns.js` 成功;disease group 行為不變(LAB_TESTS / COMPUTED_TESTS 不含 DC 即不渲染)
- 相依:hospital-lab-patterns 同輪 commit + push;hospital-lab-viewer 同輪 commit + push
- 影響:無 disease group 邏輯改動;dialysis / ckd 既有病患清單不受影響

## 2026-06-17 — sync patterns:DC section page/col 微調(reporter manifest 仍不收)

- 作者:claude(與 YC 共同,Claude Code workspace root 跨 repo)
- 範圍:sync-script(重產 legacy data.html 的 patterns/groups 區塊 + 兩個 disease HTML build)
- 變更:修改(auto-generated)
- 對應 brief:`../hospital-lab-patterns/docs/task-briefs/TASK_BRIEF_viewer_wbc_dc_section_done.md`(brief Open #3)
- 檔案:
  - `hospital-lab-data.html`:patterns 區塊重出(內含 viewer manifest snapshot,page/col 微調)
  - `hospital-lab-dialysis.html`、`hospital-lab-ckd.html`:`buildOne()` chain 觸發 patterns 區塊跟著重產出
- 原因:viewer 端 DC section 從 page 1 col 3 移到 page 2 col 4;catalog 5 條 DC pattern 不變,reporter manifest 仍不收 DC,sync 跑保持 catalog snapshot 一致
- 測試:`node sync-patterns.js` 成功;disease group 既有行為不變(LAB_TESTS / COMPUTED_TESTS 不含 DC 即不渲染)
- 相依:hospital-lab-patterns 同輪 commit + push;hospital-lab-viewer 同輪 commit + push
- 影響:無 disease group 邏輯改動;dialysis / ckd 既有病患清單不受影響

## 2026-06-16 — sync patterns:新增 DC 五分類 catalog entries(reporter manifest 不收)

- 作者:claude(與 YC 共同,Claude Code workspace root 跨 repo)
- 範圍:sync-script(重產 legacy data.html 的 patterns/groups 區塊 + 兩個 disease HTML build)
- 變更:修改(auto-generated)
- 對應 brief:`../hospital-lab-patterns/docs/task-briefs/TASK_BRIEF_viewer_wbc_dc_section.md`
- 檔案:
  - `hospital-lab-data.html`:patterns 區塊重出含 5 條新 DC catalog pattern(Neut/Lymph/Mono/Eos/Baso);groups 區塊照重出
  - `hospital-lab-dialysis.html`、`hospital-lab-ckd.html`:`buildOne()` chain 觸發,patterns 區塊跟著重產出
- 原因:patterns repo 加 DC 五分類 catalog + viewer 新 section,本輪 reporter manifest **不收** DC(brief 範圍 viewer only — 透析/CKD 案管目前不用 DC%),sync 仍然跑保持紀律,讓 reporter 端 catalog snapshot 同步最新狀態,日後若有 disease group 要用 DC 不用再補
- 測試:`node sync-patterns.js` 成功(legacy data.html markers + dialysis.html + ckd.html chain build 完成);Neut/Lymph/Mono/Eos/Baso 5 條 pattern 在三個 HTML patterns 區塊都搜得到。reporter 三 disease group 既有行為不變(LAB_TESTS / COMPUTED_TESTS resolver 不含 DC 即不渲染)
- 相依:hospital-lab-patterns 同輪 commit + push(catalog.js + viewer.js + dist/patterns.json);hospital-lab-viewer 同輪 commit + push
- 影響:無 disease group 邏輯改動,純 catalog 同步;dialysis / ckd 既有病患清單不受影響(localStorage 不動);使用者開瀏覽器看 disease HTML 不會看到 DC%(reporter manifest 無此 5 條)

## 2026-06-04 — sync patterns:Platelet regex 加 PLATE alternation

- 作者:claude(與 YC 共同,Claude Code workspace root 跨 repo)
- 範圍:sync-script(重產 3 個 disease HTML 的 patterns 區塊;chain 到 build)
- 變更:修改(auto-generated)
- 對應 brief:`../hospital-lab-patterns/docs/task-briefs/TASK_BRIEF_platelet_PLATE_alternation_done.md`
- 檔案:
  - `hospital-lab-data.html`、`hospital-lab-dialysis.html`、`hospital-lab-ckd.html`:`node sync-patterns.js` 重產(catalog Platelet 行差異;CKD HTML 雖 manifest 不含 Platelet 但 catalog 整包共用,patterns 區塊照重出)
- 原因:patterns repo 改 catalog Platelet regex 加 PLATE alternation(`/Platelet:/` → `/(?:Platelet|PLATE):/`),reporter 三 HTML 的 patterns 區塊需重 bundle。修因:ernode CBC 套餐 reportText 用 `PLATE:` label,舊 regex 漏抓,dialysis KiDiTi 匯出 field 6(Platelet)空格
- 測試:`node sync-patterns.js` 成功(legacy data.html markers + dialysis.html 216.7KB + ckd.html 461.5KB chain build);`Select-String hospital-lab-dialysis.html "Platelet|PLATE"` 第 424 行 pattern 已含 alternation。真機驗證(瀏覽器開 dialysis HTML → vhtt `[病歷號-E]` → 全部更新 → KiDiTi 匯出 field 6 5 月有 89)留待 YC 在 vhtt 機器上跑(brief T6)
- 相依:hospital-lab-patterns 同輪 commit + push;hospital-lab-viewer 同輪 commit + push
- 影響:dialysis group 受影響(Platelet 漏抓修復 + KiDiTi field 6 補完整);CKD manifest 不含 Platelet 不影響輸出;既有病患清單不受影響(localStorage 不動);reporter 6h orders cache 要點「全部更新」清才會用新 regex 重 parse

## 2026-05-28 — sync patterns:13 條 vhtt refHistory override(cross-ref 12 chart batch)

- 作者:claude(與 YC 共同,Claude Code workspace root 跨 repo)
- 範圍:sync-script(重產 3 個 disease HTML 的 patterns/groups 區塊)
- 變更:修改(auto-generated)
- 對應 brief:`hospital-lab-patterns/docs/task-briefs/TASK_BRIEF_vhtt_refHistory_batch_13_done.md`
- 檔案:
  - `hospital-lab-data.html`、`hospital-lab-dialysis.html`、`hospital-lab-ckd.html`:`node sync-patterns.js` 重產(patterns 區塊 + groups + build chain)
- 原因:patterns repo 加 13 條 vhtt refHistory override(Hb / Platelet / BUN / CREAT / GOT / GPT / ALP / UA / GluAC / HbA1c / LDL / Fe / AFP),reporter 三 HTML pattern block 需重 bundle
- 測試:`node sync-patterns.js` 成功(legacy data.html markers OK + dialysis.html 216.7KB + ckd.html 461.5KB 重 build);真機開瀏覽器跑單病人驗證留待 YC(brief §5 success #5 pending)
- 相依:hospital-lab-patterns 已 push(commit `5bcd638`);hospital-lab-viewer 已 push(commit `39e7485`)
- 影響:無 disease group 邏輯改動,純資料層更新;dialysis / ckd 既有病患清單不受影響(localStorage 不動)

## 2026-05-28 — 接 resolveRef(機器×時間×性別 ref)+ first-run 院區 modal

- 作者：claude（與 YC 共同，Claude Code workspace root 跨 repo）
- 範圍：core（ui-lab-view 上色 + storage machine helper + init first-run + body modal）+ sync-script + build
- 變更：修改
- 對應 brief：`../hospital-lab-patterns/docs/task-briefs/TASK_BRIEF_ref_range_machine_time_dim.md`（Order 5.0）
- 檔案：
  - `core/ui-lab-view.js`：數值上色的 gender-aware 區塊改為：catalog-backed in-scope test（帶 `refHistory`）→ 經 `resolveRef(test.id, getMachineSource(), d, sex, CATALOG)` 解 hi/lo；`d` 是該欄 ISO 日期（`toSortableDate`，西元）；無 refHistory（BUN_pre/post、computed、qualitative、排除項）→ 維持原 `test.lo/hi` + SOP G 性別 fallback（零 regression）。allTests = `LAB_TESTS ∩ 各 group manifest`,故 dialysis 與 CKD HTML 的 in-scope test 都吃得到（CKD 表格上色因共用 catalog-backed LAB_TESTS 自然 machine-aware；CKD 的 xlsx export 維持 universal 不動，依 YC #2/#3）
  - `core/storage.js`：新增 `getMachineSource()` / `setMachineSource()`，讀寫 localStorage `currentMachine`（**非** disease-namespace；3 HTML 同 file:// origin 共用，設一次全部生效）
  - `core/init.js`：DOMContentLoaded 末加 `if(!getMachineSource()) showMachineFirstRun()`;新增 first-run modal 邏輯（pick→confirm 兩段,§11.5 防誤選）
  - `core/body.html`：加 `#machineModal`（重用既有 `.modal-overlay` 樣式;body 由 init.js 填）
  - `build.js` + `sync-patterns.js`：patterns block 多 inline `lib/resolveRef.js`（CODE,不走 dist）
  - 重 build：`hospital-lab-dialysis.html` 213.5 KB、`hospital-lab-ckd.html` 458.3 KB;legacy `hospital-lab-data.html` 同步重 sync（其 inline 上色邏輯未改,只多 unused resolveRef + refHistory 資料）
- 測試：`node sync-patterns.js`（chain build）+ `node build.js`;node `new Function(scriptBody)` 驗兩個 built HTML 的單一 `<script>` 語法有效 + 含 resolveRef / refHistory(51) / ui-lab-view resolveRef call / getMachineSource / showMachineFirstRun / machineModal;所有手改 source `node --check` 通過
- 設計：machine 未設 → resolveRef 只 match `'*'` → universal base（seed 自 lo/hi）= **零 regression**。base seed 自 lo/hi 非 refLo/refHi（YC 2026-05-28 拍板）
- 相依：需 `hospital-lab-patterns` 先發版（catalog refHistory + lib/resolveRef.js + schema）。schema 屬破壞性改動,**push 前先問**（規則 #3）
- 尚未做：真機驗證（瀏覽器開兩個 HTML 測 first-run modal + 上色 no-regression）;整合 A+B

## 2026-05-20 — ckd_egfr_staging brief Phase A+B+C：接上 eGFR / GFRStage / KDIGORisk / TaiwanCKD computed dispatch

- 作者：claude（與 YC 共同）
- 範圍：core（compute dispatcher + ui-lab-view staging 分支 + ui-patient-crud patient param）+ styles + groups/early-ckd（computed list + exporter staging 欄）+ sync-script + build
- 變更：修改
- 檔案：
  - `core/compute.js`：完全改寫。從「URR / CaxP 兩條 hardcode if-else」改成 registry-driven dispatcher — iterate `COMPUTED_TESTS`（= REPORTER_COMPUTED），每個 id 在 `COMPUTATIONS` registry 查 compute fn。`_computeSeries()` 把 needs 拆成 lab needs vs `__patient.<field>` needs（後者從第 2 參數 patient 取）；以第一個 lab need 當 anchor，其他 needs 在同日期內 fill；缺值 → null，由 compute fn 決定是否容忍（TaiwanCKD 容、KDIGORisk 不容）。compute 出來的 entry 帶 `effectiveTime` / `signOffTime`（從 anchor entry 複製），讓 staging 跟原始 lab 落同一 cluster bucket（CKD exporter 的 `_flattenEntriesByCluster` 依賴 effectiveTime）。
  - `core/ui-patient-crud.js`：`fetchAndStore` 內 `computeDerivedValues(labValues)` → `computeDerivedValues(labValues, computePatient)`。`computePatient = { age, gender }`，優先用本次 fetch 的 `patientInfo`，fallback 到 saved `patients[]` row（首次 fetch 也有值）。age 用「current age」簡單版（brief § 風險 § 1，birthDate 推算列後續 followup）。
  - `core/ui-lab-view.js`：頂端新增 `STAGING_CLASS` 對照表（24 個 staging 字串 → 4 級 colour class）+ `stagingClass(v)` helper；rendering loop 加 `test.kind === 'staging'` 分支（在 `test.qualitative` 之前），略過數值 hi/lo 比較直接套 staging 顏色。
  - `core/styles.css`：新增 4 條 staging 配色 class（`.val-stage-normal/mild/moderate/severe`，KDIGO 對齊綠 #c8e6c9 / 黃 #fff9c4 / 橙 #ffcc80 / 紅 #ef9a9a）。
  - `groups/early-ckd.js`：`computed: []` → `['eGFR','GFRStage','UACRStage','UPCRStage','KDIGORisk','TaiwanCKD','EarlyCKD']`，移除 line 67–69 舊 backlog 註解。`exporter.formatAll` 末尾加 staging 欄（每 id 一欄，value only，無 unit/lo/hi — 字串型 staging 不需 4-tuple）。
  - `sync-patterns.js` + `build.js`：兩個 entry-point 都把 `patterns/computed.js` 一起 inline 到 patterns block（順序：catalog → normalizers → reporter → computed → resolver+aliases）。computed.js 提供 top-level `const COMPUTATIONS` + `const HELPERS`，core/compute.js dispatcher 直接讀。
  - HTML 重 build：`hospital-lab-dialysis.html` 171.7 → 193.0 KB（+21 KB 全來自 computed.js inline）、`hospital-lab-ckd.html` 412 → 437.8 KB；legacy `hospital-lab-data.html` 同步重 sync。
- 原因：CKD HTML 上線 12 天，46 個病人 0 個有 eGFR / 分期（patterns/computed.js 早寫好 + reporter `core/compute.js` 沒接）。brief `TASK_BRIEF_ckd_egfr_staging` Phase A（dispatcher 重構）+ Phase B（UI staging 欄）+ Phase C（CSV staging 欄）一次做完。
- 設計決議：
  1. staging 走 `COMPUTED_TESTS` track（不塞 REPORTER_MANIFEST）— 與現存 URR/CaxP 同架構，dialysis vs CKD 用 `GROUP.computed` array 選擇渲染哪些。dialysis 的 `computed: ['URR']` 不變 → 不顯示 staging（brief § Phase B § B3 — 透析 eGFR<15 全紅沒意義）。
  2. dispatcher 用 anchor-need-driven 而非「intersection of all needs」— 讓 TaiwanCKD 在「只有 eGFR、無 UACR / UPCR」時仍能輸出 G3a–G5 階段（compute fn 已支援），KDIGORisk 因 compute fn 自己 `if eGFR==null||UACR==null return null` 仍會 strict skip。
  3. computed entry 複製 anchor 的 effectiveTime / signOffTime — 讓 CKD exporter 的 cluster builder 把 eGFR 跟 CREAT 落同 cluster（不會出 `[early-ckd] entries missing effectiveTime` warn）。
- 測試（Node smoke test，跑完即刪 `.tmp.compute-smoke.js`）：
  1. **65y M, CREAT 1.8 / 1.6, UACR 120, UPCR 800**：eGFR 41.3 / 47.5；GFRStage CKD3b / CKD3a；UACRStage A2；UPCRStage 顯著；KDIGORisk 極高風險；TaiwanCKD 第三期 3b / 第三期 3a；EarlyCKD P2 中晚期 / P1 早期。✓
  2. **65y F, same CREAT**：eGFR 30.9 / 35.6（明顯低於男性的 41.3 / 47.5）— CKD-EPI 2021 性別係數正確套用。✓
  3. **無 UACR / 無 UPCR**：KDIGORisk = `[]`（needs 不滿足，compute fn return null）；GFRStage 仍有；TaiwanCKD/EarlyCKD 仍有（G3a-G5 不需 damage marker）。✓
  4. **URR / CaxP regression**：BUN 60/18 → URR 70%、Ca 9.2 × P 5.4 → CaxP 49.7。✓
  5. **detection-limit `<2`**：dispatcher 跑 eGFR 公式得 NaN → `isFinite` 過濾 → eGFR = `[]`。✓
- 測試（手動 / 瀏覽器）— **未做，需 YC 跑**：
  6. 開 `hospital-lab-ckd.html`、bulk-add 已知 stage 3 病人各一（vhyl + vhtt）、開檢驗資料 tab、確認新 STAGING category 出現、值顏色合理。
  7. `hospital-lab-dialysis.html` 不出現 staging 欄（GROUP.computed 仍只 `['URR']`）— regression check。
  8. CKD 匯出 csv，header 末尾應多 7 欄（eGFR / GFR 分期 / …），row 值對應 cluster 內 staging。
- 跨 repo：先 patterns repo（同日條目）push，再 viewer 跑 `node sync-patterns.js` 拿 URR / CaxP 命名（viewer 行為不變，純為 staleness 預防）；reporter 本 commit 含 inline 後的所有 HTML + core 改動，pushed 之後使用者 reload 即可。
- 相依：patterns repo 同日 commit（COMPUTATIONS naming + REPORTER_COMPUTED 擴充）+ viewer repo 同日 sync commit。

## 2026-05-19 — Session 切換 SOPs G–J:本 repo pointer 條目

- 作者:claude(與 YC 共同,在 vhyl 動手)
- 範圍:meta-process(本 repo 無 code 動;真正變動在 patterns repo)
- 檔案:無檔(僅 pointer 註記)
- patterns repo 同日 commit 加入:`docs/session-state-vhyl.md` / `session-state-vhtt.md` / `session-state-archive/.gitkeep` / `workflow-changelog.md`,PROJECT_CONTEXT § 12「Session 切換 SOPs」+ § 13「Cowork ↔ Chat mode handoff」
- Trigger 對照:「階段完成」→ SOP G(Wrap);「離開 vhyl/vhtt」→ SOP H;「接續 vhtt/vhyl/上次」→ SOP I(Resume);「結束 session」→ SOP J
- 影響本 repo:無 — 各 SOP 步驟內仍會跑「本 repo `WORKLOG.md` 加條目」(rule #2)及「git status / commit / push」(rule #3),機制不變
- 測試:N/A
- 相依:patterns repo 同 commit

## 2026-05-19 — Brief 集中:本 repo 3 條歷史 brief 搬至 patterns/docs/task-briefs/

- 作者:claude(與 YC 共同,在 vhyl 動手)
- 範圍:doc relocation(本 repo 無 code 動)
- 變更:移除
- 檔案:原 `TASK_BRIEF_step1_done.md` / `TASK_BRIEF_step1_v3_done.md` / `TASK_BRIEF_step2.md` 從 repo root 搬至 `hospital-lab-patterns/docs/task-briefs/`,加 `reporter_` 前綴 + 改成可讀描述名,step2 補加 `_done`(YC 確認當已完成)。
- 原因:.gitignore line 25 把 `TASK_BRIEF*.md` 排除,這些 brief 從未進 git → 兩台機本機版本可能 drift。集中到 patterns/docs/task-briefs/ 後第一次納入 git 追蹤、跨機可見。
- 新路徑見 patterns WORKLOG 2026-05-19 同日條目(完整對應表)。
- 影響:本 repo `.gitignore` 規則不變(future TASK_BRIEF 仍 ignored,但慣例上 brief 直接寫到 patterns/docs/task-briefs/)。
- 測試:N/A。
- 相依:patterns repo 同 commit 加入 4 個 brief 檔(本 repo 3 + viewer repo 1)。

## 2026-05-19 — Behavior rules:CLAUDE.md 加入 Coding behavior contract

- 作者:claude(與 YC 共同,在 vhyl 動手)
- 範圍:meta-rules(非 reporter code;改的是 CLAUDE.md)
- 檔案:`CLAUDE.md`(「不要做的事」前加 § Coding behavior contract,A–C 三條)
- 原因:Karpathy / Forrest Chang 12-rule CLAUDE.md(blocktempo 2026-05-14)經篩選後,挑出原規則 3(外科修改)、7(矛盾模式不混用)、8(新增前讀 caller)三條。歷史教訓對 reporter 端特別相關:Notion #3 IndexedDB migration 之前若沒先讀 `core/indexeddb-cache.js` 已遷的部分(ordersCache 已搬、labs_&lt;group&gt; 還沒搬),會誤以為已完成 — 規則 C 直接針對這類錯誤。
- Cowork 端對應的「思考規則」(#8–#11)加在 patterns/docs/cowork-project-instructions.md。
- 三 repo 共用版本:patterns / viewer / reporter 三個 CLAUDE.md 同 commit 加同一份 contract;下次規則改動需三個一起。
- 測試:N/A(規則層,不跑 build / sync)。
- 相依:patterns repo 同 commit + viewer repo 同 commit,三個 repo 一起 push。
- 來源連結:https://www.blocktempo.com/claude-code-12-rules-error-rate-3-percent-karpathy-agent/

## 2026-05-12 — sync 拉新版 catalog(RBC + GluAC negative lookahead)

- 作者:claude(與 YC 共同,在 vhyl 動手)
- 範圍:patterns 區塊 sync(無 reporter own-code 改動)
- 檔案:`hospital-lab-data.html`(legacy markers 重 sync)、
  `hospital-lab-dialysis.html`(build 重產)、`hospital-lab-ckd.html`(build 重產)
- 原因:patterns repo 同日修 RBC + GluAC regex,加 negative lookahead 擋
  vhyl URINE ROUTINE(YL) `RBC: 0-2` 和 `GLU: 4+` 誤匹配。詳見 patterns
  WORKLOG 2026-05-12 entry。
- 觸發 case:vhyl/[病歷號-F](RBC=0)+ vhyl/[病歷號-G](Sugar=4)。
- 測試:re-extract 後兩例都還原為正常血液 RBC 4.76–5.07 和血糖 125–137。
- 相依:patterns repo 同日 commit。

## 2026-05-12 — dialysis groups：BUN_post 加入 cluster-local fallback（vhyl 配對修補）

- 作者：claude（與 YC 共同，在 vhyl 動手）
- 範圍：reporter / dialysis（單檔 + 重 build）
- 檔案：`groups/dialysis.js`（line 276 一行→五行）、
  `hospital-lab-dialysis.html`（build 重產 167.3→171.7 KB）、
  `hospital-lab-data.html`（legacy sync 跟著動）
- 原因：vhyl 50-ID validation（`patterns/docs/validation_vhyl_2026-05-12.md`）發現
  `detectMonthlyDrawsFromStored` 內的 BUN_post 配對失敗率 85%（46 個病人裡
  39 個的所有 monthly cluster 完全配不上 post）。
  根因：`drawDateIso` 是用 `bucket.effectiveTime` 算 local YYYY-MM-DD，
  `bunIdx.post` 是用 `e.date` 當 key。vhyl 醫囑下單（生效時間）和實際抽血
  日期平均差 5–9 天（797 筆 BUN_pre 裡 685 筆 mismatch，最大宗 gap=9 天
  338 筆）→ cross-cluster lookup 完全 miss。
  pre 早就有 fallback 救到（line 271–274 三層 fallback），post 卻沒。
- 修法：line 276 加入和 pre 平行的 fallback。pre 和 post 在 vhyl 共用同一個
  `effectiveTime` cluster（同張醫囑下出來），所以 `bucket.byTestId.BUN_post`
  通常就有資料；vhtt 端 eff==date 時主 lookup 先命中，fallback 不會走到
  → vhtt 行為無變化。
  ```js
  const post = bunIdx.post[drawDateIso]
    || (bucket.byTestId.BUN_post && bucket.byTestId.BUN_post[0])
    || null;
  ```
- 測試：vhyl 同 50 ID(46 唯一)上跑前後對照：
  - 修前：520 monthly clusters 中只有 11 個 pre+post 配對(2.1%)，URR
    在 draw 層級只算出 11 筆，39/46 病人零配對。
  - 修後：520 中 516 配對(**99.2%**)，URR 算出 515 筆，0/46 零配對；
    剩下 4 個 pre-only 是真實當月沒抽 post 的 case。
- 相依：無。groups/dialysis.js 是 reporter repo own file，沒動 patterns。
- 跨機 handoff：`hospital-lab-patterns/docs/task-briefs/TASK_BRIEF_handoff_vhyl_to_vhtt_2026-05-12.md`
  告知 vhtt 端 git pull 即可。

## 2026-05-08 — sync 拉新版 catalog（GluAC 收緊 bare-Glucose）

- 作者：claude（與 YC 共同）
- 範圍：core / dialysis / early-ckd（sync 拉新版 patterns 區塊 + 重 build）
- 變更：自動產生
- 檔案：`hospital-lab-data.html`（patterns 區塊由 sync 更新）、
  `hospital-lab-dialysis.html` + `hospital-lab-ckd.html`（build 重產）
- 原因：patterns repo 同日修 GluAC regex — bare `Glucose:` alternation
  改成必須帶括號（site qualifier）。原 pattern 會被尿液 CHEM EXAM(TT)
  的 `Glucose: 4+` 誤匹配、把 `4` 抓成空腹血糖 mg/dL，存進
  `labs_dialysis[chartno].GluAC[]`，污染 lab 表 + URR/CaxP 旁的血糖欄。
- 測試：YC 載入新版 HTML 後，vhtt 同日有尿液常規 + 血糖的病人（如
  [病歷號-H] 115/02/26），`localStorage.getItem('labs_dialysis')` 裡
  該日期 GluAC 應為實際血糖值或缺漏，不再有尿糖 `4+` 衍生的 4。
  CKD HTML 也會走新 pattern（CKD manifest 也有 GluAC）。
- 相依：patterns repo 同日 commit（catalog GluAC pattern 收緊）。

## 2026-05-08 — sync 拉新版 catalog（FreePSA 移除 RATIO alternation）

- 作者：claude（與 YC 共同）
- 範圍：core / dialysis / early-ckd（sync 拉新版 patterns 區塊 + 重 build）
- 變更：自動產生
- 檔案：`hospital-lab-data.html`（patterns 區塊由 sync 更新）、
  `hospital-lab-dialysis.html` + `hospital-lab-ckd.html`（build 重產）
- 原因：patterns repo 同日修 FreePSA regex 移除 `RATIO` alternation。
  vhtt `Free PSA(TT)` 報告只輸出 `RATIO: 0.152` 比值（不輸出絕對濃度），
  原 alternation 把比值當成 FreePSA 濃度抓進去 → 全部被存進 labData。
  Reporter 雖然沒 highlight FreePSA 在 lab 表，但 `LAB_TESTS` 全 catalog
  resolve 進來，extractLabValues 會把 FreePSA 寫進
  `labData[chartno].FreePSA[]`。修後 vhtt 報告 FreePSA 正確留 null。
- 測試：YC 載入新版 HTML 後，vhtt 既有病人若有 PSA 紀錄，
  `localStorage.getItem('labs_dialysis')` 裡 `FreePSA` 應為空 array 或
  缺漏（除非該院區真的輸出 `Free PSA: N`）。
- 相依：patterns repo 同日 commit（catalog FreePSA pattern 修正）。

## 2026-05-08 — Phase 3: Early CKD（hospital-lab-ckd.html + 腎平台 xlsx）

- 作者：claude（與 YC 共同）
- 範圍：core / early-ckd / build / export-formats / lib
- 變更：新增 + 修改
- 檔案：
  - 新：`groups/early-ckd.js`（CKD group 模組：storageKey、空 patientFields、
    16 條 labManifest、寬鬆 detectDrawsFromStored、long-format CSV
    exporter）、`export-formats/renal-platform-xlsx.js`（23 欄 xlsx +
    `normalizeQualitative` 把 `-`/`+/-`/`1+`/`2+`/... 轉中括號 [-]/[+]/
    [++]/...）、`lib/xlsx.mini.min.js`（SheetJS 0.18.5，250 KB，從
    cdnjs 下載）、`hospital-lab-ckd.html`（build 產出，412 KB 含 SheetJS）
  - 改：`build.js`（新增 `ckd` disease config、`buildLibBlock` 注入
    SheetJS、新 `buildDiseaseInit` 寫 `window.ACTIVE_GROUP_ID`、body 多
    了 `{{HEADER_TITLE}}` / `{{ACTION_BUTTONS}}` placeholder）、
    `core/shell.html`（重排：DISEASE_INIT 移到 CORE_JS 之前；新增
    `{{LIB}}` placeholder 在 EXPORT_FORMATS 前）、`core/body.html`（h1
    與右組三按鈕改 placeholder）、`core/storage.js`（`ACTIVE_GROUP_ID`
    從 `window.ACTIVE_GROUP_ID` 讀，預設 `'dialysis'` 保 legacy 相容；
    順手 export `window.ACTIVE_GROUP`）
- 原因：reporter 第二個 disease 上線：腎臟病平台需要「檢驗數據」xlsx
  匯出（23 欄、3 行 header [key/label/unit]、yyyy/mm/dd 西元年、定性值
  中括號格式），與 KiDiTi（透析）不同格式不同欄位數。Phase 1 的 build
  pipeline 第一次實戰 — 加新 disease 只動 `groups/`、`export-formats/`、
  `build.js` config，core/* 完全沒動（patternsstorage/fetch/incremental/
  enrichment 全 reuse）。
- 具體變更：
  - **`groups/early-ckd.js`**：寫 16 條 manifest（CREAT/BUN/UA/HCT/
    GluAC/HbA1c/CHOL/TG/LDL/Albumin + 4 個尿液 + UPCR + UACR），
    `drawDetection.requiredAnyOf = ['CREAT', 'BUN']`（CKD 門診 panel
    比透析寬鬆，沒 BUN pre/post），`pickEarliestPerMonth` 跟透析一樣，
    long-format CSV exporter 對齊 dialysis 格式但無 URR/CaxP（CKD
    `computed: []`）
  - **`export-formats/renal-platform-xlsx.js`**：用 SheetJS 寫 .xlsx
    （單一工作表「工作表1」），3 行 header（key/label/unit），4 行起
    每筆 (patient × draw cluster) 一列。日期 `yyyy/mm/dd` 西元年（不是
    KiDiTi 的民國年）。OB/尿糖過 `normalizeQualitative` 轉中括號
    （`+/-` 視同陰性 `[-]`、`1+` → `[+]`、`2+` → `[++]`...，缺值留空
    不填 `[-]` — 平台會區分「未做」）。Col 15 (Urine Total Protein
    24hr) 一律留空（門診不做，brief 84 病患驗證）。Phase 1.5 勾選
    機制全自動 reuse — `getSelectedChartNos()` 控制 scope。
    檔名 `腎平台檢驗數據_YYYYMMDD.xlsx`。
  - **`build.js` 改寫**：每個 disease 配置增加 `headerTitle`、
    `libs` array（注入 `lib/<file>` 前置）、`actionButtons` HTML 字串
    （右組 3 顆按鈕標籤 + onclick）。`buildDiseaseInit` 產出
    `window.ACTIVE_GROUP_ID = "<id>";`。新 `buildLibBlock(libs)` 把
    SheetJS inline 到 `{{LIB}}`（CKD only，dialysis 不會動 += 250 KB）。
  - **`core/storage.js` 參數化**：`const ACTIVE_GROUP_ID = (typeof
    window !== 'undefined' && window.ACTIVE_GROUP_ID) || 'dialysis';`
    fallback 保 legacy `hospital-lab-data.html` 行為（legacy 沒 init
    block，自動回 'dialysis'）。
  - **`core/shell.html` 重排**：`{{DISEASE_INIT}}` 從尾巴搬到
    `{{CORE_JS}}` 之前（storage.js 在 top-level 跑 `const
    ACTIVE_GROUP_ID = window.ACTIVE_GROUP_ID || ...`，所以 init 必須
    更早執行）。新增 `{{LIB}}` placeholder 在 `{{EXPORT_FORMATS}}` 前。
  - **`core/body.html` placeholder 化**：h1 與右組三按鈕 markup 改
    `{{HEADER_TITLE}}` 與 `{{ACTION_BUTTONS}}`，build.js 各 disease 自
    填。Legacy `hospital-lab-data.html` 仍是字面文字（sync 不動 body
    markup），保留 byte-identical 行為。
- 驗證：
  - `npm run release`（patterns）— catalog 80（+4 urine） / viewer 60 /
    reporter 41 / computed 14 全綠
  - `node sync-patterns.js`（reporter）— 兩個 group 區塊（dialysis +
    early-ckd）注入 legacy + 重產 dialysis + ckd 兩個 built HTML
  - `node -c` syntax check 過兩個 built HTML 的 `<script>`
  - 自動驗證腳本確認：(1) 兩 HTML 各自 7 個 inline handler 全對應到
    top-level function；(2) 兩 HTML title / h1 正確（dialysis: 洗腎室
    檢驗資料管理 / ckd: 初期慢性腎臟病檢驗資料管理）；(3) `window.
    ACTIVE_GROUP_ID` 正確（dialysis / early-ckd）；(4) SheetJS 只 inline
    到 ckd HTML，不在 dialysis；(5) 4 個新 urine catalog id 都在 ckd
    HTML 找得到；(6) UPCR `T.PROT/CREAT` alternation 兩 HTML 都有
- YC 在實機驗收要點：
  - 開 `hospital-lab-ckd.html` → 加病患 → fetch → console 應印
    `[incremental]` 訊息；lab 表渲染（即使 CKD computed 空）
  - 點「匯出腎平台資料」→ 下載 `.xlsx`，Excel 開啟確認 23 欄、3 行
    header、4 行起資料、日期 `yyyy/mm/dd` 西元年、OB/尿糖中括號
  - 勾選 3 位匯出 → xlsx 只有 3 位
  - 「匯出csv」也正常（long-format）
  - 開 `hospital-lab-dialysis.html` → 行為與 Phase 2 / Phase 1.5
    完全一致（KiDiTi 匯出、勾選、incremental、enrichCache）
  - localStorage：`patients_dialysis` / `labs_dialysis` 與
    `patients_ckd` / `labs_ckd` 完全分離；`enrichCache`（共用）
- 相依：依賴 `hospital-lab-patterns` 同日 commit `d23d079`（catalog 加
  4 條尿液 + UPCR alternation）。本 repo 已跑 `node sync-patterns.js`。

## 2026-05-08 — Phase 1 fix: enrichCache key 改成 disease-neutral 共用

- 作者：claude（與 YC 共同）
- 範圍：core（enrichment）
- 變更：修改
- 檔案：`core/enrichment.js`、build 重產 `hospital-lab-dialysis.html`
- 原因：`enrichCache_dialysis` 存的是 `ordapno → 子頁面 raw text` 對應，
  **內容跟 disease 無關**（同一個 ordapno 在 dialysis / CKD / DM 抓回
  的 sub-page 完全一樣）。Phase 3+ 加入新 disease 時若沿用「每個
  disease 一份 enrichCache」就會重複 fetch + 重複占 localStorage。
- 具體變更：
  - `ENRICH_CACHE_KEY = 'enrichCache_dialysis'` → `'enrichCache'`
  - 加 one-time `migrateEnrichCache` IIFE（放在 `ENRICH_CACHE_KEY`
    定義之後）：開頁面時若有 `enrichCache_dialysis` 就搬到 `enrichCache`
    並刪舊 key；若兩個都存在則 merge，新 key 上的 entries 在 collision
    時優先（任何後來的 fetch 寫入新 key 都比較新）。
  - 4 個 helper（`loadEnrichCache` / `saveEnrichCache` / `enrichCacheGet`
    / `enrichCachePut`）不變 — 都已透過 `ENRICH_CACHE_KEY` 取值。
- 不動：IndexedDB raw orders cache（早就 disease-neutral）、localStorage
  `patients_*` / `labs_*`（各 disease 分開是正確設計）、legacy
  `hospital-lab-data.html`（不在 Phase 1 重構範圍）。
- 驗證：
  - `node build.js dialysis` 重產 153.9 KB；built HTML 含
    `const ENRICH_CACHE_KEY = 'enrichCache';`
  - `node -c` 過 syntax；`enrichCache` 字串在輸出 18 次（key 定義 +
    migration IIFE + 既有 helper 訊息），看起來正確
- YC 在實機驗收要點：(1) 開新版 HTML 後 DevTools → Application →
  Local Storage → 應有 `enrichCache`，沒有 `enrichCache_dialysis`；
  (2) console 應印一行 `[enrichCache] migrated...` 或 merge 訊息；
  (3) 既有 enrichCache 條目的 ordapno 不會再次 fetch sub-page。
- 相依：本 repo 內部修改，不需 patterns repo。Legacy
  `hospital-lab-data.html` 仍使用舊 key — 過渡期內若 YC 同時打開兩
  邊，cache 會分裂；不影響功能（legacy 自己 fetch 自己用），等 YC
  停用 legacy 時自然解決。

## 2026-05-08 — Phase 1: repo restructure（core/ + build.js + 1900 行 JS 拆 16 模組）

- 作者：claude（與 YC 共同）
- 範圍：core / dialysis（單檔 monolith → core/ 模組 + build pipeline）
- 變更：新增 + 修改
- 檔案：
  - 新：`core/styles.css`、`core/shell.html`、`core/body.html`、
    `core/{storage,chart-format,date-utils,fetch,indexeddb-cache,enrichment,
    lab-extract,compute,ui-tabs,ui-patient-list,ui-remove-patient,
    ui-patient-crud,ui-lab-view,ui-settings,export-utils,init}.js`
    （16 個 .js + 3 個 template/css）、`export-formats/kiditi-csv.js`、
    `build.js`、`hospital-lab-dialysis.html`（build 產出）
  - 改：`sync-patterns.js`（sync 完順手呼叫 `build.js` 的 `buildOne()`
    重產所有 disease HTML）、`package.json`（加 `build` /
    `build:dialysis` / `sync-and-build` scripts）
- 原因：`hospital-lab-data.html` 累積到 ~3700 行（含 Phase 2 KiDiTi 匯出 +
  Phase 1.5 checkbox 勾選），單檔很難 review/diff，也阻擋 Phase 3+ 多
  disease（CKD / DM / ESRD）共用 core 邏輯。Phase 1 把 ~1900 行手寫
  JS 抽到 core/，加上 `build.js` 把 core + groups + patterns +
  export-formats 串成獨立 standalone HTML（`file://` 開即可）。
- 具體決策：
  - **不用 ES modules / bundler**：core/*.js 都是頂層 function 宣告，
    build 時依固定順序 concatenate 成單一 `<script>` 區塊，跨模組呼叫
    自動可見（top-level fn declarations hoist）。比 IIFE + `LabCore.X`
    namespace 簡單、跟 monolith 行為 1:1 對齊（風險最低）。
  - **byte-identical 行為**：每個 core/*.js 都是 `hospital-lab-data.html`
    的 contiguous line range 逐字 copy（用 throwaway `__split.js` 一次
    切完，避免手抄錯）。`groups/dialysis.js` 完全不動。
  - **build.js disease 配置** — 目前只有 dialysis：
    ```js
    DISEASES = { dialysis: { title, groupId:'dialysis', exportFormats:['kiditi-csv'] } }
    ```
    Phase 3 / 4 / 5 加 ckd / dm / esrd 配置，core/ 不需動。
  - **patterns + groups**：build.js 直接 read sibling repo 的
    `patterns/{catalog,reporter,normalizers}.js` 與本 repo `groups/*.js`，
    不依賴 markers（產出 HTML 沒有 markers，是 throwaway artifact）。
    sync-patterns.js 仍維護 legacy `hospital-lab-data.html`（過渡期保留）。
  - **disease init block** 目前只是 placeholder 註解；storage.js 沿用
    `const ACTIVE_GROUP_ID = 'dialysis';` 硬碼。Phase 3 引入第二個
    disease 時再改 storage.js 讀 `window.ACTIVE_GROUP_ID`，由 build
    inject — 保留 Phase 1 byte-identity。
  - **新檔案 core/date-utils.js** 額外加 canonical `toMinguoDate` /
    `todayStr`（原本 `_kdtToMinguoDate` 私有 helper 留在 kiditi-csv.js
    不動，未來 cleanup 可整併；`todayStr` 從 export-utils 區段挪過來，
    避免 duplicate definition）。
  - **CORE_ORDER**：load order 大致按依賴（storage → date-utils →
    fetch → indexeddb → enrichment → lab-extract → compute → UI → init）。
    function 宣告自動 hoist，所以順序主要是給 IIFE
    （`migrateLegacyStorage` / `dropLegacyOrdersCache`）一個合理的執行
    順序。`init.js` 必為最後（DOMContentLoaded handler 要看得到所有 helper）。
- 驗證：
  - `node build.js dialysis` → 產出 `hospital-lab-dialysis.html`（152.8 KB）
  - 抽出 `<script>` 跑 `node -c` syntax check → 通過
  - 自動驗證腳本確認：(1) KiDiTi row literal 仍 58 欄；(2) body 裡 7 個
    inline `onclick`/`onchange`/`oninput` handler 全部對應到 top-level
    function 宣告；(3) 29 個關鍵 function（loadPatients、fetchAllOrders、
    fetchIncremental、fetchAndStore、exportKiDiTiCSV、exportCombinedCSV、
    toggleSelectAll、getSelectedChartNos、computeDerivedValues、
    enrichMissingValues、ordersCacheGet/Put、escHtml、setStatus、
    showToast、switchTab、saveSettings、downloadBlob、todayStr、
    toMinguoDate 等）全部在 concatenated script 裡找得到；
    (4) `computeDerivedValues` 只定義一次（split 後沒重複）。
- 待 YC 在實機驗收：
  - `hospital-lab-dialysis.html` 與 `hospital-lab-data.html` 並排開啟
    比對：病患清單、檢驗資料 table、KiDiTi 匯出、CSV 匯出、checkbox
    勾選、incremental fetch、sub-page enrichment、IndexedDB cache、
    `<2` detection-limit 顯示、settings 儲存等行為一致；
  - `node sync-patterns.js` 一次同步 legacy + 重產 dialysis HTML。
- 相依：本 repo 內部 refactor，**不需** patterns repo 改動，**不動**
  `groups/dialysis.js`。Legacy `hospital-lab-data.html` 保留不刪
  （migration 期間並存）。

## 2026-05-08 — Phase 1.5: 病患勾選匯出（checkbox）

- 作者：claude（與 YC 共同）
- 範圍：core / dialysis（病患清單表 + 兩個匯出按鈕）
- 變更：新增 + 修改
- 檔案：`hospital-lab-data.html`
- 原因：使用者要能挑選部分病患匯出（KiDiTi / combined CSV 都要），目前
  只能「全部一次」。core 功能（不分 disease group），所以放在主 HTML
  而不是 `groups/dialysis.js`。
- 具體變更：
  - 病患清單表最左加 `_select` 欄（width:36px、不參與 sort/filter）：
    - 表頭：`<input type="checkbox" id="selectAll" onchange="toggleSelectAll(this.checked)">`
    - 每列：`<input type="checkbox" class="patient-select" value="<chartno>" onchange="togglePatientSelect(...)">`
    - 勾選列加淡藍底 `background:#eaf4fd` + class `row-selected`。
  - 新 in-memory `selectedPatients = new Set()`（**不**持久化到 localStorage —
    重整後清除是預期行為，brief §1.3 + §7 明確指定）。
  - 新 5 個函式：`toggleSelectAll(checked)`（只動可見列）、
    `togglePatientSelect(chartno, checked)`、`updateSelectState`
    （同步 master checkbox 的 checked / indeterminate）、
    `updateSelectUI`（按鈕文字加 `(N)` 提示）、`getSelectedChartNos()`
    （回 array 或 null）。
  - `renderPatientList()` 渲染後呼叫 `updateSelectState()`（filter/sort
    / refresh 都會觸發 → 勾選狀態維持）。
  - `confirmRemovePatient()` 成功刪除後 `selectedPatients.delete(chartno)`，
    避免 dangling reference。
  - `exportKiDiTiCSV()` / `exportCombinedCSV()` 都先呼叫
    `getSelectedChartNos()`：null → 全部、array → 只匯這些。toast 顯示
    `N 位勾選` vs `N 位全部` 區分 scope。
  - 按鈕 id 沿用 Phase 2 的 `btnExportKiDiTi` / `btnExportCSV`，
    `updateSelectUI` 動態更新文字（`匯出KiDiTi資料 (3)` / `匯出csv (3)`）。
- 測試：YC 在實機驗收 — (1) 表格最左欄出現 checkbox；(2) 全選打勾 →
  全部列跟著打勾、按鈕文字變 `匯出KiDiTi資料 (N)`；(3) 取消其中一筆 →
  master checkbox 變 indeterminate（瀏覽器顯示 `—` 或半勾狀態）；
  (4) 篩選後再按全選 → 只勾可見列、不影響被篩掉的列；
  (5) 改 sort / filter → 勾選狀態保留；
  (6) 無勾選按匯出 → 匯出全部（與 Phase 2 行為一致）；
  (7) 勾選 3 位按匯出 → CSV 只有 3 位的資料；
  (8) 刪掉一位已勾選病患 → master checkbox 數字同步減 1；
  (9) 重整頁面 → 勾選清空（預期）。
- 相依：本 repo 內部修改。**不需** patterns repo 改動，**不需** 動
  `groups/dialysis.js`（group module 不感知勾選機制）。

## 2026-05-08 — Phase 2: 匯出KiDiTi資料 + button bar 改版

- 作者：claude（與 YC 共同）
- 範圍：dialysis（button bar UI + 新 exportKiDiTiCSV + sync 拉新 manifest）
- 變更：新增 + 修改
- 檔案：`hospital-lab-data.html`（button bar、新 export 函式、stale 提示
  文案同步）+ patterns 區塊由 sync 重產（FreeCa / Mg / UIBC manifest entries）
- 原因：
  1. KiDiTi 平台「檢驗記錄」需固定 58 欄 positional CSV、無 header、
     民國年 7 碼日期、Reactive→Y/Non-Reactive→N/缺值→O；reporter 之前
     只有「匯出csv」是 long-format（含 header），無法直接灌 KiDiTi。
  2. button bar 三顆按鈕改視覺層級：把「更新資料」改名「全部更新」並
     放大到與匯出按鈕同 size（primary 主動作）；新增「匯出KiDiTi資料」
     橘色大按鈕跟「匯出csv」並列。
- 具體變更：
  - § Button bar：`<button class="btn btn-primary btn-sm">更新資料</button>` →
    `<button class="btn btn-primary" style="padding:12px 32px;font-size:1.15em;
    font-weight:600;box-shadow:0 2px 6px rgba(52,152,219,0.35);margin-right:16px;">
    全部更新</button>`；其後加 `匯出KiDiTi資料` 按鈕（btn-warning，同 size）；
    既有「匯出 CSV」改文案為「匯出csv」。
  - § exportKiDiTiCSV()：依 TASK_BRIEF §3.5 完整對應 58 欄。helpers
    `_kdtToMinguoDate`（YYYY-MM-DD → RRRMMDD）、`_kdtFmtNum`（toFixed
    + 缺值留空，**不**填 0；`<2` 等非數值字串自動 → 空）、
    `_kdtMapHepYNO`（Reactive/Positive→Y、Non-Reactive/Negative→N、
    其他→O）、`_kdtCsvCell`（含 `,` 或 `"` 的字串才包引號）。
  - 月檢辨識重用 `DIALYSIS_GROUP.detectMonthlyDrawsFromStored` +
    `pickEarliestPerMonth` —— 兩個 export 用同一條 pipeline 確保日期對齊。
  - UIBC / CaxP 在 export 函式裡 inline 計算（`TIBC - Fe` / `Ca * P`），
    沒污染 `computeDerivedValues`，避免影響 viewer 端。
  - CSV 輸出：UTF-8 + BOM、CRLF line endings、無 header row、檔名
    `KiDiTi_檢驗記錄_YYYYMMDD.csv`、空值留空字串（不填 0，符合 KiDiTi
    「填 0 會列入統計」規定）。
  - patterns 區塊：跑 `node sync-patterns.js` 拉新版 LAB_TESTS（FreeCa /
    Mg / UIBC 加進 reporter manifest，dialysis 端 `extractLabValues` 才會
    store）。
  - 同步把「請先點選『新增清單』或『更新資料』」hint 改為「全部更新」。
- 測試：YC 在實機驗收 — (1) button bar 視覺：左組「新增清單」、右組
  「全部更新（藍）→ 匯出KiDiTi資料 → 匯出csv（兩顆橘）」三顆同 size；
  (2) 至少一筆透析病人有月檢資料 → 點「匯出KiDiTi資料」 → 下載
  `KiDiTi_檢驗記錄_YYYYMMDD.csv`，用 Notepad 開：UTF-8 BOM、無 header、
  每列 58 個逗號分隔欄位、日期欄位 7 碼民國年（如 `1140507`）、HBsAg /
  Anti-HCV 欄位是 Y/N/O 單字、空欄真的空（不是 0 也不是 null）；(3)
  「匯出csv」仍能正常匯出 long-format CSV（與改版前一致）；(4) 灌進
  KiDiTi 平台驗證通過。
- 相依：依賴 `hospital-lab-patterns` 同日 commit（reporter manifest 加
  FreeCa/Mg/UIBC）。本 repo 已跑 `node sync-patterns.js`。

## 2026-05-08 — ordersCache 從 localStorage 搬到 IndexedDB

- 作者：claude（與 YC 共同）
- 範圍：dialysis（fetchAndStore + confirmRemovePatient + 新 IndexedDB infra）
- 變更：修改 + 新增
- 檔案：`hospital-lab-data.html`
- 原因：incremental fetch 上線後 `ordersCache_dialysis` 在 localStorage 約
  3MB / 30 患者，逼近 5MB 上限；viewer 端用的是 IndexedDB，reporter 也跟
  上。IndexedDB 每個 origin 額度幾百 MB，quota 顧慮消失。`enrichCache_
  dialysis`（sub-page text by ordapno）體積小、成長慢，本次保留 localStorage
  不動。具體變更：
  - 新增 IndexedDB 基礎建設：`ORDERS_DB_NAME='LabReporterOrdersCache'`、
    `ORDERS_DB_VER=1`、store `orders`（keyPath=chartno）、`openOrdersDB`
    + `ordersCacheGet/Put/Delete`（pattern 對齊 viewer popup.js openDB）。
  - 移除 `ORDERS_CACHE_KEY` / `loadOrdersCache` / `saveOrdersCache`
    （localStorage helpers）。
  - `fetchAndStore`：`loadOrdersCache()[chartno]` → `await ordersCacheGet(chartno)`；
    最後的 `saveOrdersCache(...)` → `await ordersCachePut(chartno, orders)`，
    put 失敗 catch + console.warn（極少見）。
  - `confirmRemovePatient` 的 onclick 改 async → `await ordersCacheDelete(chartno)`。
  - One-time migration：top-level IIFE `dropLegacyOrdersCache` 在載入時
    `localStorage.removeItem('ordersCache_dialysis')`，舊 baseline 丟棄
    （第一次 fetch 自動重建到 IndexedDB）。
  - 同步更新 `fetchAndStore` 上方 docstring 把 "localStorage" → "storage"
    + "ordersCache_dialysis" → "raw-orders IndexedDB cache"。
- 測試：YC 在實機驗收 — (1) 新加入病人 → DevTools → Application →
  IndexedDB → `LabReporterOrdersCache` → store `orders` 應有該 chartno
  entry；(2) 立刻按 `更新資料` → console 印 `[incremental] xxxx: 1
  page(s) checked, total N`，每位病人 1 個 ernode request；(3) 移除病
  人後 IndexedDB 該 entry 消失；(4) 載入頁面後 `localStorage.getItem
  ('ordersCache_dialysis')` 應回 `null`；(5) `localStorage.getItem
  ('enrichCache_dialysis')` 不受影響（本次不動）。
- 相依：本 repo 內部修改，**不需** patterns repo 改動。Viewer 端不受
  影響（各自的 IndexedDB DB name 不同）。

## 2026-05-07 — incremental fetch（stable-frontier、ordersCache_dialysis）

- 作者：claude（與 YC 共同）
- 範圍：dialysis（fetchAndStore + 新 fetchIncremental + raw-orders cache）
- 變更：新增 + 修改
- 檔案：`hospital-lab-data.html`
- 原因：`更新資料` 對 30 位透析病人重抓 = 150–450 個 ernode API call，
  但 signed-off 報告 immutable，>95% 重抓資料一模一樣。改用 stable-frontier
  增量演算法：ernode 回傳 newest-first，逐頁掃 cached orders，遇到第
  一頁 ALL ordseq 都 known + status 不變 → 之後頁也都不變 → STOP。
  每位病人常見 1 個 API call（30 位 × 1 = 30 個 call，從 150–450 降到
  ~30）。具體變更：
  - 新增 `fetchIncremental(chartno, cachedOrders, onProgress)`：用
    `Map(ordseq → {idx,status})` 比對，新醫囑 prepend、status 變動的
    in-place overwrite cached entry，allKnown 旗標決定是否提早收手。
  - 新增 `ORDERS_CACHE_KEY = 'ordersCache_dialysis'` + `loadOrdersCache`
    / `saveOrdersCache`，結構 `{ chartno: { orders, ts } }`。30 位 ×
    ~100KB ≈ 3MB（localStorage 5–10MB 限制內）。`saveOrdersCache` catch
    quota error → 該病人下次 fall back 到 full fetch（graceful degradation）。
  - `fetchAndStore()` 改為：有 cache → 跑 `fetchIncremental` 並顯示
    `增量更新 N / T 筆`；沒 cache → 跑原本的 `fetchAllOrders` 顯示
    `已擷取 N / T 筆`。enrichment + extractLabValues + computeDerivedValues
    + demographics 流程不變。Cache 存放點在 enrichment 之後，所以
    cached reportText 已含 sub-page splice。
  - `confirmRemovePatient()`：刪 `patients_dialysis` + `labs_dialysis`
    時順手刪 `ordersCache_dialysis[chartno]`。
- 測試：YC 在實機驗收 — (1) 新加入一位病人 → console 應只看到原本的
  `已擷取 N / T 筆` 訊息；(2) 立刻按 `更新資料` → console 應看到
  `[incremental] xxxx: 1 page(s) checked, total N` 且 DevTools Network
  每位病人只有 1 個 ernode request；(3) CSV 匯出與 incremental 前一致；
  (4) 移除一位病人後 `localStorage.getItem('ordersCache_dialysis')`
  不應再有該 chartno key。
- 相依：本 repo 內部修改，**不需** patterns repo 改動。Viewer 端在
  另一個 commit 已先實作（v3→v4 cache key bump + fetchIncremental 同
  演算法）。

## 2026-05-07 — sync 拉新版 catalog（49 條 numeric capture 加 `[<>]?\s*`）

- 作者：claude（與 YC 共同）
- 範圍：dialysis（sync 拉新版 patterns 區塊）— 本 repo 端無 JS 邏輯改動
- 變更：自動產生
- 檔案：`hospital-lab-data.html`（patterns 區塊由 sync 更新）
- 原因：patterns repo 同日把 49 條沒加 `[<>]?` 的 numeric capture group
  全改成 `([<>]?\s*[\d.]+)`，讓 `<N` / `>N` 這類偵測下限值能進 pipeline。
  reporter 的 `extractLabValues()` 自 2026-05-07 起對 `<` / `>` 開頭
  capture group 已保留為 string 不 parseFloat（CLAUDE.md「Detection-limit
  values」段落），下游 alarm color / CSV / URR / Ca×P 全部既有兼容。
  本輪純粹是 regex 入口開放，本 repo JS 0 改動。
- 測試：sync 完用瀏覽器開 `hospital-lab-data.html` 既有 dialysis 病人
  清單仍正常；待真實病例 chartNo 抓到 `<N` 值的 lab（如某些 TSH /
  Ferritin 樣本）時驗收 table 顯示 literal、不再 missing。
- 相依：patterns repo 同日 commit（catalog detection-limit regex）。

## 2026-05-07 — sync 拉新版 catalog（肝炎 6 條 regex 加 i flag）

- 作者：claude（與 YC 共同）
- 範圍：dialysis（sync 拉新版 patterns 區塊）— 本 repo 端無 JS 邏輯改動
- 變更：自動產生
- 檔案：`hospital-lab-data.html`（patterns 區塊由 sync 更新）
- 原因：patterns repo 同日 catalog 6 條肝炎 regex 全加 i flag，修 vhtt
  全大寫 `ANTI-HCV` match 不到的 bug。本 repo 透過
  `node sync-patterns.js` 拉新版進 patterns 區塊（HTML 行 322–1213）。
- 測試：等 YC 重整 HTML + ↻ 重抓 [病歷號-I] → 「檢驗資料」分頁
  AntiHCV 應從 missing → 顯示 `Non-Reactive`（reporter 用 raw 定性
  顯示，不走 viewer 的 computed display dispatcher）。
- 相依：patterns repo 同日 commit（catalog hepatitis 6 條 i flag）。

## 2026-05-07 — extractLabValues 保留 `<N` / `>N` detection-limit 字串

- 作者：claude（與 YC 共同）
- 範圍：dialysis（HTML body extractLabValues）
- 變更：修改
- 檔案：`hospital-lab-data.html`
- 原因：113/11/27 那筆 `Al鋁: <2`（外送單位低於偵測下限）原本被
  `parseFloat('<2')` → NaN → drop，導致 [病歷號-I] 表格 Al 列從應有 6 筆變
  5 筆。`<2` 在臨床上不是 missing — 是「抽了，低於偵測，安全」的有效
  訊號，丟掉等於失去資訊。
- 修正：`extractLabValues` 對 capture group 開頭是 `<` 或 `>` 時，把
  trim 後的字串原樣存入（如 `"<2"`）；只有純數值才走原 parseFloat +
  normalize 路徑。下游全自動相容：
  - table 渲染：`parseFloat("<2")` → NaN → 跳過 alarm color → 直接
    顯示 `<2` 原字串（位置在表格與其他數值同一格）
  - URR / Ca×P / classifyBUNPrePost：既有 `Number(...)` + `isFinite`
    防衛跳過 NaN，計算時自動忽略含 `<>` 的值（這些 test 也不會出現
    `<>` 值，理論上不會踩到）
  - CSV 匯出：`csvCell(val)` 字串化 → CSV 出現 literal `<2`
  - normalize（unit conversion）對 `<>` 值跳過 — 目前所有帶 normalize
    的 test 都是 CBC 數量級轉換，沒人會把帶 `<>` 的值丟過去
- 測試：等 YC 重整 HTML + ↻ 重抓 [病歷號-I]：
  - 「檢驗資料」分頁 Al 列預期從 5 筆 → **6 筆**，113/11/27 的
    `<2` 應顯示為「<2」字樣、無紅／藍 alarm 顏色（low/hi 比較跳過）
  - CSV 該列 Al value 欄應為 literal `<2`
- 相依：本修正只在 reporter HTML 內 JS body，patterns/groups 區塊未動，
  不需 sync。Viewer 端 report.js 對 `<>` 值仍是 parseFloat-drop（AFP
  `<2.00` 等）— 若門診衛教單需要顯示，下次另開 task。

---

## 2026-05-07 — sub-page enrichment 第三輪：tighten chaseTests gate + diag log

- 作者：claude（與 YC 共同）
- 範圍：dialysis（HTML body enrichMissingValues 候選邏輯）
- 變更：修改
- 檔案：`hospital-lab-data.html`
- 原因：實機測 [病歷號-I] 揭露兩個 production bug：
  1. 主 reportText 已含全 6 筆 Al，只是歷史 5 筆 label 是外送 `BALR0101:`
     而不是 `Al鋁:`。catalog regex 漏 → 誤判 missing → 觸發 sub-page chase
     → CORS blocked。**根本不該觸發 sub-page**（patterns repo 已修 regex）。
  2. `chaseTests` 之前的條件是 `t.subpage || !presentIds.has(t.id)` —
     對 globally missing 的 non-subpage test（AntiHCV / AFP）會把所有
     within-cutoff order 全推進 queue。實測 queue=132 → 全部 fetch →
     全部 CORS blocked。
- 修正：`chaseTests = tests.filter(t => t.subpage && t.subpage.orderNameMatch)`
  — 只 chase 明確 opt-in 的 test（catalog 加了 subpage config）。
  Non-subpage missing 的 test 視為「主頁面找不到就算了」，避免 brute-fetch。
  UACR（viewer 用）已在 patterns repo 加 subpage.orderNameMatch opt-in。
- 測試：YC 在 [病歷號-I] 實機驗證通過：
  - console: `presentIds` 含 Aluminum、`chaseTests=['Aluminum']`、
    `qualified=0`、`queue size: 0`（6 筆 Al order 主 regex 全對到，
    完全不需 sub-page chase，0 fetch、0 CORS error）
  - 「檢驗資料」分頁 Al 列從 1 筆 → **5 筆**（114/11/28 4 + 112/12/01 3 +
    111/12/02 6 + 110/12/01 5 + 109/11/30 6；113/11/27 的 `<2` 被
    extractLabValues 的 parseFloat drop，pre-existing 限制）
- 收尾：debug log（`console.debug('[enrich] ...')`）已全部拆掉。
- 相依：patterns repo 同日 catalog 改動（Aluminum regex 加 BALR0101 + UACR
  加 subpage.orderNameMatch）— 已 sync 進 HTML patterns 區塊。

## 2026-05-07 — sub-page enrichment 第二輪：subpage tests 改 per-order chase + all-time cutoff

- 作者：claude（與 YC 共同）
- 範圍：dialysis（HTML 本體 enrichMissingValues + extractLabValues）
- 變更：修改
- 檔案：`hospital-lab-data.html`
- 原因：第一輪實作後 YC 在瀏覽器測一筆有多筆 Al 紀錄的病人，**只顯示 1 筆**。
  排查後找到兩個 bug：
  1. `enrichMissingValues` 用 binary missing 邏輯：只要 Aluminum 主頁
     有任一筆值就把整個 test 標為「present」、跳過所有 sub-page chase。
     對 OPD 單值顯示 OK，對 reporter 歷史欄位錯了。
  2. `extractLabValues` 有 12-month cutoff（只 hepatitis/HIV/RPR 例外）。
     即使 enrichment 成功 chase 到歷史 Aluminum 值，extract 階段又把
     >12 個月的丟掉。
- 修正：
  1. `chaseTests` 改成 per-test semantics：有 `subpage` config 的 test
     **永遠** chase（per-order missing — 主頁面已展開的單筆不重複抓，
     `請 Click` 的歷史筆全部去抓）；無 `subpage` config 的 test 維持
     原 binary missing。
  2. 候選清單改為 per-order 計算 `relevantTestsForOrder`：subpage-aware
     test bypass 12-month cutoff（chase 歷史年），non-subpage test 維持
     cutoff（避免無謂抓老舊 UACR-style sub-pages）。
  3. `ALL_TIME_IDS` 動態加入所有帶 `subpage` 的 test id（hepatitis 名單
     維持 hardcode），讓 enrichment 灌進來的歷史 Aluminum 不被 extract
     階段的 cutoff 二次過濾。
- 測試：待瀏覽器再驗（同一筆病人應該從 1 筆 → 多筆 Al 列）。
- 相依：viewer 端做了同步等價修正（除了 cache backend / buildSubpageUrl
  簽名 — 兩端 enrichMissingValues 演算法保持一致，方便未來新增
  sub-page-only test 時兩邊改一處邏輯就夠）。
- **已知殘留**：dialysis CSV exporter 是 monthly-row 結構，annual
  Aluminum 不會被 `detectMonthlyDrawsFromStored` 納入任一 monthly
  cluster（自己的 `生效時間`，與月檢 panel 不同），所以 CSV 雖有
  `Al value/unit/lower/higher` 欄但 cell 會空白。同樣症狀的 HBsAg /
  AntiHBs 等 annual 項目當它們剛好跟月檢同 panel 抽血時才會被收進。
  這是 CSV exporter 結構性問題，**非本輪 task scope**，先記下來。

## 2026-05-07 — 加入 sub-page enrichment + Aluminum 進 dialysis CSV

- 作者：claude（與 YC 共同）
- 範圍：dialysis + core（HTML 本體新增 enrichment 工具函式 + 整合進
  fetchAndStore；dialysis labManifest 加 Aluminum）
- 變更：新增 / 修改
- 檔案：`hospital-lab-data.html`（patterns 區塊由 sync 更新；本檔 JS
  body 新增 enrichMissingValues 區塊 + fetchAndStore 整合）、
  `groups/dialysis.js`（labManifest 加 Aluminum annual entry）
- 原因：reporter 之前完全沒 sub-page fetch 能力，年檢血鋁等
  「請 Click 才看得到」的歷史值全沒被擷取。Phase 3 把 viewer 端剛重構
  好的通用 enrichMissingValues 整套搬進 reporter HTML body：
  - getOpdwebBase / buildSubpageUrl / fetchSubpageText 同 viewer
  - enrichCache 改用 localStorage（key `enrichCache_dialysis`，shape
    `{ ordapno: { text, ts } }`），lab 報告簽收後不會變動，無 TTL
  - applySubpageText：先試主 regex（`Al鋁:`），沒中再用 catalog
    `subpage.resultPattern` + orderName 翻譯（`Result:` → 注入
    `Al鋁: N`，下游 extractLabValues regex 即可命中）
  - fetchAndStore 在 extractLabValues 前插 enrichment pass，傳入
    LAB_TESTS（= 已 resolve 的 REPORTER_MANIFEST）
  Aluminum 在 dialysis labManifest 用 `periodicity:'annual'`（不算進
  monthly-required overlap，CSV 匯出仍會出現該欄位 — exporter iterate
  整個 labManifest）。
- 測試：本檔 sync 完成、未在瀏覽器測過。建議驗收：
  - 載入 §3.1 任一有資料病人 → 表格出現「微量元素 / Al」列
  - 第二次載入 → F12 Network 0 OpdOrderReport 請求（cache 命中）
  - CSV 匯出檢查：含 `Al value/unit/lower/higher` 4 欄
  - 載入 [病歷號-J]：應顯示 `<2`（保留字串、不轉數值比較）
- 相依：依賴 `hospital-lab-patterns` 同日的 catalog Aluminum + reporter
  manifest TRACE category；已透過 `node sync-patterns.js` 拉進 HTML 的
  patterns 區塊。`enrichMissingValues` 是 manifest-driven，未來新增
  sub-page-only test 只需 catalog 加 `subpage` 配置 + reporter manifest
  + dialysis labManifest 加一筆即可。

## 2026-05-07 — 加入 docs/format-specs/ 4 組健保上傳格式規格檔

- 作者：claude（與 YC 共同）
- 範圍：core（reference 文件，無程式碼變更）
- 變更：新增（11 檔，分 4 組）
- 檔案：
  - `docs/format-specs/dm/`：糖尿病論質方案上傳格式 .txt + 說明 .pdf
  - `docs/format-specs/early-ckd/`：腎平台 個案 / 檢驗數據 / 護理衛教
    匯入格式 .xlsx（3 檔）
  - `docs/format-specs/esrd/`：腎平台 個案 / 檢驗數據 / 營養衛教 /
    護理衛教 匯入格式 .xlsx（4 檔）
  - `docs/format-specs/nhi-ckd/`：初期慢性腎臟病醫療給付改善方案上傳
    格式 .txt + 說明 .pdf
- 原因：multi-disease group 框架（dialysis / CKD / DM / COPD）後續實作
  各 group 的 CSV exporter 時，需以官方上傳格式為準。先把規格檔本體放
  進 repo，commit 後就有單一 source of truth — 後續寫 `groups/<id>.js`
  的 exporter 可直接對照欄位定義，不用每次重新到健保署/腎臟學會找檔。
- 測試：—（純 reference 文件，不參與執行）
- 相依：未來實作 dm / early-ckd / esrd / nhi-ckd group 的 CSV exporter
  時，需依本目錄規格檔對齊欄位順序 / 編碼 / 必填規則。

## 2026-05-07 — gitignore 加 .claude/，停止追蹤 settings.local.json

- 作者：claude（與 YC 共同）
- 範圍：core（gitignore + 解除追蹤本機 Claude Code 設定）
- 變更：修改 + 移除（從版本控制）
- 檔案：`.gitignore`（加 `.claude/`）、`.claude/settings.local.json`
  （`git rm --cached`，本機檔保留）
- 原因：`.claude/settings.local.json` 是 Claude Code 本機權限白名單
  （per-machine、按字尾 `local` 慣例就是本機檔），之前不慎被 git track。
  與 sibling repo `hospital-lab-patterns` 一致（彼端 commit `e77b73c`
  早已忽略 `.claude/`）。本輪一併把它從 index 移除、`.gitignore` 加上
  `.claude/`，未來本機 allowlist 累積不再進 commit。
- 測試：`git status` 顯示 `.claude/` 整個資料夾已忽略（不再列入 untracked
  也不在 modified 列）。
- 相依：無；本次純清理。

## 2026-05-07 — 跨 repo 文件大整理（patterns repo 端）coordination 記錄

- 作者：claude（與 YC 共同）
- 範圍：core（無程式碼異動，僅記錄跨 repo 文件大整理對本 repo 的影響）
- 變更：—（本 repo 無檔案變更）
- 檔案：—
- 原因：sibling `hospital-lab-patterns` 本日（2026-05-07）做了文件大整理
  — 搬移 BOOTSTRAP/COWORK_PI 到 `docs/`、新增 4 份中文 SOP（含
  `sop-claude-code-guide.md` / `sop-cowork-guide.md`）、規則 #6 重寫為
  分層更新策略、定義 workspace root CLAUDE.md 機制（Claude Code 從
  `D:\self\hospital-lab` 啟動，自行 cd 到各 repo）。本 repo 的 CLAUDE.md
  / README.md 內容未變，但下次操作建議遵循 sibling 的新指引：
  - 不再 `cd hospital-lab-reporter && claude`，改為從 workspace root 啟動
  - sync-patterns 之前先看 sibling repo `docs/learning-workflow.md` 與
    `docs/sop-claude-code-guide.md`
- 測試：—（無程式碼異動，無需開瀏覽器測）
- 相依：sibling repo `hospital-lab-patterns` 同日 commit
  `0adf376`（workspace 機制）+ `a42f5be`（搬位置）+ `6a4f6c8`（4 份 SOP）
  + `19ee557`（規則 #7）。本 repo 無 sync 需求，
  `__HOSPITAL_LAB_PATTERNS_BEGIN/END__` 與
  `__HOSPITAL_LAB_GROUPS_BEGIN/END__` 兩段標記區塊內容無變化。

## 2026-05-07 — 補齊 CLAUDE.md 檔案地圖、新建 README.md

- 作者：claude（與 YC 共同 — Cowork 模式）
- 範圍：core（repo 文件，不影響執行邏輯）
- 變更：修改 + 新增
- 檔案：
  - `CLAUDE.md`：
    - Architecture 區補上 `groups/dialysis.js` 條目（labManifest /
      detectMonthlyDrawsFromStored / CSV exporter），並標明它由
      `sync-patterns.js` 內嵌進 HTML 的 groups 標記區塊。
    - 把 `__HOSPITAL_LAB_PATTERNS_BEGIN/END__` 與
      `__HOSPITAL_LAB_GROUPS_BEGIN/END__` 兩段標記區塊明列出來，附
      2026-05-07 當下的大約行號（patterns ~322–1213，groups ~1215–）。
    - 新增 server-side stack 條目（`fetcher.js` / `server.js` /
      `cache.js` / `patients.js` / `csv-compiler.js` / `lab-mapping.js`），
      標註「目前使用者實際 flow 走的是 client-side，這些檔案非主要
      執行路徑」— 避免未來 Claude 誤改 server-side code 以為會生效
      （與 2026-05-06 BUN(AD) bug 同樣的誤判）。
    - 修正 Key Functions 表中已過時的行號區間：原表是 refactor
      前（patterns/groups 還沒拆出來時）的行號，現在 sync 之後位置
      整個位移，且 `exportAllLabData()` / `importPatients()` 已隨
      JSON 匯出移除而不存在。改成「大約行號」並補一條 Note
      提醒每次 `sync-patterns.js` 之後行號會位移，請用
      `grep -n <functionName> hospital-lab-data.html` 定位。
    - Pattern 更新流程補上 `npm run release` 步驟（validate +
      build-json），並提到 sync 同時更新 patterns + groups 兩段標記。
  - `README.md`（新建）：repo 對外簡介 — 用途、檔案清單（標出
    server-side 非主要執行路徑）、pattern source、quick start、
    feature list、隱私守則。給未進 Claude Code 的人看。
- 原因：
  - 2026-05-06 修 BUN(AD) bug 時發現 CLAUDE.md 沒提到
    `groups/dialysis.js` 的存在，也沒提到 server-side stack 是備用的，
    以致初步 debug 時誤往 `csv-compiler.js` 找 root cause；實際 bug
    在 client-side `groups/dialysis.js` 的 `detectMonthlyDrawsFromStored`。
    這次補齊檔案地圖，避免下次再走冤枉路。
  - Key Functions 表的行號過時太久 — patterns/groups 內嵌之後，
    主程式的 LAB_TESTS 從 line 363 漂到 ~1211，差將近 850 行，誤導
    性比有用性高。改成「大約行號 + 用 grep 確認」更實用。
  - README.md 此前不存在；GitHub repo 首頁直接顯示「No description」，
    不利協作。
- 測試：
  - 純文件修改，無程式碼變更，未跑 `node sync-patterns.js`。
  - 用 `grep -n` 抽查 CLAUDE.md 新表中的行號（LAB_TESTS、
    extractLabValues、computeDerivedValues、renderPatientList）皆
    對得上 `hospital-lab-data.html` 當下的位置，誤差 ≤ 5 行。
  - `hospital-lab-data.html` 未動，瀏覽器行為不變。
- 相依：
  - 不需 patterns repo 發版。
  - 不影響其他 disease group（目前只有 dialysis）。

## 2026-05-06 — 修復 CSV BUN(AD) 為空 root cause（drawDateIso 時區漂移）

- 作者：claude（與 YC 共同）
- 範圍：dialysis（前端 client-side CSV 匯出 — `groups/dialysis.js` 與
  `hospital-lab-data.html` 內 `__HOSPITAL_LAB_GROUPS__` 標記區）
- 變更：修改
- 檔案：
  - `groups/dialysis.js`：`detectMonthlyDrawsFromStored` 內
    `drawDateIso` 推導改成 local-time 格式（沿用 `getFullYear()` /
    `getMonth() / getDate()`），不再用 `bucket.effectiveTime.slice(0, 10)`。
  - `hospital-lab-data.html`：跑 `node sync-patterns.js` 重新打包
    inline groups 區塊，把上述修正同步進 HTML。
- 原因：
  - 使用者回報 `[病歷號-K]` 的 BUN(AD) 在 reporter 報表畫面正常顯示，
    但「匯出 CSV」產生的 `dialysis_export_*.csv` 中所有
    `BUN (AD) value / lower / higher` 全空，只有 `BUN (AD) unit` 有值
    （unit 從 catalog 直接抓）。BUN(BD) 全部正常。
  - 「匯出 CSV」按鈕完全跑在 client side
    （`hospital-lab-data.html:2940-2955` `exportCombinedCSV` →
    `loadLabData()` → `GROUP.exporter.formatAll`，再進
    `groups/dialysis.js` 的 `detectMonthlyDrawsFromStored`），
    本 repo 內 `fetcher.js / server.js / csv-compiler.js` 那條
    server-side stack 跟使用者實際 flow 無關。
  - root cause 在 `detectMonthlyDrawsFromStored`：
    1. `bucket.effectiveTime` 是用 `Date.toISOString()` 產生的 UTC ISO
       字串（`parseOrdersPage` line 1920 `effectiveDt.toISOString()`）。
    2. `drawDateIso = bucket.effectiveTime.slice(0, 10)` 直接砍前 10
       字元 → 在 TPE (UTC+8) 拿到的是「**前一天**」的 UTC date。
       例：Taiwan local 2026-04-14 00:00 → ISO `2026-04-13T16:00:00Z`
       → slice(0,10) = `2026-04-13`。
    3. `bunIdx.post[drawDateIso]` 卻是用 entry `e.date` 當 key，而
       `e.date = toSortableDate(dateObj)` 用的是 local 的
       `getFullYear()/getMonth()/getDate()` → key 是 `2026-04-14`。
    4. UTC `2026-04-13` ≠ local `2026-04-14` → 永遠 miss → CSV 的
       `BUN (AD) value` 全空（unit / lower / higher 三欄是從 catalog
       直接抓的，所以 unit 還在）。
  - 為什麼 BUN(BD) 沒事：`pre` lookup 有 fallback
    `bucket.byTestId.BUN_pre[0]`（pre entry 跟 panel 在同一個
    effectiveTime 叢集），所以 `bunIdx.pre[drawDateIso]` miss 了還能
    從 bucket 裡撿回來；`post` lookup **沒有 fallback**，因為 post 是
    自己的 effectiveTime 叢集，不在 pre bucket 內。
  - 為什麼 labview 螢幕顯示是對的：螢幕走的是
    `resolveBunClustersFromStored`（line 1549–1582），它用
    `_indexBunByDate` 直接拿 `e.date` 做 key、`Object.keys(preIdx ∪ postIdx)`
    迭代，pair 邏輯不依賴 `effectiveTime` 推算的 drawDateIso，所以時區
    漂移不影響它。
- 測試：
  - 用 `node -e` 確認時區行為：在 TPE，`new Date(2026, 3, 14).toISOString().slice(0,10)`
    = `2026-04-13`，但 local 格式為 `2026-04-14` — 完全符合假設。
  - 修法只動 drawDateIso 的推導路徑（同一個 Date 物件改用 local
    accessors），不變更 bucket 邏輯也不動 BUN_pre/BUN_post 陣列內容。
  - 手動驗證（瀏覽器）由使用者：
    1. 重新整理 `hospital-lab-data.html`（拿到新版 inline groups）。
    2. 不需要重抓資料 — 修法只影響 reader 端。
    3. 點「匯出 CSV」→ 開啟 CSV，確認 `BUN (AD) value` 欄位有值。
    4. 比對 `[病歷號-K]` 螢幕 vs CSV 的 BUN(AD)，應一致。
- 相依：
  - `hospital-lab-patterns` 不需動。
  - `hospital-lab-viewer` 不需動。
  - 不影響其他 disease group。
  - 不影響 cache，不需重抓資料。

## 2026-05-06 — Sync EarlyCKD 非 CKD 時回傳「正常」(Phase C)

- 作者：claude（與 YC 共同）
- 範圍：sync-script
- 變更：修改（純 sync timestamp，不動 reporter 自身邏輯）
- 檔案：
  - 重跑 `node sync-patterns.js`，從 sibling repo `hospital-lab-patterns`
    （commit `437683c` — `EarlyCKD` 非 CKD 時改回傳 `'正常'`）拉取最新
    來源。
  - `hospital-lab-data.html`：本輪只有兩處 timestamp 刷新
    （`__HOSPITAL_LAB_PATTERNS_*__` 與 `__HOSPITAL_LAB_GROUPS_*__`），
    inline 內容無 catalog/manifest 變動。新版
    `Synced at: 2026-05-05T22:04:10.016Z`。
- 原因：
  - patterns repo 的 Phase A 改動只動到 `patterns/computed.js`
    （`EarlyCKD()` 第二個 return 由 `null` 改成 `'正常'`），catalog 與
    reporter manifest 都沒動。
  - reporter 的 `sync-patterns.js` 只 inline `catalog.js` /
    `normalizers.js` / `reporter.js`，**沒有 inline `computed.js`**，
    所以 patterns 端的 `EarlyCKD()` 函式本來就不在 reporter HTML 內。
  - 即使 inline，也無作用 — `REPORTER_MANIFEST`（line 1083–1155）並未
    列入 `EarlyCKD` / `TaiwanCKD` / `UACR*` / `UPCR*` / `KDIGORisk` /
    `GFRStage`，`_resolveManifest()` 解析後的 `LAB_TESTS` 不會包含這些
    早期 CKD 分期 id；reporter UI 表格不會渲染這欄。
  - reporter 自身的 `computeDerivedValues()`（line 2195–2234）也只處理
    `URR` 與 `CaxP` 兩個透析專用 computed，沒有 client-side render
    EarlyCKD 的迴圈 — 對應 task brief Phase C step 2 的「如無，純 sync
    即可」分支。
- 測試：
  - `git diff hospital-lab-data.html`：2 inserts / 2 deletes，僅兩處
    sync timestamp，inline catalog / manifest / groups 內容
    byte-identical。
  - 用 grep 確認 reporter HTML 內仍只有一處 `EarlyCKD` 出現（catalog
    entry line 643），沒有任何 reporter manifest 或 client-side render
    引用。
  - 預期效果：reporter UI 行為與本輪 sync 前完全一致（不會渲染
    EarlyCKD 欄；亦不受 patterns 端「非 CKD 時顯示正常」邏輯影響）。
  - 瀏覽器手測：本輪 claude 端無法直接開瀏覽器，由使用者重整
    `hospital-lab-data.html` 後快速確認既有透析病人列表與檢驗表格無
    異常即可（不期待出現新欄位）。
- 相依：
  - 需要 `hospital-lab-patterns@437683c` 已 push（已確認 origin/main
    在 437683c，本地 sync 已成功讀到）。
  - Phase A（patterns computed.js）+ Phase B（viewer report.js +
    patterns-computed.js sync）為前置；本 phase 為三 repo 連動最後
    一棒，本次 reporter 端為 no-op sync 留底以保 timestamp 一致性。
  - 不影響其他 disease group（CKD / DM / COPD）。

## 2026-05-06 — Sync 肝炎顯示集中化 (Item B Phase 3)

- 作者：claude（與 YC 共同）
- 範圍：sync-script
- 變更：修改（純 sync，不動 reporter 自身邏輯）
- 檔案：
  - 重跑 `node sync-patterns.js`，從 sibling repo `hospital-lab-patterns`
    拉取最新 catalog（含 Item B 肝炎顯示集中化）。
  - `hospital-lab-data.html`：HTML inline pattern block
    （`__HOSPITAL_LAB_PATTERNS_*__`）新增 5 條 catalog entry、修改
    1 條既有 entry，並把既有 HCV computed wrapper 補上 `needs`：
    - 新：`HBsAgTiter`（`HBsAg:\s*([\d.]+)`）— viewer computed 用的
      raw 數值滴度。
    - 新：`AntiHBsTiter`（`Anti-HBs:\s*([\d.]+)`）— 同上。
    - 新：`AntiHCVTiter`（`(?:HCV Ab|Anti-HCV):\s*([\d.]+)`）— 同上。
    - 新：`HBsAgDisplay`（`computed:'HBsAgDisplay'`,
      `needs:['HBsAg','HBsAgTiter']`）— viewer 顯示用 wrapper。
    - 新：`AntiHBsDisplay`（`computed:'AntiHBsDisplay'`,
      `needs:['AntiHBs','AntiHBsTiter']`）— 反向 polarity wrapper
      （Reactive=有抗體=normal）。
    - 改：既有 `AntiHBs` raw 條目同步對齊 vhyl 樣式
      `Anti-HBs\s*(?:\((?:TT|YL)\))?:\s*([^\s\d]\S*)`（Issue 2 順手
      帶進來）。
    - 改：既有 `HCV` computed 條目補上 `needs:['AntiHCV','AntiHCVTiter']`。
  - Groups block（`__HOSPITAL_LAB_GROUPS_*__`）僅 timestamp 刷新，
    內容無變動。
- 原因：
  - Item B Phase 1（patterns）、Phase 2（viewer）已完成；Phase 3
    要求 reporter 只跑 `node sync-patterns.js`，不改 code。
  - sync 腳本是 inline 整份 catalog（不只 reporter manifest 內條目），
    所以 5 條新 entry 都會進 inline block。但 `_resolveManifest()`
    只 resolve `REPORTER_MANIFEST` 列出的 id → reporter UI 仍只渲染
    raw `HBsAg` / `AntiHBs` / `AntiHCV`，新加的 Titer / Display 條目
    不會出現在表格。
  - 跟 Phase 3 第 7 節「reporter 不變」的設計一致。
- 測試：
  - `git diff hospital-lab-data.html`：47 inserts / 4 deletes，全部
    集中在 catalog block 內肝炎區段 + 兩處 sync timestamp。沒有任何
    reporter 邏輯（`extractLabValues` / `viewPatientLab` /
    `parseOrdersPage` 等）被動到。
  - reporter manifest（patterns/reporter.js）沒列入 `HBsAgDisplay` /
    `AntiHBsDisplay` / `*Titer`，所以 `_resolveManifest()` resolve 出
    的 `LAB_TESTS` 仍只含舊有 raw 條目，UI 表格不會多欄。
  - 瀏覽器手測（由 YC 執行）：fetch vhyl `[病歷號-L]`，確認 HBsAg /
    Anti-HBs / Anti-HCV 表格欄位仍顯示 raw `Non-Reactive` /
    `Reactive`，沒有被誤套成 viewer 的「正常 (HBsAg 0.21)」格式。
- 相依：
  - 需要 `hospital-lab-patterns` Phase 1 已 push（包含 5 條新
    catalog entry + computed.js 三個顯示函式）— 本次 sync 已成功
    讀到，視為已 push。
  - 不影響其他 disease group（CKD / DM / COPD）。
  - 不影響 reporter 的任何既有行為（pure sync）。

## 2026-05-06 — Sync GPT/RGT/BUN/CREAT/UA gender-aware hiM/hiF (Phase C)

- 作者：claude（與 YC 共同）
- 範圍：sync-script
- 變更：修改（純 sync，不動 reporter 自身邏輯）
- 檔案：
  - 重跑 `node sync-patterns.js`，從 sibling repo `hospital-lab-patterns`
    （commit `4a1a0b9`）拉取最新 catalog。
  - `hospital-lab-data.html`：HTML inline pattern block
    （`__HOSPITAL_LAB_PATTERNS_*__` 標記區）刷新，GPT / RGT / BUN /
    CREAT / UA 共 5 個 entry 各加上 `hiM` / `hiF` 兩個欄位（BUN 另
    多一行 `notes` 說明 fallback 25.7 的設計緊縮）。Groups block
    （`__HOSPITAL_LAB_GROUPS_*__`）僅 timestamp 刷新。新版
    `Synced at: 2026-05-05T20:59:51.004Z`。
- 原因：
  - patterns repo 於 2026-05-05 push commit `4a1a0b9` 把 Issue 1
    backlog 第 1 條收尾 — 5 條原本 `hi` 鎖男性、女性中段值漏 alarm
    的 catalog entry 補上 gender-aware threshold。
  - 跨 repo 副作用清單第 3 步：reporter 是 inline pattern block，
    沒有 runtime fetch 機制，必須靠 `sync-patterns.js` 重打包。
  - 2026-05-05 Phase 3 已把 `viewPatientLab()` 的 alarm 計算改成
    gender-aware（line ~2864–2869，依 `patient.sex` 挑 `hiM/hiF` 或
    `loM/loF`，未知性別退回 `lo/hi`）。本輪 5 條新欄位會自動被
    既有邏輯吃進，**不需改 reporter code**。
- 測試：
  - `git diff hospital-lab-data.html`：5 條 entry 全部正確帶入
    `hiM/hiF`，兩處 timestamp 刷新，無其他變動（18 inserts / 7
    deletes，全部集中在 catalog block + 兩個 sync timestamp）。
  - 用 grep 確認 inline pattern block 已含 `hiM:45, hiF:34`（GPT,
    line 453）、`hiM:55, hiF:38`（RGT, 462）、`hiM:20.6, hiF:18.7`
    （BUN, 551）、`hiM:1.2, hiF:1.0`（CREAT, 584）、`hiM:7.7, hiF:6.2`
    （UA, 594）。Phase 3 既有的 6 條 RBC/Hb/HCT/Fe/TIBC/Ferritin
    `loM/hiM/loF/hiF` 仍在原處（line 378/387/397/710/719/736）。
  - 預期效果：
    - 女性病人 GPT 40 → 紅（女 hi 34）；男性 GPT 40 → 黑（男 hi 45）
    - 女性 BUN 19 → 紅（女 hi 18.7）；男性 BUN 19 → 黑（男 hi 20.6）；
      未知性別 BUN 19 → 黑（fallback hi 25.7）
    - CREAT / UA / RGT 同模式
  - 瀏覽器手測：本輪 claude 端無法直接開瀏覽器，由使用者重整
    `hospital-lab-data.html` 後肉眼確認男女病人的肝腎功能列。
- 相依：
  - 需要 `hospital-lab-patterns@4a1a0b9` 已 push（已確認 origin/main
    在 4a1a0b9）。
  - Phase A（patterns）+ Phase B（viewer sync）為前置；本 phase
    為三 repo 連動最後一棒。
  - 只動 dialysis pattern 區塊；CKD / DM / COPD groups block 內容
    無變動。

## 2026-05-05 — reporter 對齊性別感知 threshold (Phase 3)

- 作者：claude（與 YC 共同）
- 範圍：dialysis（reporter 端 alarm 邏輯）+ sync-script
- 變更：
  - 重跑 `node sync-patterns.js`，把 `hospital-lab-patterns` 最新
    catalog 的 6 條 gender-aware 欄位（`loM` / `hiM` / `loF` / `hiF`）
    拉進 `hospital-lab-data.html` 的 inline pattern block。
  - 修改 `viewPatientLab()` 內部表格渲染處（line ~2845 附近）的數值
    alarm 計算：依 `patient.sex`（`'M'` / `'F'`）挑選對應的
    `loM/hiM` 或 `loF/hiF`；性別未知時退回 `lo` / `hi`（在這 6 條
    對應的是 manifest `hi:null lo:null`，等同維持原本不亮 alarm）。
- 檔案：
  - `hospital-lab-data.html`
    - inline pattern block（`__HOSPITAL_LAB_PATTERNS_*__` 標記區）
      重 sync；6 條 entry（RBC / Hb / HCT / Fe / TIBC / Ferritin）
      resolved 後的形狀為 `lo:null hi:null`（manifest override）
      + `loM/hiM/loF/hiF`（catalog 新欄位，manifest 沒這個 key 所以
      `Object.assign({},catalog,manifest)` 不會覆蓋掉）。
    - `viewPatientLab()`：alarm 計算分支加 gender pick + fallback
      註解，邏輯與 TASK_BRIEF 第 7 節範例對齊。
- 原因：
  - vhyl [病歷號-L]（女）Fe 58 被 viewer 誤判過低 → patterns repo
    引入 `loM/hiM/loF/hiF` 後，viewer 已修；本 phase 把 reporter
    也同步上去。
  - 使用者選擇 (α) 方案：接受 reporter 透析表開始亮 RBC / Hb / HCT /
    Fe / TIBC / Ferritin 6 條 gender-aware alarm，**不在 manifest
    補 `loM/hiM/loF/hiF:null`** 蓋掉 catalog 新欄位。即:這 6 條
    在 reporter 從「永遠不亮 alarm」→「依性別亮 alarm」是有意的
    視覺變更，不是 regression。
- 驗證：
  - sync 後肉眼檢查 inline pattern block：6 條 catalog entry 都帶
    `loM/hiM/loF/hiF`（line 372-398, 693-727），manifest 那邊保留
    `hi:null lo:null` 不動（line 1032-1089），合併後 resolved
    entry 同時有兩組（catalog 新欄位活的、manifest 把舊欄位 null）。
  - 用 node 跑 standalone 模擬 resolver + 新 alarm 邏輯，跑完
    TASK_BRIEF 第 8 節 11 個樣本 + 額外 6 個 RBC/HCT/TIBC 樣本
    （共 17 個），全部 pass：
    - 女 Fe 58 → normal（F lo:50）✓
    - 男 Fe 58 → val-lo（M lo:65）✓
    - 女 Hb 13 → normal、男 Hb 13 → val-lo ✓
    - 女 Ferritin 250 → val-hi（F hi:204）✓
    - unknown 性別 Fe 58 → normal（reporter 在這 6 條 fallback
      到 `lo:null hi:null`，不亮 alarm；對「不誤判」目標仍成立）。
  - 瀏覽器手測：本輪 claude 端無法直接開瀏覽器，由使用者重整
    `hospital-lab-data.html` 後肉眼確認男女病人的鐵代謝列。
- 相依：
  - 需要 `hospital-lab-patterns` 已 push（catalog.js 包含
    `loM/hiM/loF/hiF` 6 條欄位）。Phase 1 + Phase 2 已完成，
    本 phase 為三 repo 連動的最後一棒。
  - 其他 disease group（CKD / DM / COPD）尚未上線；本變更只動
    dialysis 渲染路徑，groups block 內容無變動。
  - Backlog（不在本輪）：GOT / GPT / RGT / BUN / CREAT / UA 6 個
    test 的 `hi` 鎖男性、女性中段值漏 alarm，等使用者實際遇到再
    開新 brief。

## 2026-05-05 — Sync vhyl 5 條 regex 放寬（HBsAg / AntiHCV / AFP / TSAT / Fe）

- 作者：claude（與 YC 共同）
- 範圍：sync-script
- 變更：重 sync（不改 reporter 自身邏輯）
- 檔案：
  - 重跑 `node sync-patterns.js`，從 sibling repo
    `hospital-lab-patterns`（commit `58eed17`）拉取最新 catalog。
  - `hospital-lab-data.html`：HTML inline pattern block
    （`__HOSPITAL_LAB_PATTERNS_*__` 標記區）刷新，HBsAg、AntiHCV、AFP、
    TSAT、Fe 共 5 個 entry 的 `pattern` 已替換（每條上方帶
    `// vhyl sample (2026-05-05): ...` 註解）。Groups block
    （`__HOSPITAL_LAB_GROUPS_*__`）也刷新時間戳，內容無實質變動。
    新版 `Synced at: 2026-05-05T15:09:27.196Z`。
- 原因：
  - 使用者回報 vhyl 病人 [病歷號-L] 的 HBsAg / Anti-HCV / AFP、
    [病歷號-M] 的 Fe 在 reporter 漏顯示；連帶發現 TSAT 舊 regex
    `/SAT:/` 對 vhyl 的 `TS:` label 不命中。
  - patterns repo 已於 2026-05-05 push commit `58eed17`，依跨 repo
    副作用清單，reporter 必須重 sync（reporter 是 inline pattern block，
    沒有 runtime fetch 機制，所以只能靠 sync + 使用者拿新 HTML）。
- 驗證：
  - `git diff hospital-lab-data.html` 確認 5 條 pattern 全部正確替換、
    `// vhyl sample (...)` 註解都已帶入。
  - patterns repo 端的 `npm run release` + spot-check（18/18 pass）已
    覆蓋 regex 行為驗證；reporter 端只是純粹 re-bundle，無新 logic。
  - 預期：reporter 重 fetch [病歷號-L] 後，HBsAg / Anti-HCV / AFP / TSAT
    在表格與 CSV 都會出值（`Non-Reactive` / `Non-Reactive` / `< 2.00` /
    `22`）；[病歷號-M] 的 Fe 若仍漏 → 表示該病人未抽 Fe，另案。
- 相依：
  - `hospital-lab-patterns@58eed17`、`hospital-lab-viewer` 已同步在
    2026-05-05 sync + push。三個 repo 一起推完才完整覆蓋 vhyl 修正。

## 2026-05-05 — Milestone 收尾：revision 1 + hotfix v1 + hotfix v2 全數驗證合併

- 作者：claude（與 YC 共同）
- 範圍：dialysis、core、docs
- 變更：修改（純文件補完 + sync timestamp 刷新；不動 logic）
- 檔案：
  - `CLAUDE.md`：補完截至 2026-05-04 為止的設計決策段落 — CSV 匯出
    格式（long format, value/unit/lower/higher 4-tuple）、demographics
    自動填入規則、action bar 三鈕配置、patient list sort/filter+per-row
    actions、BUN 前/後分類（Method A dateObj + Method B orderName
    fallback）、月檢識別新邏輯（叢集鍵=完全相同 `生效時間`、依 `簽收時間`
    排前後、同月多次取最早）。
  - `hospital-lab-data.html`：重新跑 `node sync-patterns.js`，刷新
    `__HOSPITAL_LAB_PATTERNS_*__` 與 `__HOSPITAL_LAB_GROUPS_*__` 兩個
    標記區塊的 `Synced at:` 時間戳。Patterns 與 groups 內容本身未變
    （patterns repo 在這個 milestone 沒有新發版）。
- 原因：
  - 透析 reporter 從 revision 1（2026-05-04 落地）→ hotfix v1（同日
    BUN(AD) 修復＋action bar 重排）→ hotfix v2（patient list sort/filter
    + per-row ↻/✕）已連續 merged 並由 YC 在實機驗證行為符合預期。
  - 距離上次 push 已累積三筆 commit，把 working tree 收乾淨並把這段時間
    的設計決策定影到 CLAUDE.md，方便日後追溯。
- 測試：
  - 不改 logic，所以本次無新增測試。
  - 行為驗證已記錄在前述三筆 entries（revision 1 / hotfix v1 / hotfix v2）。
  - 程式內**無殘留 `console.debug`**（grep 確認；只剩 hotfix v1 已知的
    `[BUN]` `console.warn` Method B fallback，預期保留）。
- 相依：
  - 不需要 `hospital-lab-patterns` 先發版（內容未變，僅刷新 sync 時間戳）。
  - 與 `hospital-lab-viewer` 互不影響（兩者各自從 patterns 拉 mapping，
    不互相 import）。
- 行政：
  - 把 `TASK_revision1_hotfix2_BRIEF.md` rename 成 `_done.md`，與
    `TASK_revision1_BRIEF_done.md` / `TASK_revision1_hotfix_BRIEF_done.md`
    對齊。`TASK_BRIEF_step2.md` 為未來工作 parking lot，保留原檔名。

## 2026-05-05 — Revision 1 hotfix v2：按鈕重排 ＋ 列內動作 ＋ 可排序可篩選表頭

- 作者：claude（與 YC 共同）
- 範圍：ui
- 變更：新增、修改
- 檔案：
  - 修改 `hospital-lab-data.html`（純 UI 層；不動 fetcher / parser /
    exporter / storage shape）：
    - **動作列重排**：`更新資料` 從左群組（`新增清單` 旁）移到右群組
      `匯出 CSV` 左側。語意上把「對既有清單操作」的兩個動作收攏到右邊，
      左邊只剩唯一的「丟新 ID 進清單」動作。`更新資料` 維持原本中等大小，
      只有 `匯出 CSV` 仍是放大主要動作。
    - **列內動作（per-row actions）**：每列新增 `↻`（單筆重抓）按鈕在
      既有 `✕`（移除）按鈕旁。`↻` handler `refreshOnePatient(chartno, btn)`
      共用 top-level `fetchAndStore()` pipeline；fetch 期間 button disable
      並把字符換成 `⟳`，完成後重繪整列；失敗時還原按鈕並顯示 toast。
    - **可排序 / 可篩選表頭**：`<thead>` 改為 JS 渲染（`#patientHead`），
      由新 `buildPatientColumns()` 設定每欄的 sort/filter 屬性：
        - `chartno` / `name`：text 篩選 + `localeCompare('zh-TW')` 排序
        - `sex`：enum 篩選（全部 / M / F）+ string 排序
        - `age`：text 篩選 + numeric 排序（NaN 永遠排在尾部）
        - `dialysisDays` / `shift`（由 `GROUP.patientFields` 動態產生）：
          enum 篩選（全部 / 各 option）+ `enumUnsetLast` 排序
          （`未設定` 不論方向都在最底）
        - `最後更新`：numeric 排序（無篩選）
        - `動作`：無篩選、無排序
      表頭兩列：第一列為可點擊欄名（含 `▲ / ▼ / 無` 指標），第二列為
      篩選輸入框（text input 或 enum select，第一個選項固定 `(全部)`）。
    - **狀態持久化**：新增 `STORAGE_KEYS.patientSort`（`patients_dialysis_sort`）
      與 `STORAGE_KEYS.patientFilters`（`patients_dialysis_filters`），
      用 `loadSortState` / `saveSortState` / `loadFilterState` /
      `saveFilterState` 包裝。`cyclePatientSort(col)` 點擊欄頭循環
      `unsorted → asc → desc → unsorted`；`setPatientFilter(col, val)`
      在每次輸入時持久化＋重繪 tbody，並把 focus 與 caret 位置還原回
      原本正在輸入的 input（避免重繪時 input 失去焦點 / 游標）。
    - **`renderPatientList()` 重構**：原本一個函式同時處理 head + body，
      拆成 `renderPatientHead(cols, sort, filters)`、
      `renderPatientBody(visible, cols, labData, totalCount)` 與
      orchestrator `renderPatientList()`。orchestrator 流程：
      `loadPatients → applyPatientFilters → applyPatientSort →
       renderPatientHead → renderPatientBody`。
    - 新增 CSS：`th.sortable` hover、`.sort-ind`、`tr.filter-row` 樣式，
      與 `.row-actions .btn` 緊湊化（3px 8px / font-size 12px）。
- 原因：
  - `更新資料` 與 `匯出 CSV` 在實際使用流程上是「先重抓清單再匯出」的
    連續動作，放在一起符合視線移動方向；`新增清單` 在輸入新 ID 時才用，
    與右側兩個動作觸發頻率不同。
  - 一次只想更新某一位（例如剛新增、或剛改完那位的 dialysisDays）時，
    跑全清單 batch 太重；列內 `↻` 給的是低成本的單筆重抓。
  - 5–50 筆規模的清單，排序與篩選用 vanilla JS 即可；引入 table library
    對這個 single-file HTML 是過度工程。
  - 把 sort / filter 狀態存進 localStorage 是因為使用者通常會重複開同一
    台機器，每次都重設一次篩選很煩。
- 測試：
  - `new Function(inlineScript)` parse 通過（沒有語法錯誤）。
  - Headless smoke（把 pure helper 抽出來在 Node 跑）：
    1. 排序 — `name` zh-TW asc/desc 正確；`age` numeric asc/desc 正確；
       `dialysisDays` `enumUnsetLast` 兩個方向 `未設定` 都在尾部；
       `shift` asc 顯示 `上午 | 下午 | 夜班 | 未設定`；`_lastUpdate`
       desc 把 `_lastUpdate=0` 排到尾部。
    2. 篩選 — enum `sex=M` 命中 2 筆；enum `dialysisDays=未設定` 命中 1
       筆；text `name=林`、`chartno=105` 各命中 1 筆；text + enum 複合
       `sex=F & shift=未設定` 命中 1 筆；空字串 / `(全部)` 視為無篩選。
  - **尚待 YC 在實機瀏覽器手動驗證：**
    1. 重新整理 → 動作列順序為
       `[新增清單]                 [更新資料] [匯出 CSV]`。
    2. 隨機點任一欄頭 → 出現 `▲`，再點變 `▼`，第三點消失（無排序）。
       同時只能有一欄是 active sort。
    3. 在 `姓名` 篩選輸入框打字 → 列表即時過濾，輸入框 focus 不會掉、
       游標位置正確。`性別` select 切到 `M` → 只剩男性病人。
    4. 重整頁面 → 上次的 sort + filter 狀態還在（檢查
       `localStorage.patients_dialysis_sort` /
       `localStorage.patients_dialysis_filters`）。
    5. 列內 `↻` → 只重抓那筆病人，按鈕變 `⟳` + disable，完成後該列
       `最後更新` 時間更新；其他列不動。失敗時 toast + 按鈕還原。
    6. 列內 `✕` → 仍走原本 confirm modal，確定後該列消失。
    7. 上方 `新增清單` / `更新資料` / `匯出 CSV` 既有流程仍正常。
    8. DevTools console 乾淨（除 hotfix v1 已知的 `[BUN]` 警告）。
- 相依：
  - 不需要 `hospital-lab-patterns` 先發版（patterns block 內容未變）。
  - 不影響 `groups/dialysis.js`（純 UI 層改動）。
  - 不影響 storage shape：`patients_dialysis` / `labs_dialysis` 結構與
    內容不變；新增的兩個 key（`_sort` / `_filters`）為純 UI 偏好。
- 已知/刻意保留：
  - `confirmRemovePatient` 仍走既有的 custom modal（brief 允許 `confirm()`
    或 modal — 既有 modal 已驗證可用，不換）。
  - `setPatientFilter` 不做 debounce — 5–50 筆規模重繪成本可忽略；
    必要時未來再加（debounce 反而會讓打字延遲感變強）。

## 2026-05-05 — Revision 1 hotfix：UI 微調 ＋ BUN(AD) 修復

- 作者：claude（與 YC 共同）
- 範圍：dialysis、shell、ui
- 變更：新增、修改
- 檔案：
  - 修改 `hospital-lab-data.html`（皆在 `__PATTERNS__` / `__GROUPS__`
    標記區塊外）：
    - 病人清單分頁 UI 重排：textarea 下方改為 flex 行 — 左側
      `[新增清單]` `[更新資料]`，右側放大版 `匯出 CSV`（warning 橘、
      `padding:12px 32px; font-size:1.15em; box-shadow`，視覺上明顯為主要
      動作）。原 card-header 右上角的 CSV 按鈕移除。
    - 既有按鈕 id `btnUpdate` → `btnAddToList`，文字 `更新` → `新增清單`。
      `addAndUpdateFromInput()` 完成且全部成功後清空 textarea，狀態列字串
      改為「新增清單中… N/M」「新增完成」。
    - 新增按鈕 `btnRefreshList`（`更新資料`），handler
      `refreshExistingPatients()`：忽略 textarea，逐筆對 `loadPatients()`
      內現有病人重抓 labs + demographics（共用 `fetchAndStore()` pipeline），
      狀態列顯示「更新中... N / M (chartno)」。執行期間兩個按鈕 disable。
    - 修正空清單提示文字（「請按更新」→「請按新增清單」）以及 lab view
      無資料提示（「請點選更新」→「請點選新增清單或更新資料」）。
    - **BUN(AD) 修復** — `extractLabValues()` 結尾新增
      `classifyBUNPrePost()` post-processing pass。原本兩個 BUN regex
      (`BUN_pre` / `BUN_post`) 都比對到同一段 `BUN:\s*(\d+)`，每筆 BUN
      被同時推進兩個 array → `BUN_post[]` 與 `BUN_pre[]` 完全相同，
      `BUN(AD)` 永遠空白。新 pass 步驟：
        1. 合併兩 array → 以 `(value, signOffTime/dateObj/reportDateTime,
           orderName)` 為 key 去重。
        2. 依 `e.date` (YYYY-MM-DD) 分組。
        3. **Method A（預設、跨醫院安全）**：同日 entries 依
           `signOffTime → dateObj → reportDateTime` 升冪排序，
           最早 = pre、最晚 = post。3+ 筆 console.warn 並取頭尾。
        4. **Method B（fallback）**：當 A 模糊（缺 timestamp 或 tie）時，
           依 `orderName` 字串：含 `洗後` → post、含 `洗前` → pre、
           無標記預設 pre。每次 fallback 都 console.warn。
        5. 重建 `results.BUN_pre` / `results.BUN_post`，每日各最多一筆。
       fix 為 idempotent：使用者下次按「更新資料」即會被清乾淨，無須清
       localStorage。
  - 修改 `groups/dialysis.js`（隨後 `node sync-patterns.js` 重新內嵌）：
    - 新增 `_indexBunByDate(labDataForPatient)` helper：把已清理過的
      `BUN_pre[]` / `BUN_post[]` 轉成 `{date → entry}` 的兩張查表。
    - **重寫 `detectMonthlyDrawsFromStored()`** 的 BUN 配對：原來只在
      effectiveTime cluster 內 `resolveBUN(bunEntries)` 來決定 pre/post，
      但實際資料中 `BUN洗前(YL),...` 與 `BUN洗後分開印(YL)` 是兩張不同的
      醫囑 → 不同的 `生效時間` → 落在不同 cluster，cluster-內配對永遠拿
      不到 post。新邏輯：找到月檢 cluster 後，post 改用
      `bunIdx.post[drawDateIso]` 跨 cluster 以 date 查表。pre 仍偏好
      cluster 內的 `BUN_pre[0]`（fallback 用查表）。
    - **重寫 `resolveBunClustersFromStored()`** 為 date-based：直接從
      `_indexBunByDate()` 結果產出 `{date → {pre, post, urr,
      preDate, postDate, effectiveTime}}`，與 lab-table override map 形狀
      相容。
    - `resolveBUN()` / `resolveBUNByLegacyOrderName()` 保留但已成 dead
      code（沒有 caller），用作將來備援。
- 原因：
  - 使用者測試 patient `[病歷號-N]` 後發現 `BUN(AD)` 仍空白；DevTools
    探查顯示 `localStorage.labs_dialysis['[病歷號-N]'].BUN_pre` 與
    `.BUN_post` 內容**完全相同**（每筆 BUN 同時出現在兩個 bucket）。
  - 根因：revision 1 把 catalog 層的 `composite` / `standalone_bun`
    filter 移除了（兩個 testId 共用同一個 regex），但**沒有補上後製
    分流邏輯**。同時，`BUN洗前` 與 `BUN洗後` 是兩張不同醫囑，`生效時間`
    不同，所以原本依 cluster 內 `resolveBUN()` 配對的策略也失效。
  - UI 上「新增清單」與「更新資料」拆成兩顆按鈕，是為了避免每次 batch
    update 都得手動清空 textarea；同時讓「重抓既有清單」這個高頻動作
    一鍵可達。CSV 按鈕放大置右是因為它是流程最後輸出（貼清單 → 更新
    → 匯 CSV → 上傳「下一個系統」），需要視覺上明確的主要動作。
- 測試：
  - `node sync-patterns.js` 乾淨（patterns + groups blocks 皆更新）。
  - `new Function(inlineScript)` parse 通過。
  - Headless smoke：以模擬資料（同日 BUN_pre cluster effA 03:30 +
    BUN_post cluster effB 08:00 + 完整月檢面板）跑
    `DIALYSIS_GROUP.detectMonthlyDrawsFromStored(labData)` →
    `draws=1, BUN_pre=62, BUN_post=19, URR=69.4`。
    `resolveBunClustersFromStored(labData)` → `2026-04-08: pre=62
    post=19 urr=69.4`。確認跨 cluster 配對成立。
  - Headless smoke (`classifyBUNPrePost`)：
    1. 兩 array 完全重複（stale state） → 1 pre + 1 post，值正確。
    2. 缺 signOffTime + orderName 含 `洗前/洗後` → Method B 正確分流。
    3. 單筆 entry → 預設 pre，post=null。
    4. 三個月份各一對 → 三 pre + 三 post，date 排序正確。
  - **尚待 YC 在實機瀏覽器手動驗證：**
    1. 重新整理 `hospital-lab-data.html` → 病人清單頁應看到三個按鈕
       （`新增清單` 綠、`更新資料` 藍、`匯出 CSV` 大顆橘）。
    2. 點 `更新資料` 一次（清單已有 `[病歷號-N]`）→ 狀態列顯示
       「更新中... N / M」、按鈕 disable。
    3. 完成後點 `[病歷號-N]` 進入 lab view → `BUN (BD)` 與 `BUN (AD)`
       兩列在 2026-04-08 應分別顯示 62 / 19，URR 應 ≈ 69.4。
    4. DevTools console：
       `JSON.parse(localStorage.labs_dialysis)['[病歷號-N]'].BUN_pre.length`
       應與 `BUN_post.length` 接近（≈18-20），且
       `pre.filter(r=>r.date==='2026-04-08')[0].value === 62`，
       `post.filter(r=>r.date==='2026-04-08')[0].value === 19`。
    5. 按 `匯出 CSV` → 開檔確認 `[病歷號-N], 202604` 那 row 的
       `BUN (BD) value=62`、`BUN (AD) value=19`、`URR value≈69.4`。
- 相依：
  - 不需要 `hospital-lab-patterns` 先發版（patterns block 內容未變）。
  - 不影響其他 disease group（目前只有 dialysis）。
  - **idempotent 升級**：舊 stored data 仍是「兩 array 重複」狀態，
    使用者按一次 `更新資料` 就會被新 `classifyBUNPrePost()` 清乾淨；
    無須清 localStorage。
- 已知/刻意保留：
  - `resolveBUN()` / `resolveBUNByLegacyOrderName()` 變成 dead code，
    暫不刪以保留未來「cluster 內配對」備援可能性。
  - `computeDerivedValues()` 中的 URR 計算仍存在（lab table 與 CSV 都
    走 dialysis group resolver），維持 dead-code 狀態。

## 2026-05-05 — Revision 1：UI 簡化 + 長格式合併 CSV 匯出

- 作者：claude（與 YC 共同）
- 範圍：dialysis、shell、ui、sync-script
- 變更：新增、修改、移除
- 檔案：
  - 修改 `hospital-lab-data.html`（皆在 `__PATTERNS__` / `__GROUPS__`
    標記區塊外）：
    - `parseOrdersPage()`：每筆 order 新增 `effectiveTime`（cells[4] 生效時間
      ISO 字串）與 `signOffTime`（cells[5] 簽收時間 ISO 字串）兩個具名欄位。
      `orderDate` / `receiveDate` 原始字串保留作 back-compat。
    - `extractLabValues()`：每筆 entry 額外保存 `effectiveTime` 與
      `signOffTime`。去重 key 改為優先用 `signOffTime`，退回
      `reportDateTime`，最終退回 `date+value`。`reportDateTime` 暫時保留作
      過渡期。
    - 病人清單分頁：移除「+ 新增病患」、「更新全部資料」、「匯出 JSON」、
      「匯入 JSON」、「匯出檢驗資料」5 個按鈕；改為「病歷號清單」textarea
      ＋「更新」按鈕（批次抓取）＋「匯出 CSV」按鈕（合併長格式）。
    - 病人列表欄位由 `洗腎頻率/時段` 改為 `洗腎日期/班別`，兩者均為
      inline `<select>`，`onchange` 直接持久化。預設 `未設定`。
    - 病人列「操作」由「更新／編輯／刪除」三按鈕改為單一 ✕（移除追蹤＋
      刪除檢驗資料）。
    - 移除整個 `#patientModal`（新增/編輯病患的 modal）與隱藏的
      `<input type="file" id="importFile">`。
    - 檢驗資料分頁：移除右上角「匯出 CSV」按鈕（改由病人清單頁的單一
      合併匯出取代）。`viewPatientLab()` header 改顯示
      `性別 ｜ 年齡歲 ｜ 洗腎日期 ｜ 班別`。
    - 移除函式：`showAddPatient`、`showEditPatient`、`closeModal`、
      `savePatient`、`_editIndex`、`confirmDeletePatient`、
      `updatePatient`（單筆）、`updateAllPatients`、`exportPatients`、
      `importPatients`、`exportAllLabData`、`exportPatientLabCSV`、
      `CURRENT_LAB_CHARTNO`。
    - 新增函式：`escAttr`（select option 值跳脫）、`updatePatientField`
      （inline select 持久化）、`confirmRemovePatient`、`parseChartNoList`
      （split + formatChartNo + dedupe）、`fetchAndStore`、
      `addAndUpdateFromInput`（更新按鈕主邏輯：parse → 加入新追蹤 →
      逐筆 fetch → demographics 自動填入）、`exportCombinedCSV`。
    - Demographics 自動填入策略：每次 fetch 都覆寫 `name` / `sex` / `age`
      （`sex` 取代舊的 `gender` / `genderCode`，存單一字母 M / F）；
      不再可由 UI 手動編輯。舊 `genderCode` 仍會被讀取作 fallback。
  - 重寫 `groups/dialysis.js`：
    - `patientFields` 縮為 `dialysisDays` + `shift` 兩項；丟棄
      `startDate / frequency / access / primaryDx / note`（舊資料留在
      localStorage 但 UI 忽略）。
    - `monthlyDetection` 改為 `{ minMonthlyOverlapRatio: 0.5,
      requireBUN: true }`。原 `clusterDayWindow` / `minTestsForMonthly`
      移除 — 月檢的 cluster key 直接是 exact `effectiveTime`。
    - `resolveBUN()` 改為依 `signOffTime` 排序（早 = 前、晚 = 後）；
      tie-break 規則保留（值較大 = pre）；3+ 筆 / 缺 signOffTime 仍
      console.warn；全部缺 signOffTime 才退回 legacy orderName 規則。
    - 新增 `_flattenEntriesByCluster()`：把 stored 結構 bucket 為
      `{effectiveTime → {byTestId → entries}}`，後續所有 cluster 邏輯共用。
    - 新增 `detectMonthlyDrawsFromStored(labDataForPatient)`：依
      effectiveTime cluster → 過 overlap 與 requireBUN 門檻 → resolveBUN →
      計算 URR。回傳 `[{ effectiveTime, drawDate, yyyymm, labs, computed }]`。
    - 新增 `pickEarliestPerMonth(monthlyDraws)`：每個 YYYYMM 取
      effectiveTime 最早者（per user 2026-05-04）。
    - 重寫 `resolveBunClustersFromStored()`：cluster key 改用
      effectiveTime，shape 與 lab table 既有 override map 相容
      （`{drawDate → {pre, post, urr, preDate, postDate, effectiveTime}}`）。
    - 重寫 `exporter`：移除 `buildDraws` / `format`（per-patient wide），
      改為單一 `formatAll(patients, allLabData, opts)`。輸出長格式：
      `id, YYYYMM, <test>.value, <test>.unit, <test>.lower, <test>.higher,
       ..., URR value, URR unit, URR lower, URR higher`。每測試 4-tuple
      順序為 value / unit / lower / higher（lower 在 higher 之前，符合
      brief）。`filename()` 預設 `dialysis_export_YYYYMMDD.csv`。
    - 移除 `DIALYSIS_FLAGS`（revision 1 一律走 signOffTime；不需 flag）。
  - 修改 `.gitignore`：新增 `TASK_revision*_BRIEF.md` 規則
    （原 `TASK_BRIEF*.md` 不會 match `TASK_revision1_BRIEF.md`）。
- 原因：
  - 透析室實際工作流程是「護理師每月拿到一份病歷號清單去追資料」，
    與舊 UI 的「逐筆 CRUD + JSON 互傳」差距很大。Revision 1 把 UI 對
    齊使用情境：貼清單 → 更新 → 匯 CSV → 上傳「下一個系統」。
  - ±2 天 cluster window 太鬆 — 同一張醫囑的 labs 共享 exactly equal
    生效時間，這比日期視窗更精確。
  - BUN 前/後依「簽收時間」最可靠：洗腎前的 BUN 上午簽收，洗腎後的
    BUN 下午/傍晚簽收。先前 Step 2 用的是 `reportDateTime`（從 RESDTTM
    解析），但臨床語意上 `簽收時間 (cells[5] receiveDate)` 才是正確欄位。
  - 同月多筆月檢取「最早」：月初的抽血更接近常規月檢時間點。
- 測試：
  - `node sync-patterns.js` 乾淨（patterns + groups blocks 皆更新）。
  - `new Function(inlineScript)` parse 通過。
  - 內嵌 smoke test 10 / 10 全綠：
    1. patientFields 縮為 2 項
    2. monthlyDetection 新形狀，clusterDayWindow 已移除
    3. resolveBUN 依 signOffTime 排序（亂序輸入仍正確判 pre/post）
    4. 同筆 BUN 在 BUN_pre + BUN_post 兩 testId 重複時 dedupe 為單筆
    5. detectMonthlyDrawsFromStored 對完整月檢 draw 偵測成功，URR 計算
       正確（pre=78, post=18 → URR ≈ 76.9）
    6. pickEarliestPerMonth 在同月兩 draw 中取較早 effectiveTime
    7. 只抽 2 項（Na, K, BUN）的 sparse cluster 因 overlap < 50% 被拒
    8. 完整月檢但缺 BUN 因 requireBUN 被拒
    9. CSV header 為 `id,YYYYMM,...,WBC value,WBC unit,WBC lower,WBC higher,
       ...,URR value,URR unit,URR lower,URR higher`，4-tuple 順序正確
    10. filename 符合 `dialysis_export_YYYYMMDD.csv` pattern
  - **尚待 YC 在實機瀏覽器手動驗證：**
    1. 開啟 `hospital-lab-data.html` → 病人清單分頁 UI 已是新樣貌
       （textarea + 更新 + 匯出 CSV，列表含 dialysisDays / shift selects
       與 ✕）；舊 JSON 按鈕全部消失。
    2. 貼一個已知 chartNo（如 `[病歷號-O]`）→ 按「更新」→ 出現該病患
       row，name / sex / age 自動填入；dialysisDays / shift = 未設定。
    3. 貼三筆 newline-separated chartNos → 更新 → 三筆 row，皆自動填入。
    4. 點選 chartNo → 檢驗資料表渲染，BUN(BD) / BUN(AD) / URR 顯示正確。
    5. 按「匯出 CSV」→ 開檔確認：`id,YYYYMM,...` 表頭、4 cols/test、
       一 row per (chartNo×YYYYMM)、空 cell 留白、同月多月檢取較早一筆。
    6. ✕ 移除 → 確認 modal 出現 → 確定 → 該 row 與 lab data 一併消失。
    7. DevTools console 除可預期的 `[dialysis.resolveBUN]` 警告（3+ 筆
       或缺 signOffTime 的叢集）外應乾淨。
- 相依：
  - 不需要 `hospital-lab-patterns` 先發版（patterns block 內容未變）。
  - 不影響其他 disease group（目前只有 dialysis）。
  - localStorage migration 路徑（`hd_*` → `patients_dialysis` /
    `labs_dialysis`）保留。舊 `gender` / `genderCode` 仍會被讀作 fallback；
    重抓一次後即進入 `sex` 路徑。
  - 舊 stored entries 沒有 `effectiveTime` / `signOffTime`，會 fallback
    到 date-bucket（一次 console.warn）+ legacy BUN 規則。重抓一次後即
    進入 revision 1 路徑。
- 已知/刻意保留：
  - `computeDerivedValues()` 的 URR 計算仍存在（lab table 與 CSV 都已
    改走 dialysis group resolver），目前是 dead code，未來步驟再清。
  - `parsePatientInfo()` 仍輸出 `gender`（中文「男/女」）+ `genderCode`
    （M/F），新程式只取 `genderCode → sex`。這個轉換在 fetchAndStore
    內處理。

## 2026-05-04 — BUN 前/後判定切換為報告時間制（Step 2，驗證待補）

- 作者：claude（與 YC 共同）
- 範圍：dialysis、shell
- 變更：修改
- 檔案：
  - 修改 `hospital-lab-data.html`（`__PATTERNS__` 標記區塊外）：
    - `parseDateResdttm()` / `parseDateTaiwan()` 改為保留 HH:MM(:SS)。
      原本只取年月日 → 同日抽血的前 / 後 BUN 永遠 reportDateTime 相同，
      新規則會退化為 tie-break。修完之後同日 BUN 可比較時間先後。
    - `extractLabValues()`：移除 BUN-specific filter（`composite` /
      `standalone_bun` 字串路徑），因為（a）catalog 已改用
      `orderNameFilter` 正則，那條路徑早就失效，（b）Step 2 的策略是
      在 parser 層不做 pre/post 分類，留給 dialysis group 依
      reportDateTime 重新判定。
    - `extractLabValues()`：每筆 entry 額外保存 `reportDateTime`
      （ISO 字串）與 `orderName`，供 resolveBUN 使用。
    - `extractLabValues()`：去重 key 改為 `(reportDateTime + value)`，
      讓同日不同時間的兩筆 BUN 都保留。
    - `viewPatientLab()` 新增 BUN_pre / BUN_post / URR 三列的 cell
      override：呼叫 `GROUP.resolveBunClustersFromStored(labData)`，
      把每個叢集的 pre / post / URR 結果分配到對應日期欄。所有 BUN
      叢集起始日 / pre 日 / post 日都加入欄位集合，避免純 BUN 抽血日
      被漏掉。`hasAny()` 也納入 override map 判斷。
  - 修改 `groups/dialysis.js`：
    - 新增 `DIALYSIS_FLAGS = { useReportTimeBUN: true }` 旗標（code-only，
      留作緊急回滾用）。亦掛在 `DIALYSIS_GROUP.flags` 上。
    - `resolveBUN()` 由 TODO 狀態改為實作完整版：
      - 先以 `(reportDateTime + value)` 去重
      - 0 / 1 筆按舊規則處理
      - 2+ 筆依 reportDateTime 排序：早 = pre、晚 = post
      - 同 reportDateTime 但值不同 → 較大者 = pre、較小者 = post
        （post 通常 6–25 mg/dL，遠低於 pre 60–90）
      - 3+ 筆 → console.warn，仍取 min/max
      - 部分缺 reportDateTime → console.warn，缺 time 的視為 0 排到最前
      - 全部缺 reportDateTime 或 flag=false → fallback 到 legacy
        `resolveBUNByLegacyOrderName()`：orderName 含逗號 = pre、
        orderName == "BUN" = post
    - 新增 `resolveBunClustersFromStored(labDataForPatient)`：給 shell
      呼叫的高階介面。把 `BUN_pre` + `BUN_post` + `BUN` 三個 testId 的
      stored entries 合併、依 `clusterDayWindow` 叢集，每叢套用
      `resolveBUN()`，回傳 `{ startDate: { pre, post, urr, preDate,
      postDate } }`。lab table 與 CSV exporter 共用同一個來源，避免雙
      頭真相。
    - `exporter.buildDraws()` 改為呼叫 `resolveBunClustersFromStored`
      取代原本 inline 的 URR 計算。同時略過 `BUN_pre` / `BUN_post` /
      `BUN` 三個 testId 的 dateToLabs 收集（避免 stored 重複條目誤
      變成 cell value）；改由 resolver 結果回填 `c.labs.BUN_pre` /
      `c.labs.BUN_post`。BUN cluster 起始日不在其他測試日期集合中時
      也會補上一筆 draw。
- 原因：
  - 原 filter-based 方案（orderName 含逗號 = pre、orderName="BUN" = post）
    依賴特定醫囑命名習慣。跨醫師、跨醫院、或同一病人有非月檢 composite
    醫囑時都會出錯。
  - 改為依報告時間判定 — 早抽 = 洗腎前、晚抽 = 洗腎後 — 直接對應臨床
    現實，與醫囑命名脫鉤。
  - Step 1 v3 baseline 的數據顯示 filter 路徑事實上失效（每筆 BUN(BD) =
    BUN(AD)、URR = 0），所以這個切換同時也是 bug 修復。
- 測試：
  - `node sync-patterns.js` 乾淨。
  - `node tmp/smoke-step2.js` 25/25 全綠（含去重、tie-break、3+ 筆、
    缺時間、flag=false、`resolveBunClustersFromStored` 端到端、
    `exporter.buildDraws()` 端到端）。
  - `new Function(inlineScript)` 解析通過。
  - **Side-by-side 驗證 (TASK_BRIEF 接收條件 #3) 尚未完成。** YC 已
    同意先 commit 實作版本作 checkpoint，待後續再做 baseline / after
    diff。預期：對於 Step 1 v3 baseline 中所有 BD = AD 的 row，新版會
    產生不同的 BD / AD 與真正的 URR%；其他非 BUN 欄位應與 baseline
    完全相同。
  - **尚待 YC 在實機瀏覽器手動驗證：**
    1. 重新整理 → 更新全部資料（讓新的 reportDateTime 寫進 storage）
    2. 開 [病歷號-N] 檢驗資料表 → BUN(BD) 與 BUN(AD) 應為不同數字、
       URR 不再永遠 0
    3. DevTools console 除了預期的 `[dialysis.resolveBUN]` warning
       （3+ 筆或缺 reportDateTime 的叢集）外應乾淨
    4. 匯出 CSV → 比對 baseline，BUN / URR 欄與其他欄變化是否合理
- 相依：
  - 無 patterns repo 變更。
  - 無資料遷移需求 — 舊 storage（無 reportDateTime）會走 legacy
    fallback；重抓一次後即進入新路徑。
  - `extractLabValues()` 的 `computeDerivedValues()` URR 計算保留為
    無效的 dead code（lab table 與 CSV 都改走 resolver），日後 Step 3
    再清。

## 2026-05-04 — 修復 normalizer 字串名稱解析（WBC / Platelet TypeError）

- 作者：claude（與 YC 共同）
- 範圍：sync-script、shell
- 變更：修改
- 檔案：
  - 修改 `sync-patterns.js`：把 `patterns/normalizers.js` 一併打包進
    `__HOSPITAL_LAB_PATTERNS__` 區塊（接在 catalog.js 之後、reporter.js
    之前）。原本未打包，所以 HTML 內沒有 `NORMALIZERS` 表。
  - 修改 `hospital-lab-data.html`（位於 `__PATTERNS__` 標記區塊外）：
    `extractLabValues()` 對 `test.normalize` 改為「先看是否為函式 → 否則
    當字串名稱在 `NORMALIZERS` 表查詢」。函式型寫法仍接受，向後相容。
- 原因：
  - patterns repo 將 normalize 從 inline 函式改成具名查表（`normalize:
    'wbcCount'` / `'plateletCount'`），讓 catalog 可被 JSON 序列化。
  - 但 sync-patterns.js 沒同步打包 normalizers.js，且 extractLabValues
    仍然把 test.normalize 當函式直接呼叫，導致任何 reportText 含 WBC 或
    Platelet 的醫囑，更新時都會丟出
    `TypeError: test.normalize is not a function`，整個病患更新失敗。
  - 此 bug 在今天 Step 1 v3 sync 時被觸發（先前的 sync 結果還是函式型
    catalog；今天重新 sync 後變成字串型）。
- 測試：
  - `node sync-patterns.js` 乾淨；NORMALIZERS / wbcCount / plateletCount
    都出現在 HTML 內。
  - `new Function(inlineScript)` 解析通過。
  - Node 直接呼叫 `wbcCount(6700)=6.7`、`wbcCount(6.7)=6.7`、
    `plateletCount(250000)=250`、`plateletCount(250)=250` 行為正確。
  - **尚待 YC 在實機瀏覽器手動驗證：** 重新整理 → 更新全部資料 → 確認
    DevTools console 不再出現 `test.normalize is not a function`。
- 相依：
  - 無資料遷移；不影響其他 disease group。
  - 阻擋 Step 2 baseline 匯出 — 修完才能開始 Step 2 驗證流程。

## 2026-05-04 — 透析 group 模組與紙本對齊；新增 form-aware CSV 匯出（Step 1 v3）

- 作者：claude（與 YC 共同）
- 範圍：dialysis、shell
- 變更：修改、新增
- 檔案：
  - 修改 `groups/dialysis.js`：
    - `labManifest` 重排為紙本（vhtt 病人定期檢查記錄，2019.11.07）順序，
      改為混用字串與物件兩種型式。物件可帶 `displayLabel`（讓表頭與 CSV
      使用紙本字樣）與 `periodicity`（`monthly | annual | on-admission`）。
    - 對應紙本字樣但 catalog id 不同者，採 catalog 標準 id + displayLabel
      覆寫：AST→`GOT`、ALT→`GPT`、TBili→`TBIL`、TCho→`CHOL`、
      Anti-HCV→`AntiHCV`；BUN_pre / BUN_post 顯示為 `BUN (BD)` / `BUN (AD)`；
      AntiHBs→`Anti-HBS`、AFP→`α-FP`、RPR→`VDRL/RPR`。
    - HBsAg / AntiHBs / AntiHCV / AFP 標記為 `annual`；HIV / RPR 標記為
      `on-admission`；其餘預設 `monthly`。
    - `computed` 由 `['URR','CaxP']` 縮為 `['URR']`。CaxP 在本步移出
      （TASK_BRIEF v3 的 CSV 規格不含 CaxP）。
    - 新增 `resolveManifestEntry()` helper：把字串 / 物件項目正規化為物件，
      預設 `periodicity:'monthly'`。
    - `exporter` 改寫為 form-aware wide format：
      - 新增 `exporter.buildDraws(labDataForPatient)`：把 localStorage
        `{testId: [{date, value}, ...]}` 結構依 `clusterDayWindow` 叢集，
        每叢一個 draw；同叢若有 BUN_pre + BUN_post 即計算 URR。
      - `exporter.format()` 輸出：`chartNo,name,drawDate`，接著 manifest
        每項 4 欄（`<label> value/unit/hi/lo`，label 採 displayLabel
        覆寫；若無則退回 catalog `shortLabel`），最後附 URR 4 欄。
        ref 範圍由 catalog 提供；該 draw 未抽到的項目 cell 留空（呼應紙本
        斜線，不向前帶值）。CSV cell 含逗號 / 引號 / 換行時加雙引號跳脫。
    - Kt/V 與 Aluminum 依使用者 2026-05-04 決定本步刻意延後，未列入
      manifest，CSV 也不會出現對應欄位。Mg / HDLC 因紙本未列亦不列入。
    - module CommonJS export 改為具名匯出 `{ DIALYSIS_GROUP,
      resolveManifestEntry }` 以利 headless 測試。
  - 修改 `hospital-lab-data.html`（皆在 `__GROUPS__` / `__PATTERNS__`
    標記區塊外）：
    - 檢驗資料分頁標題列新增「匯出 CSV」按鈕（未選病患時 disabled）。
    - `viewPatientLab(chartno)` 把目前病患 chartno 暫存於
      `CURRENT_LAB_CHARTNO`，啟用 CSV 按鈕。表格渲染由「全部 LAB_TESTS」
      改為「`GROUP.labManifest` 過濾後的子集」，並用 `resolveManifestEntry()`
      取出 `displayLabel` 覆寫項目名稱。category 分組維持不變（避免大幅
      UI 變動），空 category 自動跳過。
    - 新增 `exportPatientLabCSV(chartno)`：呼叫
      `GROUP.exporter.buildDraws()` + `GROUP.exporter.format()`，下載 UTF-8
      含 BOM 的 CSV（讓 Excel 正確顯示中文表頭）。檔名來自
      `GROUP.exporter.filename(patient)`，預設 `dialysis_<chartno>.csv`。
- 原因：
  - 與紙本對齊：紙本表格決定哪些檢驗每月做、哪些一年做、哪些只在入院做；
    CSV 必須能直接套進透析室既有工作流程，所以採紙本的順序與字樣，並
    保留紙本的「未抽就留白」斜線語意。
  - Kt/V 與 Aluminum 的延後是為了等 ground truth 資料：vhyl 的 [病歷號-N]
    探查顯示 0 筆 Aluminum 紀錄，先不收。若日後在 patterns repo 把它們加回
    reporter manifest，再重啟並把對應紙本欄位接回即可（重啟條件記錄在
    patterns repo 的 `TASK_BRIEF.md`）。
- 測試：
  - `node sync-patterns.js` 乾淨：`✓ Updated patterns block` +
    `✓ Updated groups block (1 file)`。
  - `node tmp/smoke-step1-v3.js` 38 個 assertion 全綠（含 manifest
    periodicity / displayLabel 對應、buildDraws 叢集行為、URR 計算、
    format 表頭欄位數 = 3 + manifest×4 + URR×4 = 155、Kt/V 與 Aluminum
    確認不在 header 等）。
  - `new Function(inlineScript)` 解析內嵌 JS 通過。
  - **尚待 YC 在實機瀏覽器手動驗證：**
    1. 開啟 `hospital-lab-data.html`，舊有病患清單仍顯示
    2. 點選 chartNo `[病歷號-O]` → 檢驗資料表渲染（採 manifest 過濾，
       BUN(BD)/BUN(AD) 等紙本字樣出現）
    3. 點「匯出 CSV」→ 開啟 .csv，確認：
       - 表頭採紙本字樣（`BUN (BD)`、`Anti-HBS`、`α-FP`、`VDRL/RPR` 等）
       - 每項 4 欄（value / unit / hi / lo）
       - 該月未抽的項目 value 為空
       - URR 在最末 4 欄
       - 沒有 Kt/V、Aluminum 欄
    4. DevTools console 無錯誤、無警告
- 相依：
  - 不需要 `hospital-lab-patterns` 先發版。
  - 不影響其他 disease group（目前只有 dialysis）。
  - `sync-patterns.js` 沒改（既有路徑已能 bundle `groups/*.js`）。
- 已知/刻意保留問題（不在本步處理）：
  - 月檢叢集偵測仍只用 `orderDate`（exporter.buildDraws 從現有 stored
    格式重建）；Step 2 的 reportDateTime BUN 前 / 後切換仍未啟動，
    `resolveBUN()` 維持休眠。
  - 月檢「至少 N 項才算月檢」門檻（`minTestsForMonthly: 8`）目前由
    `detectMonthlyDraws()` 使用，但 `exporter.buildDraws()` 為了不誤刪
    部分抽血未過門檻的 draw（例如只有電解質、單做 BUN 等），目前每個
    叢集都產出 row。如需後續用 minTestsForMonthly 過濾，等 Step 2/3
    決定。
  - 操作性病人欄位（體重、血流量、透析時間、A-K、EPO）仍未在 modal
    渲染；`patientFields` 仍只在 dialysis.js 中宣告，UI 改造留給後續步驟。

## 2026-05-04 — 透析模組從 single-file HTML 抽出為 groups/dialysis.js（Step 1）

- 作者：claude（與 YC 共同）
- 範圍：dialysis、shell、sync-script
- 變更：新增、修改
- 檔案：
  - 新增 `groups/dialysis.js`：DIALYSIS_GROUP 物件，含 id/label、storageKey、
    patientFields、labManifest、computed、monthlyDetection、resolveBUN（休眠）、
    detectMonthlyDraws（休眠）、CSV exporter、helpers。透過
    `window.GROUPS = window.GROUPS || {}; window.GROUPS.dialysis = ...`
    暴露為 registry 模式（為 Step 4–6 加入 CKD / DM / COPD 預留）。
  - 修改 `hospital-lab-data.html`：
    - 在 `__HOSPITAL_LAB_PATTERNS_END__` 後加入新標記對
      `__HOSPITAL_LAB_GROUPS_BEGIN__ / __HOSPITAL_LAB_GROUPS_END__`，由 sync 填入。
    - `STORAGE_KEYS.patients` / `.labData` 改為從 `window.GROUPS.dialysis.storageKey`
      取得（patients_dialysis / labs_dialysis）；settings 仍為 shell-global
      (`hd_settings`)。
    - 新增 `migrateLegacyStorage()` IIFE：若新 key 為空但 `hd_patients` /
      `hd_labData` 存在則複製過去；舊 key 保留作為一個版本的 fallback。
    - `ACTIVE_GROUP_ID = 'dialysis'` 硬編碼，等 Step 3 加上分頁 UI 後再切換。
  - 修改 `sync-patterns.js`：除原本的 patterns block sync 外，新增掃描
    `groups/*.js`（alpha-sorted）並寫入 GROUPS 標記之間的流程，包含 banner +
    每檔分隔線。
- 原因：
  - `hospital-lab-reporter` 將從「僅支援透析」擴展為多疾病 group 框架
    （dialysis / CKD / DM / COPD）。Step 1 是純 refactor，把所有透析專屬邏輯
    抽進獨立模組，不改變使用者可見行為。抽出後的模組將成為 CKD / DM / COPD
    模組的範本。
  - 採 registry (`window.GROUPS.dialysis`) 而非單一全域 (`window.GROUP_DIALYSIS`)
    是 YC 確認的選擇 — 為 Step 3 多 group 並存做準備。
- 測試：
  - `node sync-patterns.js` 乾淨執行：`✓ Updated patterns block` +
    `✓ Updated groups block (1 file)`。
  - 解析 inline JS（用 `new Function`）通過。
  - Headless smoke test（mock window/localStorage）驗證：
    - `window.GROUPS.dialysis` 註冊成功，id / storageKey 正確
    - 預先放入 `hd_patients` / `hd_labData` 後，`patients_dialysis` /
      `labs_dialysis` 被自動複製
    - 舊 key 保留為 fallback
    - 病人陣列內容（chartno=[病歷號-O]）byte-identical
  - **尚待 YC 在實機瀏覽器手動驗證：**
    1. 開啟 `hospital-lab-data.html`，舊有病患清單仍存在
    2. 點選一筆病患 → 檢驗資料表渲染外觀與 refactor 前一致
    3. 「匯出 JSON」內容與 refactor 前一致（檢驗 patients + labData）
    4. DevTools console 無錯誤、無警告
- 相依：
  - 不需要 `hospital-lab-patterns` 先發版（patterns block 內容未變）。
  - 不影響其他 disease group（目前只有 dialysis）。
- 已知/刻意保留問題（不在本步處理）：
  - `hospital-lab-data.html` 的 `extractLabValues()` 仍走
    `test.filter === 'composite'` / `'standalone_bun'` 字串路徑；但同步進來的
    REPORTER_MANIFEST 對 BUN_pre / BUN_post 設的是 `orderNameFilter` 正則，
    不是 `filter` 字串。此分支已實質失效（BUN_pre 與 BUN_post 都收到所有 BUN）。
    Step 1 維持 byte-identical 行為，不修；`groups/dialysis.js` 的
    `resolveBUN()`（reportDateTime-based）已寫好但休眠，Step 2 會切換並驗證。
  - `labManifest` 中 TASK_BRIEF 原列的 `Mg` / `HDL` 不在現行 reporter
    manifest，已暫時略；`ALT` / `TBili` / `TCho` / `HDL` 已對齊 catalog 標準
    id（`GPT` / `TBIL` / `CHOL` / `HDLC`）。要把 `Mg` / `HDLC` 加回 manifest
    需先在 `hospital-lab-patterns/patterns/reporter.js` 收錄。
  - `patientFields`（startDate / frequency / access / primaryDx / note）已定義
    但 modal UI 仍硬編碼 chartno / name / schedule / shift。Step 2+ 會把
    modal 改成從 patientFields 渲染。
  - CSV exporter 已寫好但無 UI 按鈕接上；`exportAllLabData()` 仍輸出 JSON。
