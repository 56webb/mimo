# mimo 蜜月旅行網站（repo：56webb/mimo）：給 Google Antigravity（AGY）的交接檔

> 產生日期：2026-12-09（台北時間）　產生者：L（程式開發）　分支：`handoff/to-agy`
> 本檔所有「現況」都來自 repo 本身（git／gh）或標明的來源；沒驗證的地方都有寫「未驗證」。
> 本檔不含任何密碼、token、金鑰、驗證碼或個人資料。

## 通用鐵則（全部專案都適用）

- **上線中的網站一律開分支＋PR**。不合併、不部署、不動 `main`、不改寫 git 歷史（不 force push、不 rebase 已推送的 commit）。
- **正式部署、花錢（網域、付費方案）、刪資料或刪 repo、申請帳號、把 repo 改成公開**：都要 RY 本人明確同意，沒同意就停下來問。
- **不把密碼、token、API key、驗證碼、cookie、session、個人資料（電話、住址、Email、證件）放進任何檔案或 commit**。環境變數只寫名稱。
- **所有數字和事實都要有來源**；查不到就寫「查不到」，不要猜。
- 全部用**繁體中文（台灣用語）**回覆；先講結論，再用白話解釋。
- RY 是新手，平常自己在 Cursor 寫程式。你的角色是**帶路**：說明每一步做什麼、為什麼，給可以直接貼進 Cursor 的指令，並幫忙檢查程式碼。RY 明確交代時才直接動手，做完要在 README 寫清楚步驟，方便他學。
- 打包範本資料庫是私人的，**不可以放進任何公開 repo**。

## 1. 現況與已完成項目（附證據）

**先講結論：這是 2026 年法國蜜月旅行的靜態網站（含「台南打包大王」打包頁），已上線在 GitHub Pages。有一個安全修正 PR #1 開著、還沒合併。repo 是公開的，而且裡面有個人行程與合約類資料，這是最大的風險。**

| 項目 | 內容 | 證據 |
|---|---|---|
| 正式網址 | `https://56webb.github.io/mimo/`（GitHub Pages，`main` 有新 commit 就自動部署） | `gh api repos/56webb/mimo/pages`、`.github/workflows/deploy.yml` |
| Repo 可見度 | **公開** | `gh repo list` |
| 最後 commit（main） | `76bc2e4`（2026-09-14）「UI優化：密碼備忘改為備註…」，共 127 個 commit | `git log` |
| 安全修正 PR | **#1 OPEN**（2026-10-17 建立）`fix/security-cleanup`，tip `404d30d`；改 7 個檔案、+123／−4160 行 | `gh pr view 1` |
| 測試 | repo 沒有測試檔。PR #1 內文有 390×844 無頭瀏覽器修改前後對照表（已擋掉 Firebase 連線），**本次沒重跑** | PR 內文 |

**PR #1 做了什麼（PR 內文）**：移除行李箱密碼與現金金額（改成「自行記在手機」）、修 XSS（包包圖示與名稱不再放進 `onclick`、讀回資料先驗證）、拿掉可改 Firebase 網址的功能（改成固定）、重複的 `台南打包大王.html` 改成轉址頁。刻意沒動：婚紗合約檔內的尾款金額（交給 RY 決定）。

**本次掃描新發現（沒有寫進 PR #1，需要 RY 知道）**
- `main` 的 `台南打包大王.html` 內有寫死的 Firebase 網頁設定（含一組 `apiKey` 字串）。Firebase 網頁金鑰本來就會出現在前端，不等於祕密，**真正的保護是 Firebase 安全規則與網域限制**，這兩項我們看不到，**未驗證**。
- `WORKFLOW_SOP.md` 含有本機雲端硬碟路徑與個人帳號資訊；repo 內還有婚紗合約、飯店、行程等個人內容。即使 PR #1 合併，這些內容**仍在 git 歷史裡**。要不要改私有、要不要清歷史，是 RY 的決定；**我們不可改寫歷史**。

## 2. 檔案地圖與架構決策

```
mimo/
├─ index.html、js/app.js、assets/styles/    法國旅行 Web App（密文金庫＋隨行秘書）
├─ packing.html（＋台南打包大王.html 複本）   打包頁；用 Firebase Realtime Database 即時雙向同步
├─ 2026_*.csv / .md / .txt                  行程、飯店、待辦、打包清單、口袋名單等資料來源
├─ data/data_source.json、DATA_SOURCE.md    資料來源配置（Google 試算表發布端點，不要複製進其他檔）
├─ scripts/build_full_vault.js              把資料 AES-256 加密後注入 app.js 與 encrypted_vault.json
├─ scripts/sync_sheets.sh、sync_pocket_store.js
├─ WORKFLOW_SOP.md、GEMINI.md               給 AI 助理的工作準則（繁體中文、台灣用語）
└─ .github/workflows/deploy.yml             main 有新 commit 就部署到 GitHub Pages
```

**架構決策**：純前端、不用後端；資料以 Google 試算表為唯一來源；敏感資料用本機建置時加密；`vault_secret.json`（放 Gemini 金鑰）已在 `.gitignore`（本次以 `git check-ignore` 確認）。專案文件規定 100% 繁體中文台灣用語，禁用詞對照表在 `GEMINI.md`。

## 3. 未完成項目、已知 bug、失敗過的方法

- PR #1 還沒審閱、沒合併（開了 53 天，2026-10-17 建立）；合併後 GitHub Pages 會自動部署，所以**一定要 RY 同意**。
- Zeabur 若仍有副本：Zeabur 已 12/1 起暫停、12/31 完全關閉（來源：L 的工作備忘，非 repo 內容）。
- 公開 repo 內仍有個人資料（見第 1 節）；歷史清理與改私有未決定。
- Firebase 規則是否限制寫入：**未驗證**，要 RY 到 Firebase 後台確認。
- 旅行已於 2026-09-15 ～ 10-07 進行，網站現在偏封存性質；**之後要維護多少**，RY 沒有說明（未驗證）。
- 失敗過的方法：repo 內沒有記錄。

## 4. 環境依賴與需要 RY 登入或授權的服務

| 服務 | 用途 | 誰登入 |
|---|---|---|
| GitHub（Pages） | 原始碼與部署 | RY |
| Firebase Realtime Database | 打包頁雲端同步；規則在 Firebase 後台 | RY |
| Google 試算表（發布版） | 行程資料單一來源 | RY |
| Gemini API | 隨行秘書功能（金鑰只放本機 `vault_secret.json`） | RY |

本機：Node.js 跑 `node scripts/build_full_vault.js`；專案規定 Python 一律用 `uv` 與 `.venv`。

## 5. 給 AGY 的任務卡

### 任務卡 1：協助 RY 審閱並（經 RY 同意後）合併 PR #1 的安全修正

| 欄位 | 內容 |
|---|---|
| 目標 | 讓 RY 看懂 PR #1 每項修改，確認公開站不會壞。 |
| 背景 | PR #1 開了很久；合併會自動部署公開站。 |
| 限制 | **不可自行合併**；只做審閱、本機測試與白話說明。 |
| 交付物 | 審閱報告（白話）：每個檔案改了什麼、風險、建議。 |
| 驗證方式 | 在 `fix/security-cleanup` 本機開 `packing.html`，手動測：打勾、新增／改名／刪除包包、舊 `台南打包大王.html` 會轉址；截圖附上。 |

### 任務卡 2：盤點公開 repo 中的個人資料並提出處理選項

| 欄位 | 內容 |
|---|---|
| 目標 | 列出所有含個人資料的檔案與處理選項（刪檔、改私有、清歷史）。 |
| 背景 | 公開 repo 含行程、合約、個人帳號路徑；歷史裡還在。 |
| 限制 | 只出清單與選項，**不可改寫歷史、不可改成私有、不可刪檔**，這些都要 RY 同意。 |
| 交付物 | `docs/PRIVACY-INVENTORY.md`（不要複製個資內容本身，只列檔名與類型）。 |
| 驗證方式 | `git ls-files` 與 `rg` 的命令輸出為證。 |

## 6. 可直接貼進 AGY 的啟動提示詞

```text
你是 RY 的程式開發夥伴。RY 是新手，用繁體中文（台灣用語）溝通，先講結論再用白話解釋。
你現在接手 GitHub repo 56webb/mimo。請先完整讀 HANDOFF.md（在分支 handoff/to-agy），再開始。

鐵則：
1. 一律開新分支＋PR，不合併、不部署、不動 main、不改寫 git 歷史。
2. 正式部署、花錢、刪資料、申請帳號、公開 repo，都要 RY 本人明確同意才能做。
3. 不要把任何密碼、token、API key、驗證碼、cookie、個人資料寫進檔案或 commit；環境變數只寫名稱。
4. 所有數字和事實都要附來源，查不到就說查不到。
5. 做完要給證據（測試結果、commit hash 或 PR 連結）。
補充：這個 repo 是公開的，且 GitHub Pages 會在 main 更新時自動部署；絕對不要合併 PR #1 或動 main。報告時不要把個人資料內容貼出來，只列檔名。
第一步：只做唯讀檢查（git status、npm 指令不改檔），用三句話回報你理解的現況與你打算先做的事，等 RY 說可以再動手。
```
