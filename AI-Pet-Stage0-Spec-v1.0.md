# AI 寵物生活助理 — Stage 0 工程規格書

**文件類型：** Implementation-ready Engineering Specification / Stage 0  
**版本：** v1.0（規格待核准，未開始實作）  
**日期：** 2026-11-08  
**專題：** TAICA 生成式 AI 期末專題  
**正式顯示名稱：** AI 寵物生活助理（不使用其他暫定品牌名稱）  
**開發方式：** Vibe Coding；AI 產生程式碼，使用者負責執行、測試與問題回報  
**主要平台：** Android 手機；React Native + Expo + TypeScript  
**基礎技術：** Expo Router、Expo SQLite、Gemini Function Calling、Cloudflare Workers、Zod、Git  
**本文件性質：** 工程契約、驗收依據與 Stage 1 開發工作清單；不是 APP 原始程式碼。

## 0. 工程決議、範圍及優先原則

1. **P0 是必須真正可用的交付版本**：文字聊天、記事、待辦、行程、記帳、Agent Tool Use、永久儲存、錯誤處理與基本 UI。
2. **P0 保留並實際顯示靜態像素寵物**：首頁保留角色位置，優先在 Stage 1 放入一張簡單、可替換的本機 PNG（例如 `assets/images/pet-idle.png`）；點擊導向聊天。若角色美術尚未完成，先用明確標示的靜態替代圖。此項**不**代表開始開發動畫、語音或懸浮。
3. **不實作 P1～P3**：動態表情／動畫、語音、推播提醒、永久個人偏好記憶、多模型、RAG、課堂摘要、週期課表、全自動最佳化排程、Android Overlay、雲端同步與多人會員系統。
4. 以 **Android + Expo Go 實機測試** 為優先；後續才安排 EAS APK 建置。Expo Go 不等於日後所有原生 Overlay 功能都能使用。
5. **Local-first**：四類生活資料儲存在手機 SQLite，無網路仍可使用手動管理；雲端只負責 LLM。
6. **單一使用者、單一裝置、單一模型** 為 P0 範圍；不做線上註冊或多裝置同步。
7. 工具執行的唯一權威是**本機資料服務與 SQLite 結果**；模型說「成功」不構成操作成功。
8. 每個開發階段通過驗收才進下一階段；若 App 無法啟動、資料遺失、資料寫錯，必須立即停止增加功能。
9. 現有規格中「P1 寵物」與「第一版應看到寵物」的差異，確定解讀為：**P0 靜態圖，P1 互動狀態與動畫**。
10. 原產品規格第三章將記事／待辦、行程、記帳稱為三類工具；工程實作仍保留**記事、待辦、行程、記帳四個獨立資料模組**。

### 0.1 本規格明確採用的預設值

| 項目 | P0 規則 |
|---|---|
| 語言 | 繁體中文（zh-TW） |
| 時區 | `Asia/Taipei`；跨日與週別一律依此計算 |
| 日期 | 本地日期 `YYYY-MM-DD`；精確時間儲存為 UTC ISO 8601 |
| 週的定義 | 週一 00:00 至下週一 00:00（右開區間） |
| 相對日期 | 「明天」= 明日；「下週五」= 下個週一至週日區間內的星期五 |
| 時段口語 | 「晚上」預設 18:00–22:00，但須明示此假設；不可在未確認下擅自據此建立行程 |
| 金額 | 新臺幣正整數元；無小數、無負數；收入／支出由 `type` 區分 |
| 預設優先級 | `normal` |
| 待辦截止 | 可只有日期；不得偷偷補上 23:59 等精確時間 |
| 行程 | 必須有開始及結束時間，並滿足結束晚於開始 |
| 行程衝突 | `[start, end)` 區間重疊即衝突；相鄰不算衝突 |
| 複合指令 | 至少支援同一句話含兩項獨立操作，按每個子任務分別回報 |
| 操作上限 | 每則訊息最多 6 個工具操作、最多 3 輪模型／工具往返；超限回報未完成部分 |
| 會話上下文 | 當前會話最近最多 10 組使用者／助理訊息；資料庫查詢不能靠聊天記憶替代 |
| 開發備援 | 若 Android 開發遭遇阻礙，以 Web 驗證工具契約為備援，不同時維護兩套正式 UI |

## 1. P0 最終功能與可量測驗收

### 1.1 功能矩陣

| ID | 模組 | P0 必要能力 | 最低驗收 |
|---|---|---|---|
| FR-01 | AI 文字聊天 | 收發訊息、寵物人格 Prompt、上下文、Loading／錯誤／重試 | 能正常問答，不把聊天當作寫入授權 |
| FR-02 | 記事 | 新增／列表／查看／修改／刪除／標題內容搜尋 | 記事持久化且搜尋命中正確 |
| FR-03 | 待辦 | CRUD、截止日／可選截止時刻、優先級、完成狀態、排序 | 完成與修改後列表即時同步 |
| FR-04 | 行程 | CRUD、日／週檢視、衝突檢查、指定範圍空檔查詢 | 不自動建立衝突行程；查詢準確 |
| FR-05 | 記帳 | 收入／支出、分類、CRUD、期間查詢、日週月及分類統計 | 程式計算總額，非 LLM 心算 |
| FR-06 | Agent | 判斷聊天／查詢／寫入；呼叫已定義工具；複合指令；必要確認 | 資料庫真的變更；部分失敗如實回報 |
| FR-07 | 永久儲存 | SQLite、唯一 ID、遷移版本、重新啟動資料存在 | 關閉重開仍能正確查詢 |
| FR-08 | 安全可靠 | Schema 驗證、權限分級、防重複、操作結果、合理錯誤碼 | 無 API 時手動功能仍可使用 |
| FR-09 | 基本 UI | 首頁、聊天、管理、行程、記帳、必要設定 | Android 可操作，頁面導航不失效 |
| FR-10 | 靜態像素寵物 | 首頁保留顯示區＋單張 PNG 或替代圖＋點擊聊天 | 角色圖片不遮擋操作、可日後替換 |

### 1.2 P0 必須拒絕的越界功能

不實作通知推播、背景語音收音、語音辨識、長期偏好自動學習、RAG／Embedding、課堂錄音、重複行事曆、外部 Google Calendar、Android 懸浮窗、多人帳號／雲端同步、LLM BYOK、AI 自動改寫未經授權的資料。UI 不放置會讓使用者誤以為已可使用的假按鈕。

### 1.3 完成門檻

- Android 實機可使用所有四類手動資料功能；斷網時依然可操作。
- 可與 Gemini 對話並以自然語言執行查詢及必要的新增、修改、刪除操作。
- 至少一個跨領域複合指令可完成，並清楚顯示各子操作的真實結果。
- 至少 25 個核心測試案例全部通過，含重試、防重複、模糊目標、衝突及 API 失效。
- 手動操作和 AI 操作共用同一份 SQLite 資料，APP 重啟不遺失。
- 可展示核心流程：`使用者文字 → Gemini 提出工具 → 本機驗證／確認 → SQLite 執行 → 結果回傳 → AI 回覆`。
- 所有 API Key 未提交至 Git，也不存在 APK 的可讀明文常數。

## 2. 畫面 IA、導航、操作流程

### 2.1 頁面地圖（Expo Router）

底部分頁固定 5 個：**首頁、對話、管理、行程、記帳**；「設定」透過首頁右上角齒輪進入 Stack 頁面。這樣不需要在手機底部塞六個以上分頁。

| 路由（規劃） | 畫面 | 必要內容及互動 |
|---|---|---|
| `/(tabs)/index` | 首頁 | 「AI 寵物生活助理」標題、靜態寵物圖、今日待辦摘要、文字輸入入口、快速導航、設定入口 |
| `/(tabs)/chat` | 對話 | 訊息列表、輸入／送出、Loading、錯誤重試、工具執行卡片、確認／取消 |
| `/(tabs)/manage` | 記事／待辦 | 頁內分段切換記事／待辦；列表、搜尋／篩選、新增、完成勾選 |
| `/(tabs)/schedule` | 行程 | 週／日切換、日期選擇、行程清單、建立／修改、衝突提醒、可用時段查詢 |
| `/(tabs)/finance` | 記帳 | 今日／本月概要、收支列表、分類統計、期間篩選、新增與編輯 |
| `/settings` | 設定 | P0 只顯示 App 資訊、時區與幣別、隱私說明、AI 連線狀態；不開啟未完成設定 |
| `/notes/[id]` | 記事詳細 | 閱讀、編輯、刪除確認 |
| `/tasks/[id]` | 待辦詳細 | 修改、勾選完成、刪除確認 |
| `/events/[id]` | 行程詳細 | 時間／地點／備註、衝突、編輯／刪除 |
| `/transactions/[id]` | 收支詳細 | 編輯、刪除確認 |

可使用 modal 編輯視窗，路由名稱可依 Expo Router 實際最佳實務小幅調整，但**導航行為與資料契約不可改**。

### 2.2 首頁規格

- 上方 App 名稱＋齒輪設定；中間保留可替換的寵物圖片容器（建議 96–160 dp 方形區域，依手機寬度調整）。
- `assets/images/pet-idle.png`：簡單靜態像素風、PNG、正方形、透明背景優先；圖片資產不綁定 AI 模型；可用暫時素材替換，避免美術卡住核心開發。
- 點按寵物直接導向聊天，**不**要求 P0 擁有狀態動畫。
- 首頁訊息輸入「問問 AI…」：送到聊天頁並帶入輸入內容，避免重複建兩套聊天邏輯。
- 今日待辦摘要：最多顯示 3 筆，按截止日期排序；空資料顯示空狀態。
- 不顯示尚未實作的麥克風、懸浮或提醒按鈕。

### 2.3 共用 UI 狀態

所有列表有 `loading / empty / ready / error`；所有表單有驗證訊息、送出禁用及成功回饋；聊天額外有 `thinking / awaiting_confirmation / executing / partial_success / failed`。後退導航不能造成重複提交；刪除／危險覆寫提供取消。

### 2.4 導航流程

`首頁 → 點寵物／輸入文字 → 對話`；`首頁 → 管理 → 記事／待辦詳細`；`首頁 → 行程 → 行程詳細／新增`；`首頁 → 記帳 → 收支詳細／新增`；`首頁 → 設定`。底部分頁切換保留各頁合理的篩選／列表狀態。

## 3. SQLite 資料契約

### 3.1 共通資料規則

- Database 檔案：`assistant.db`（規劃名），使用 `expo-sqlite`；開啟資料庫時進行 `PRAGMA user_version` 遷移，不刪除使用者現有資料。
- 主鍵使用由 APP 產生的 UUID 字串 `TEXT PRIMARY KEY`；所有時間戳 UTC ISO 8601 TEXT，例如 `2026-11-09T06:00:00.000Z`。
- 日期-only 欄位是 `YYYY-MM-DD`，表示 `Asia/Taipei` 的日曆日期，不要用 UTC 日期代替本地日期。
- 布林值使用 0/1 INTEGER；字串枚舉要有 CHECK 或服務層驗證；金額 INTEGER 僅儲存正整數新臺幣元。
- SQL 一律參數化，不字串拼接使用者／模型內容；跨表寫入／操作日誌使用 transaction。
- 刪除採實體刪除（hard delete），但刪除前確認；成功的操作稽核僅保留必要的 metadata，不記錄 API 金鑰。
- `updated_at_utc` 每次修改同步更新；用唯一 ID 精準修改；不得依模糊文字直接 `UPDATE ... WHERE title = ...`。
- 初版不做雲端同步、加密資料庫（SQLCipher）、複雜全文檢索索引；一般 SQLite LIKE 搜尋可滿足 P0。

### 3.2 資料表：`notes`

| 欄位 | SQLite 型別 | 約束／說明 |
|---|---|---|
| `id` | TEXT | PK UUID |
| `title` | TEXT | NOT NULL，長度 1–100 |
| `body` | TEXT | NOT NULL DEFAULT ''，上限 10,000 字 |
| `tags_json` | TEXT | NOT NULL DEFAULT '[]'；可選標籤，P0 UI 不強制提供 |
| `created_at_utc` | TEXT | NOT NULL |
| `updated_at_utc` | TEXT | NOT NULL |

搜尋 title、body，回傳更新時間倒序；列表必要時分頁，單次最多 50 筆。

### 3.3 資料表：`tasks`

| 欄位 | SQLite 型別 | 約束／說明 |
|---|---|---|
| `id` | TEXT | PK UUID |
| `title` | TEXT | NOT NULL，1–120 字 |
| `description` | TEXT | NOT NULL DEFAULT ''，上限 3,000 字 |
| `due_date_local` | TEXT | NULL 或 YYYY-MM-DD（純日期可有值） |
| `due_at_utc` | TEXT | NULL；有精確時間才填；不得擅自補時間 |
| `priority` | TEXT | NOT NULL DEFAULT 'normal'；`low/normal/high` |
| `status` | TEXT | NOT NULL DEFAULT 'todo'；`todo/done` |
| `completed_at_utc` | TEXT | NULL；完成設時間，恢復未完成時清空 |
| `created_at_utc` | TEXT | NOT NULL |
| `updated_at_utc` | TEXT | NOT NULL |

索引建議：`(status, due_date_local)`。若 `due_at_utc` 有值，`due_date_local` 應同時記錄對應本地日期。

### 3.4 資料表：`events`

| 欄位 | SQLite 型別 | 約束／說明 |
|---|---|---|
| `id` | TEXT | PK UUID |
| `title` | TEXT | NOT NULL，1–120 字 |
| `start_at_utc` | TEXT | NOT NULL，UTC ISO datetime |
| `end_at_utc` | TEXT | NOT NULL，必須晚於 start |
| `time_zone` | TEXT | NOT NULL DEFAULT 'Asia/Taipei' |
| `location` | TEXT | NOT NULL DEFAULT ''，上限 200 字 |
| `description` | TEXT | NOT NULL DEFAULT ''，上限 3,000 字 |
| `created_at_utc` | TEXT | NOT NULL |
| `updated_at_utc` | TEXT | NOT NULL |

索引：`start_at_utc`、`end_at_utc`；P0 不建重複規則欄位。查詢 `[window_start, window_end)` 內所有交疊行程：`event.start < window_end AND event.end > window_start`。邊界相接非衝突。

### 3.5 資料表：`transactions`

| 欄位 | SQLite 型別 | 約束／說明 |
|---|---|---|
| `id` | TEXT | PK UUID |
| `amount_twd` | INTEGER | NOT NULL，1 至 100,000,000；正整數元 |
| `type` | TEXT | NOT NULL；`expense/income` |
| `category` | TEXT | NOT NULL；`food/transport/entertainment/shopping/education/housing/other` |
| `transaction_date_local` | TEXT | NOT NULL，YYYY-MM-DD |
| `note` | TEXT | NOT NULL DEFAULT ''，上限 500 字 |
| `created_at_utc` | TEXT | NOT NULL |
| `updated_at_utc` | TEXT | NOT NULL |

中文顯示對照：`food 飲食`、`transport 交通`、`entertainment 娛樂`、`shopping 購物`、`education 學習`、`housing 住宿`、`other 其他`。收入也用同一分類集合；不確定的收入預設 other，對外清楚顯示。索引：`(transaction_date_local, type)` 與 `category`。

### 3.6 對話及 Agent 執行資料表

**`chat_sessions`**：`id TEXT PK`、`title TEXT NOT NULL DEFAULT ''`、`created_at_utc TEXT NOT NULL`、`updated_at_utc TEXT NOT NULL`。P0 只有一個預設會話；不做多會話管理 UI。

**`chat_messages`**：`id TEXT PK`、`session_id TEXT NOT NULL FK→chat_sessions.id`、`role TEXT NOT NULL ('user'|'assistant')`、`content TEXT NOT NULL`、`status TEXT NOT NULL ('pending'|'complete'|'failed')`、`request_id TEXT NULL`、`created_at_utc TEXT NOT NULL`。只保存使用者／助理可見訊息，不保存完整 system prompt；必要上下文只讀取最近訊息。

**`agent_runs`**：`id TEXT PK`（與 `request_id` 相同）、`session_id TEXT FK`、`user_message_id TEXT FK`、`status TEXT ('pending'|'awaiting_confirmation'|'running'|'completed'|'partial_failed'|'failed'|'cancelled')`、`resume_state_json TEXT NULL`（保存尚未完成的模型往返狀態，供重試或恢復）、`error_code TEXT NULL`、`created_at_utc TEXT`、`updated_at_utc TEXT`。

**`agent_operations`**：`id TEXT PK`（操作 UUID）、`run_id TEXT NOT NULL FK→agent_runs.id`、`step_index INTEGER NOT NULL`、`model_call_id TEXT NULL`、`tool_name TEXT NOT NULL`、`arguments_json TEXT NOT NULL`、`status TEXT ('proposed'|'awaiting_confirmation'|'running'|'succeeded'|'failed'|'cancelled')`、`idempotency_key TEXT NOT NULL UNIQUE`、`result_json TEXT NULL`、`requires_confirmation INTEGER NOT NULL DEFAULT 0`、`confirmed_at_utc TEXT NULL`、`created_at_utc TEXT NOT NULL`、`completed_at_utc TEXT NULL`；加上 `UNIQUE(run_id, step_index)`。

**不要只用模型生成的 tool call ID 防重複**：用 `request_id + step_index` 作為穩定的本機操作鍵；同一 run 的執行計畫要先保存再執行。對已 succeeded 的操作，重試只能回傳既有結果，不可再寫入。若模型首次回應在被儲存前就失聯，因尚未執行任何工具，可安全重試模型請求。

### 3.7 資料庫遷移與資料存取

- 以 Repository 層存取各表；UI、LLM、Agent 不直接寫 SQL。
- 新版本依 `PRAGMA user_version` 依序套用 migration，成功才更新版本號。
- 查詢與統計一律使用 repository/service；對 UI 和 Agent 暴露相同資料結果。
- P0 先不做資料匯出 UI，但所有資料結構必須可遷移；清除 APP 資料可能造成不可復原的本機資料遺失，展示前要先備份測試樣本。

## 4. AI Agent 工具與 Schema 契約

### 4.1 通用型別定義（規格，非程式碼）

| 名稱 | 型別與約束 | 用途 |
|---|---|---|
| `UUID` | string，UUID v4 格式 | 所有資料 ID |
| `LocalDate` | string，`YYYY-MM-DD`，需驗證真實日期 | 日期-only |
| `OffsetDateTime` | string，ISO 8601 **必須有時區偏移量**，如 `2026-11-09T14:00:00+08:00` | AI 傳入精確時間 |
| `UtcDateTime` | string，ISO 8601 `Z` 格式 | SQLite 儲存 |
| `PositiveMoney` | integer，1..100000000 | 正整數 TWD 元 |
| `Priority` | enum `low / normal / high` | 待辦優先級 |
| `TaskStatus` | enum `todo / done` | 待辦狀態 |
| `TransactionType` | enum `expense / income` | 收支 |
| `Category` | enum `food / transport / entertainment / shopping / education / housing / other` | 類別 |
| `PageLimit` | integer 1..50，預設 20 | 限制回傳資料量 |
| `ToolName` | 只能是下方白名單名稱 | 禁止任意函式／任意程式碼 |

每個工具的 schema 都是 object；除說明中的選用欄位外，其他欄位**不允許額外輸入（strict object）**。`update_*` 的 `patch` 至少含 1 個可改欄位；有些改欄位之間需交叉檢查。

### 4.2 統一工具輸出 Schema

所有工具成功／失敗皆回傳相同外層格式：

```json
{
  "ok": true,
  "tool_name": "create_transaction",
  "operation_id": "UUID",
  "data": { "id": "UUID", "amount_twd": 120, "type": "expense" },
  "error": null
}
```

失敗回傳：`ok=false`，`data=null`，`error={"code":"VALIDATION_ERROR","message":"...","details":{...}}`。查詢工具 `operation_id` 可為 null；**不允許在 SQLite 寫入失敗時回傳 ok=true**。模型的最終回答必須使用已核對的操作結果，不得憑空補成功項目。

### 4.3 工具白名單（共 20 個）

表格標記：`必`=必填、`選`=選填；資料型別依 4.1。所有清單輸出皆附 `items` 及 `has_more`（P0 可用 offset）；所有寫入成功回傳變更後的完整實體 `{item: ...}`；刪除成功回傳 `{deleted_id, deleted:true}`，統計回傳程式算出的數字。

#### A. 記事工具（5）

| 工具 | 輸入 Schema（含約束） | `data` 輸出 | 權限 |
|---|---|---|---|
| `create_note` | 必 `title:string(1..100)`；選 `body:string(0..10000)` | `{item: Note}` | L2 |
| `search_notes` | 選 `query:string(0..100)`、`limit:PageLimit`、`offset:int>=0`；空 query = 列最近記事 | `{items: NoteSummary[], has_more: boolean}` | L1 |
| `get_note` | 必 `id:UUID` | `{item: Note}` | L1 |
| `update_note` | 必 `id:UUID`, `patch: {title?:string,body?:string}`，至少一項 | `{item: Note}` | L2 |
| `delete_note` | 必 `id:UUID` | `{deleted_id:UUID,deleted:true}` | L3 |

#### B. 待辦工具（4）

| 工具 | 輸入 Schema（含約束） | `data` 輸出 | 權限 |
|---|---|---|---|
| `create_task` | 必 `title:string(1..120)`；選 `description:string(0..3000)`, `due_date:LocalDate|null`, `due_at:OffsetDateTime|null`, `priority:Priority` | `{item: Task}` | L2 |
| `list_tasks` | 選 `status:TaskStatus|'all'`, `query:string(0..100)`, `from_date:LocalDate`, `to_date:LocalDate`, `limit:PageLimit`, `offset:int>=0`, `sort:'due_asc'|'updated_desc'|'priority_desc'` | `{items: Task[],has_more:boolean}` | L1 |
| `update_task` | 必 `id:UUID`, `patch:{title?,description?,due_date?,due_at?,priority?,status?}`，至少一項；允許明確傳 null 清除截止日／時刻 | `{item: Task}` | L2，模糊多筆改 L3 |
| `delete_task` | 必 `id:UUID` | `{deleted_id:UUID,deleted:true}` | L3 |

待辦若 `due_at` 存在，必須可以算出對應本地 `due_date`；若 `due_date` 與 `due_at` 不一致，報錯。當狀態轉為 `done`，程式設定 `completed_at_utc`；恢復 `todo` 則清除該欄。

#### C. 行程工具（6）

| 工具 | 輸入 Schema（含約束） | `data` 輸出 | 權限 |
|---|---|---|---|
| `create_event` | 必 `title:string(1..120)`, `start_at:OffsetDateTime`, `end_at:OffsetDateTime`；選 `location:string(0..200)`, `description:string(0..3000)` | `{item: Event}` | L2，若衝突需先 L3 覆寫確認 |
| `list_events` | 必 `window_start:OffsetDateTime`, `window_end:OffsetDateTime`；選 `limit:PageLimit`, `offset:int>=0` | `{items: Event[],has_more:boolean}` | L1 |
| `check_schedule` | 必 `start_at:OffsetDateTime`, `end_at:OffsetDateTime`；選 `exclude_event_id:UUID`（編輯現有事件用） | `{has_conflict:boolean,conflicts:EventSummary[]}` | L1 |
| `find_free_slots` | 必 `window_start:OffsetDateTime`, `window_end:OffsetDateTime`, `duration_minutes:int(15..480)`；選 `limit:int(1..20)` | `{slots:[{start_at,end_at}],window_start,window_end}` | L1 |
| `update_event` | 必 `id:UUID`, `patch:{title?,start_at?,end_at?,location?,description?}`，至少一項；時間部分更新須對合併後的事件重新驗證 | `{item: Event}` | L2，若衝突需 L3 覆寫確認 |
| `delete_event` | 必 `id:UUID` | `{deleted_id:UUID,deleted:true}` | L3 |

規則：先由服務層查衝突；衝突不能由模型透過傳入 `override=true` 等參數繞過。只有 APP 顯示完整衝突資訊、使用者明確點選「仍要建立／修改」後，控制器才可在同一個已確認操作內授權覆寫。空檔為指定區間扣除忙碌區間後，長度至少達 duration 的最大連續區間；P0 不自行選「最佳」時段。

#### D. 收支工具（5）

| 工具 | 輸入 Schema（含約束） | `data` 輸出 | 權限 |
|---|---|---|---|
| `create_transaction` | 必 `amount_twd:PositiveMoney`, `type:TransactionType`, `transaction_date:LocalDate`；選 `category:Category`（預設 other）, `note:string(0..500)` | `{item: Transaction}` | L2 |
| `list_transactions` | 選 `from_date:LocalDate`, `to_date:LocalDate`, `type:TransactionType|'all'`, `category:Category`, `limit:PageLimit`, `offset:int>=0` | `{items: Transaction[],has_more:boolean}` | L1 |
| `calculate_expenses` | 必 `from_date:LocalDate`, `to_date:LocalDate`（含結束日）；選 `type:TransactionType`（預設 expense）, `group_by:'none'|'day'|'category'|'month'` | `{total_twd:int, count:int, groups:[{key,total_twd,count}]}` | L1 |
| `update_transaction` | 必 `id:UUID`, `patch:{amount_twd?,type?,category?,transaction_date?,note?}`，至少一項 | `{item: Transaction}` | L2，模糊多筆改 L3 |
| `delete_transaction` | 必 `id:UUID` | `{deleted_id:UUID,deleted:true}` | L3 |

`calculate_expenses` 由 SQLite 聚合計算；此工具一次只統計一種 `type`，若要對照收入與支出，需各查一次；不得將兩者直接相加後標示為「花費」。預設 expense 時回傳的是支出總額。若 AI 要計算某一日多筆新增的合計，必須以實際成功寫入的紀錄金額加總。

### 4.4 Entity 形狀（Tool `data` 的共用對象）

- `Note`: `{id,title,body,tags:string[],created_at_utc,updated_at_utc}`；`NoteSummary` 可以省略完整 body，保留標題與摘錄。
- `Task`: `{id,title,description,due_date:LocalDate|null,due_at:UtcDateTime|null,priority,status,completed_at_utc:null|UtcDateTime,created_at_utc,updated_at_utc}`。
- `Event`: `{id,title,start_at:UtcDateTime,end_at:UtcDateTime,time_zone,location,description,created_at_utc,updated_at_utc}`。
- `Transaction`: `{id,amount_twd,type,category,transaction_date:LocalDate,note,created_at_utc,updated_at_utc}`。

資料庫欄位與對外 JSON 欄位可以依上方對照轉換，但 API／Agent 必須永遠使用同一份正式契約，不得有不同頁面各自定義不同格式。

### 4.5 AI 意圖／工具規則

- 可聊天不一定要呼叫工具；「我不想讀書」不得擅自建立待辦。
- 「幫我記」若不明確是記事或待辦，依語意推斷；若結果會造成實質歧義，先問使用者一次具體問題。
- 查「我的」記事、行程、待辦或支出時，先呼叫真實查詢工具，不能只憑記憶。
- 對既存資料修改時，必須先拿到唯一 ID；同名兩筆時先呈現候選供選擇。
- 使用者已清楚要求新增且資料完整，可以依 L2 直接執行；刪除和衝突覆寫須確認。
- 工具呼叫結果不允許自己假設成功；失敗則應回報原因及是否可重試。
- P0 Reflection 為**程式驗證 + 必要模型摘要回合**，不引入第二個 AI Agent。

## 5. API 契約與端到端操作流程

### 5.1 邊界分工

**Mobile（可信資料執行端）**：畫面、SQLite、所有 Domain Services、Zod 驗證、權限確認、操作日誌、重試與防重複、最終成功狀態。  
**Cloudflare Worker（安全模型代理）**：驗證單人使用憑證、保護 `GEMINI_API_KEY`、請求大小與速率限制、提供固定工具描述、將請求送至 Gemini、保留必要 Gemini 原始工具回合資料、回傳模型文字或工具建議。  
**Gemini（非可信決策建議端）**：自然語言理解、提出工具名稱及參數、依工具結果產生回覆。**Gemini 不直接接觸或寫入 SQLite**。

### 5.2 APP ↔ Worker 的 REST 規格

HTTP 採 HTTPS、JSON，版本前綴 `/v1/agent`。

**`POST /v1/agent/turn`**：

```json
{
  "request_id": "UUID",
  "session_id": "UUID",
  "message": "明天14:00開會一小時，今天午餐120元",
  "history": [{"role":"user","text":"..."},{"role":"assistant","text":"..."}],
  "context": {"now":"2026-11-08T15:39:00+08:00","time_zone":"Asia/Taipei","currency":"TWD"}
}
```

- Header：`Authorization: Bearer <personal-access-token>`（只在手機 SecureStore 與 Worker Secret 保留）、`Content-Type: application/json`。
- Worker 回覆 union：
  - `{"kind":"message","request_id":"...","text":"..."}`；或
  - `{"kind":"tool_calls","request_id":"...","calls":[{"call_id":"...","name":"create_event","arguments":{...}}],"continuation":{...}}`。
- `continuation` 為本回合所需的**不透明模型上下文**，含原始工具 call/ID 與必要簽章；只做透明往返和必要範圍的短期保存，不解讀、更不可自己生成 thought signatures。

**`POST /v1/agent/continue`**：

```json
{
  "request_id": "UUID",
  "session_id": "UUID",
  "continuation": {"opaque_model_turn": "provider-specific data"},
  "results": [
    {"call_id":"...","name":"create_event","result":{"ok":true,"data":{"item":{"id":"UUID"}}}},
    {"call_id":"...","name":"create_transaction","result":{"ok":false,"error":{"code":"VALIDATION_ERROR","message":"..."}}}}
  ]
}
```

Worker 要檢查 `call_id` 與上一輪宣告相符、結果形式合法；再以 Gemini 正式的 function response 格式送回模型。若使用的 Gemini 模型／SDK 有特定函式呼叫 ID 或 thought signature 的要求，必須**原樣保留原始 Part 與 ID**；不能只重新拼出純文字歷史。各 HTTP 回合可無狀態，但本機 `agent_runs.resume_state_json` 要能暫存這段連續操作必需資訊。

### 5.3 文字、單工具、複合工具流程

1. 使用者送出；APP 立即建立 `request_id`、`chat_messages` user 記錄及 `agent_runs(pending)`；阻止同一按鍵重複建立不同 run。
2. APP 送 `/turn`；Worker 驗證使用憑證與 API 限制，將固定 Tool Declarations 和 Prompt 發給 Gemini。
3. **純聊天**：回傳 `kind=message`，寫入 assistant message，標記 run completed。
4. **工具請求**：APP 驗證 ToolName 白名單、Zod 參數、操作數及權限，將完整操作計畫／穩定 idempotency keys 寫入本機 Agent 表。
5. 先執行無副作用查詢；若要執行寫入，依 L2／L3 判斷是否需使用者確認；有疑義時暫停並顯示確認卡／澄清問題。
6. 各操作各自透過 Repository/Service + transaction 執行，回傳 success/failure；不同資料類型的複合操作**不預設全有或全無**，允許部分成功且要分別記錄。
7. APP 向 `/continue` 回傳每筆工具結果；模型生成以真實結果為基礎的回覆。如模型仍提出下一批工具請求，在上限內重複第 4–7 步。
8. 最終聊天畫面顯示各工具結果卡及回覆，其他頁面立即讀取最新 SQLite 資料；回答不得聲稱未成功的項目已完成。

### 5.4 防重複、重試、當機恢復

- 每次使用者**新**送出都產生新 `request_id`；重試同一則訊息**沿用原 request_id**。
- 工具計畫先保存，再執行；同一 run 的第 `step_index` 個工具具有固定 `idempotency_key = request_id:step_index`。
- `agent_operations` 的 UNIQUE 約束阻止同一操作第二次寫入；若有先前成功的結果，重試應回傳當時結果。若 SQLite transaction 失敗，操作標為 failed 並保留原因。
- 建立資料實體與標記操作成功要在**同一個 SQLite transaction** 中提交，避免資料已寫入但操作狀態未更新。
- 若回傳給 Gemini 前網路斷線，已成功工具不可再執行；續傳既有工具結果。
- APP 強制關閉後重啟時，若有未完成 run，提供「查看狀態／繼續處理」；不得偷偷重送已成功的操作。
- 顯示「部分成功：2 筆中 1 筆完成」等明確狀態；不要用空泛的「全部完成」。

### 5.5 資安及成本門檻

- Worker 的 `GEMINI_API_KEY` 與個人存取憑證放入 Workers Secrets；API Key 不放在 APP、`EXPO_PUBLIC_*`、Git、Console 日誌。
- 個人存取憑證為高熵隨機字串，由開發者手動配對寫入 APP SecureStore；**不寫死於公開 APK**。P0 可採單人初次設定，不做正式多用戶登入。
- Worker 逐請求驗證 Bearer token；限制 body 大小、每分鐘請求量、最大工具輪數，適當控制成本。雲端的近似速率限制**不是**嚴格全球費用上限；搭配供應商配額／預算監控。
- 對話第一次使用前清楚說明：聊天內容和回答所需的生活資料片段可能送至 Gemini；使用者可不啟用 AI 而只使用本機功能。
- Worker 不持有個人生活資料庫，也不記錄原始記事、行程、交易內容於一般日誌；傳送最小必要欄位。
- Stage 3 必須選定官方 Gemini 穩定支援 Function Calling 的模型，確認正式 API 模式後鎖定版本。Gemini 進階思考模型若要求附帶函式回合簽章，不得丟失。

## 6. 資料驗證、權限、錯誤回應

### 6.1 驗證階層

1. **表單層**：空字串、數字、日期、必填、最大字數，即時告知。
2. **Agent Tool 層（Zod）**：工具白名單、strict schema、必填欄位、enum、日期時區、額度限制。
3. **Domain Service 層**：時間區間、同名目標歧義、行程衝突、資料存在性、跨欄位一致性。
4. **SQLite 層**：主鍵、NOT NULL、CHECK、UNIQUE、transaction 確認。
5. **回覆層（Reflection）**：確認實際 `ok`、成功數量、失敗原因，再產生文字回覆。

### 6.2 操作權限與確認

| 等級 | 範例 | UI 規則 |
|---|---|---|
| L1 查詢 | 列出待辦、查詢記事、查看支出、檢查空檔 | 有使用者查詢需求可直接執行 |
| L2 明確新增／簡單修改 | 新增待辦、記帳、修改唯一 ID 的某筆已明確指定紀錄 | 指令清楚且無衝突可直接執行；工具結果可見 |
| L3 強制確認 | 任一刪除、同名多筆不確定更新、已存在衝突的行程覆寫、批次高影響操作、超出一般 AI 服務用途的個資外傳 | 顯示目標／內容／影響與「確認／取消」；未確認不寫入 |

確認動作綁定特定 `operation_id` 與參數摘要；使用者更改內容須重新驗證；模型不能在參數中自行宣告「已確認」。對同名多筆應先請使用者**選擇唯一 ID**，不是只做一個模糊的批次覆寫確認。

### 6.3 錯誤碼契約

| code | 出現時機 | 使用者處理／系統反應 |
|---|---|---|
| `VALIDATION_ERROR` | 格式錯、必填缺、金額不合法 | 顯示具體欄位與可修改內容；不寫入 |
| `AMBIGUOUS_TARGET` | 同名兩筆無法確定 | 列出候選、要求選取 ID |
| `NOT_FOUND` | 修改／刪除不存在 ID | 提示已不存在，刷新列表 |
| `SCHEDULE_CONFLICT` | 行程重疊 | 顯示衝突對象，明確詢問覆寫 |
| `CONFIRMATION_REQUIRED` | L3 未同意 | 暫停操作並顯示確認卡 |
| `USER_CANCELLED` | 使用者按取消 | 不執行，不改變資料 |
| `DUPLICATE_OPERATION` | 重試同一已完成操作 | 回傳先前成功結果，不重寫 |
| `STORAGE_ERROR` | SQLite 寫入／交易失敗 | 不報成功；保留可重試狀態 |
| `NETWORK_ERROR` | 網路中斷 | 保留輸入、按重試復原，不重做成功工具 |
| `MODEL_ERROR` | Gemini API 超時／格式錯／不可用 | 人類可理解錯誤；手動功能照常 |
| `UNAUTHORIZED` | Worker 個人 Token 無效 | 不送 Gemini；提示重新配對 |
| `RATE_LIMITED` | 達到 API／Worker 限額 | 顯示稍後再試、不重複寫資料 |
| `TOOL_LIMIT_REACHED` | 超出最多工具次數或輪數 | 停止新操作，清楚列出已完成與未完成 |

### 6.4 例外處理細則

- `2026-02-30`、`NaN`、0 元、負數、小數、`end <= start` 立即拒絕；不可暗中修正並寫入。
- 使用者說「星期三晚上有空嗎」可明確說明用 18:00–22:00 查詢；**若要建立行程，須確認真正的起迄時間**。
- 使用者說「昨天那筆 150 元晚餐改成 180」若有兩筆相似紀錄，先列候選。
- 兩筆行程首尾相接不衝突（如 14:00–15:00 與 15:00–16:00）。
- API timeout 但本機 SQLite 操作已成功，UI 可顯示操作成功、AI 回覆尚未完成，不可誤判整筆失敗。
- 某一操作失敗不可妨礙其他獨立操作的狀態紀錄；即使一個工具失敗也不得回報「全部成功」。

## 7. 專案檔案架構（規劃；不要求 Stage 1 一口氣建立所有檔案）

```text
AI-pet-life-assistant/              # Repo 工作目錄；APP 顯示名稱仍為「AI 寵物生活助理」
├─ src/
│  ├─ app/                         # Expo Router：只負責路由／頁面進入點
│  │  ├─ _layout.tsx
│  │  ├─ (tabs)/
│  │  │  ├─ _layout.tsx
│  │  │  ├─ index.tsx              # 首頁
│  │  │  ├─ chat.tsx               # 聊天
│  │  │  ├─ manage.tsx             # 記事／待辦
│  │  │  ├─ schedule.tsx           # 行程
│  │  │  └─ finance.tsx            # 記帳
│  │  ├─ settings.tsx
│  │  ├─ notes/[id].tsx
│  │  ├─ tasks/[id].tsx
│  │  ├─ events/[id].tsx
│  │  └─ transactions/[id].tsx
│  ├─ features/
│  │  ├─ home/                     # 寵物靜態圖容器與首頁摘要
│  │  ├─ chat/
│  │  ├─ notes/
│  │  ├─ tasks/
│  │  ├─ events/
│  │  └─ finance/
│  ├─ agent/                        # orchestrator、tool registry、confirmation、retry
│  ├─ domain/                       # 業務規則，不依賴畫面
│  ├─ data/
│  │  ├─ database/                 # schema、migrations、SQLite 連線
│  │  └─ repositories/             # 各資料表讀寫
│  ├─ services/
│  │  ├─ ai/                       # Worker API client；未來可替換 Provider
│  │  ├─ datetime/
│  │  └─ security/                 # 個人存取 Token 儲存
│  ├─ contracts/                    # Entity、工具輸入輸出、錯誤碼與 Zod schema
│  ├─ components/                   # 共用 UI
│  └─ constants/                    # 類別、色系、P0 靜態設定
├─ assets/images/pet-idle.png       # 靜態像素寵物，可替換
├─ worker/                          # Stage 3 才建立／部署 Cloudflare Worker
│  └─ src/                          # API 端點、Gemini adapter、Secrets 驗證
├─ tests/
│  ├─ fixtures/
│  ├─ domain/
│  ├─ agent/
│  └─ integration/
├─ docs/
│  └─ stage0-engineering-spec.md
├─ app.json
├─ package.json
├─ tsconfig.json
├─ .gitignore
├─ .env.example                    # 只有欄位示意；不可含真實 Secret
└─ README.md
```

原始碼 Repo 的資料夾名可用英文便於操作，**使用者看見的 APP 名稱必須是「AI 寵物生活助理」**。先使用單一 Expo 專案；不要為擴充性預先引入重型 monorepo 或微服務。若日後 Worker 需要共用純 TypeScript 契約，優先以最小方式匯入 `src/contracts`，並驗證打包相容。

### 7.1 模組責任線

- UI 畫面只呼叫對應 hooks/service，不寫 SQL、不呼叫 Gemini 供應商 SDK。
- Domain Service 處理日期、衝突、金額與資料一致性；Repository 執行 SQLite。
- Agent Controller 僅能呼叫工具登錄表中已實作且通過驗證的工具，不自行建 SQL。
- Worker 只負責模型 API 代理與安全；不保存使用者本機資料，也不執行記事／記帳工具。
- 寵物模組只負責畫面資產及未來狀態映射，不直接綁定 Gemini。

## 8. 完整測試方案與案例

### 8.1 測試基準

- 每項案例使用獨立乾淨 SQLite fixture 或重設後指定資料；不能互相依賴執行順序。
- Agent 日期測試固定現在為 `2026-11-08 15:39 Asia/Taipei`，**只用於自動化測試**；正式 App 仍由裝置讀取真實時間。
- 測試工具回傳及 UI 結果，並直接檢查 SQLite 內容／筆數；不能只檢查聊天文字。
- 模型回應可能有變體，因此斷言重點放在**正確工具、參數、是否寫入以及錯誤處理**。
- 自動測試覆蓋純函式、資料庫與 Agent mock；關鍵導航及輸入流程必須在 Android 手機手動驗證。

### 8.2 核心端到端／整合測試（32 組）

| ID | 前置條件 | 使用者動作／輸入 | 預期工具、資料與畫面結果 |
|---|---|---|---|
| T01 | 空 DB | 手動新增記事「電路學／期末不考第三章」 | notes +1；列表顯示；重開仍存在 |
| T02 | 已有上筆記事 | AI：「找我之前記的電路學考試範圍」 | `search_notes` 命中真實記事；不臆造其他內容 |
| T03 | 已有一筆記事 | 手動改標題和內文 | `update_note` 等效更新唯一 ID；updated_at 改變 |
| T04 | 已有一筆記事 | 刪除記事，按取消 | 無 delete；筆數不變 |
| T05 | 空 DB | AI：「下週五交電路學作業」 | `create_task`；due_date=2026-11-13，due_at=null |
| T06 | 有未完成待辦 | AI：「我有哪些未完成作業？」 | `list_tasks` 回傳 todo，已完成不混入 |
| T07 | 一筆「電路學作業」 | AI：「電路學作業寫完了」 | `update_task` status=done；completed_at 有值 |
| T08 | 有同名兩筆待辦 | AI：「把電路學作業勾掉」 | `AMBIGUOUS_TARGET`；先選 ID，不任意更新 |
| T09 | 空 DB | 手動建立 11/09 14:00–15:00 開會 | events +1，UTC 轉換與本地顯示一致 |
| T10 | 14:00–15:00 已有行程 | 建立 14:30–15:30 行程 | `SCHEDULE_CONFLICT`；未確認不得新增 |
| T11 | 14:00–15:00 已有行程 | 建立 15:00–16:00 行程 | 不算衝突；可新增 |
| T12 | 11/11 18:00–19:00、20:00–21:00 已有行程 | AI：「星期三晚上有連續兩小時空檔嗎？」 | 以18–22明示假設；`find_free_slots` 不回報不存在的兩小時空檔 |
| T13 | 空 DB | AI：「星期五下午三點練團」 | 缺結束或時長；先詢問，不新增 |
| T14 | 空 DB | AI：「午餐120、公車18」 | 兩次 `create_transaction`；兩筆 expense，共138元 |
| T15 | 有本月支出120+18 | AI：「這個月支出多少？」 | `calculate_expenses` 由 SQL 算 138 |
| T16 | 有收入1000、支出300 | 查詢本月支出 | 只算 expense=300，不把收入扣掉 |
| T17 | 兩筆同日金額150且備註晚餐 | AI：「昨天那筆150晚餐改180」 | 先找候選；不可隨機修改 |
| T18 | 空 DB | AI：「明天14:00系學會開會一小時，今天晚餐180」 | `create_event` + `create_transaction`；兩筆確實存在 |
| T19 | 模擬行程成功、記帳 DB 失敗 | 同 T18 | Agent 記錄部分成功；只顯示行程成功／記帳失敗 |
| T20 | 有已成功 120 元記帳 operation | 同 request_id 重試 | idempotency 命中；transactions 筆數仍 1 |
| T21 | API 網路中斷 | 手動新增待辦 | 成功；不需要 Gemini |
| T22 | Worker 未授權 | 傳送聊天 | `UNAUTHORIZED`；無 Gemini 呼叫，不改 SQLite |
| T23 | 模型回傳非法工具名 `execute_sql` | AI 工具執行 | 白名單拒絕、無 SQLite 操作 |
| T24 | 模型回傳 `amount_twd=-3` | 記帳工具 | `VALIDATION_ERROR`；無新紀錄 |
| T25 | 模型回傳 2026-02-30 | 新增待辦／交易 | 不合法日期被拒絕 |
| T26 | 模型回傳 end <= start | 建立行程 | 驗證拒絕；不寫入 |
| T27 | 有一筆行程 | AI：「刪掉這個行程」 | 顯示 L3 確認；取消則不刪 |
| T28 | 已有一筆行程 | AI：「明天開會改15:00–16:00」 | 唯一 ID 更新；衝突檢查使用修改後完整事件 |
| T29 | 有資料且關閉 APP | 重啟 APP | 四類資料均存在；狀態無破損 |
| T30 | AI 操作新增記事成功但 /continue 超時 | 同 request_id 繼續 | 直接取已存結果供模型續傳；無第二筆記事 |
| T31 | 空 DB | AI：「今天好累不想讀書」 | 純聊天，不產生 create/update/delete |
| T32 | 已有手動記帳兩筆 | AI：「今天吃飯花了多少？」 | 依交易日期及分類查真實資料；不只用聊天記憶 |

### 8.3 非功能性與展示測試

- 低網速與網路斷線顯示進度或清楚失敗；工具執行中不會重覆提交。
- 小螢幕 Android 頁籤、表單鍵盤、安全區域、滾動及對話確認卡可操作。
- 圖片缺失時有佔位圖，不因資產載入失敗使 App 白屏。
- API 金鑰搜尋測試：Git 歷史、打包檔與日誌不得出現 Gemini API Key。
- Demo 流程固定包含新增待辦、記帳、複合指令、行程衝突與 SQLite 列表對照。

## 9. Stage 1 實作任務（下一階段開始才產生 APP 程式碼）

**Stage 1 目標：** Android 上可啟動、能導航、具備基本可互動的「假資料版」介面，且首頁看得見一張靜態像素寵物。**本階段不串 Gemini、不建正式 SQLite、不開發完整 CRUD。**

| 順序 | 任務 | 交付物 | 驗收方式 |
|---|---|---|---|
| S1-01 | 建立 Expo 專案並鎖定 SDK／套件版本 | 可編譯 Expo TypeScript 專案 | Expo Go Android 成功開啟 |
| S1-02 | 設定 Expo Router 的 Stack + 5 Tabs | 首頁、對話、管理、行程、記帳、設定路由 | 各 Tab、返回與設定入口正常 |
| S1-03 | 建立共用視覺樣式與元件 | Header、Card、Button、TextInput、EmptyState | 各頁一致且手機無遮擋 |
| S1-04 | 完成首頁內容 | 名稱、靜態寵物、今日待辦預覽、輸入框、捷徑 | 點角色進聊天；輸入可轉到聊天頁 |
| S1-05 | 加入 `pet-idle.png` 圖片 | 至少一張可替換的簡單像素寵物資產 | 圖片正常顯示，不阻礙其他操作 |
| S1-06 | 聊天 Mock UI | 可輸入使用者訊息、展示固定示例 AI 回覆與狀態卡 | UI 可用但清楚標示模擬，不宣稱已連 API |
| S1-07 | 記事／待辦 Mock UI | 分段選單、示例卡片、空狀態、編輯表單外觀 | 能切換、輸入並展示測試狀態 |
| S1-08 | 行程 Mock UI | 日／週畫面、假行程列表、衝突提示樣式 | 日期選擇及頁面切換正常 |
| S1-09 | 記帳 Mock UI | 收支列表、分類、總額示例、表單外觀 | 數值顯示無溢出，互動正常 |
| S1-10 | 基本設定畫面 | App 名稱、時區、幣別及隱私說明占位 | 不顯示未上線功能可執行的假按鈕 |
| S1-11 | Android 實機與版控 | 手動測試紀錄、截圖、Git commit | 啟動、導航、鍵盤、返回、圖片均通過 |

### 9.1 Stage 1 必須遵守的規則

- 本階段 Mock 資料與畫面互動清楚標記 `demo/mock`，不能讓使用者誤以為已寫入 SQLite。
- 若 Stage 1 UI 的表單輸入會改變假資料，重新開 APP 後消失屬正常；Stage 2 才實作真正資料持久化。
- 圖片可先簡單，**不要因為寵物美術拖延 Expo／UI／導航驗收**；保持資產可以直接替換。
- 只改 Stage 1 必要的路由、畫面與通用元件；不要提前生成 Worker、AI Agent、資料庫或提醒程式碼。
- 每完成 1～2 個任務就先開 APP 看成果，使用 Git 留版本；修好當前錯誤才往下。

### 9.2 Stage 1 完成條件（全部必須通過）

1. Android 實機透過 Expo Go 能穩定啟動，無紅屏／白屏／明顯 runtime exception。
2. 五個底部分頁全部可點、頁面狀態正常；設定頁可進可退。
3. 首頁顯示「AI 寵物生活助理」與靜態寵物，點擊寵物進聊天。
4. 首頁輸入文字可帶入聊天；聊天能模擬送出與回覆，但不得假裝已呼叫 LLM。
5. 記事與待辦列表／切換、行程選日、記帳列表與表單具有可操作的 Mock 流程。
6. 安卓鍵盤彈出不遮住主要輸入／送出按鈕；小螢幕可以滾動。
7. UI 空狀態、假資料狀態、錯誤預留區域都可顯示。
8. 不包含未授權的新功能、語音、懸浮、RAG、多模型、動畫。
9. Git 有可還原 commit；README 寫明啟動與目前 Mock 限制。
10. 使用者明確確認 Stage 1 驗收通過，才開始 Stage 2 SQLite。

## 10. Stage 2～6 依賴與驗收閘門（開發路線圖）

| 階段 | 交付 | Gate |
|---|---|---|
| Stage 2 | SQLite schema、Repository、四類手動 CRUD、統計、衝突與日期邏輯 | T01/T03/T04/T09/T10/T11/T15/T16/T21/T25/T26/T29 的手動或自動對應測試通過 |
| Stage 3 | Worker + Gemini API + System Prompt + 文字聊天 + SecureStore 配對 | AI 可聊天，Key 不外露，API 故障手動仍可用 |
| Stage 4 | Tool Registry、Schema 驗證、讀寫工具分批接入 | AI 真正讀寫 SQLite，不依靠假回覆 |
| Stage 5 | 複合指令、確認、Reflection、防重複、續傳 | 所有 32 組測試及補充負面測試通過 |
| Stage 6 | Android 整合、必要 UI 修正、APK、展示與簡報素材 | P0 全部 gate 通過、可實機證明資料庫變更 |
| Stage 7（P1，非本輪） | 寵物表情／動畫、語音、提醒、偏好記憶擇項 | 不影響 P0 功能 |

## 11. Vibe Coding 執行規範（給之後接手本文件的 Coding Agent）

1. **先閱讀本文件，再寫程式。** 本文件是當前唯一 Stage 0 開發契約；有歧義應明確標記，不自行偷偷改需求。
2. 每次只實作指定 Stage 的指定 Sx-xx 任務，不把 P1～P3 先行加入。
3. 每次輸出要附「新增／修改檔案」「啟動方式」「手動測試步驟」「已知問題」，不要只有大量原始碼。
4. 不得在 UI 中直接呼叫 Gemini，也不得在手機端放 Gemini API Key。
5. 不得允許模型直接 SQL、任意網路存取或執行任意程式碼。
6. 所有新增／修改／刪除必須共用 Domain Service 與 Repository；手動和 Agent 不許分裂成兩套資料。
7. 先讓簡單場景能運行再擴充，編譯失敗優先修復；修復時避免重寫不相關模組。
8. 確認涉及可變動 SDK／API 的用法時，以官方文件及實際安裝版本為準，不憑舊範例猜測。
9. 階段完成前列出 gate 測試項；由使用者回報測試結果，AI 協助定位修復。
10. 原則上不要求使用者自己寫程式；必要指令、操作步驟需清楚到可以照做。

## 12. 開發環境與外部文件（非即刻需要全部安裝）

**Stage 1 必要：** Windows 電腦、VS Code（或有程式代理能力的 IDE）、Node.js LTS、Git、Android 手機、Expo Go、GitHub 帳號。  
**Stage 3 才需要：** Google AI Studio 的 Gemini API Key、Cloudflare 帳號與 Wrangler、Expo SecureStore（存個人配對 Token）。  
**Stage 6 可能需要：** Expo 帳號／EAS Build 建置可安裝 APK；如果將來開發 Kotlin Overlay，才考慮 Android Studio + Development Build。  
**不需要：** 現階段購買 Play Store 上架資格、訂閱訓練模型、Supabase／Firebase 雲端資料庫、RAG 向量資料庫。

官方參考（實作前再次檢查版本）：

- Expo Router：https://docs.expo.dev/router/introduction/
- Expo SQLite：https://docs.expo.dev/versions/latest/sdk/sqlite/
- Expo SecureStore：https://docs.expo.dev/versions/latest/sdk/securestore/
- Gemini Function Calling：https://ai.google.dev/gemini-api/docs/function-calling
- Gemini 工具回合與簽章：https://ai.google.dev/gemini-api/docs/tools
- Cloudflare Workers Secrets：https://developers.cloudflare.com/workers/configuration/secrets/
- Cloudflare Workers Rate Limiting：https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/

**機器可讀 Schema 附檔**：`AI_寵物生活助理_P0_Tool_Schemas_v1.0.json`，含相同 20 個工具的 JSON Schema 版契約。此附檔是規格，不是 APP 程式；Gemini 工具宣告應由它轉換成供應商支援的子集，並由本機保留完整驗證。

## 13. Stage 0 驗收清單（本文件完成標準）

- [x] P0 範圍及不做的項目界線清楚。
- [x] 畫面 IA、主要導航及首頁寵物位置已定義。
- [x] SQLite 表、欄位、索引、遷移與資料時間規則已定義。
- [x] 20 個 Agent 工具的必填／可選參數、統一回傳及權限已定義。
- [x] 端到端 API、工具執行、重試、防重複、部分成功流程已定義。
- [x] 資料驗證、確認規則及錯誤碼已定義。
- [x] 專案資料夾職責與界線已定義。
- [x] 32 個可驗證的測試案例已列出。
- [x] Stage 1 可拆解的 11 項任務與 10 項完成條件已定義。
- [ ] **待使用者核准後，才開始 Stage 1 編碼。**

**工程基線結論：** 本版以「能執行真實生活管理動作的 Local-first AI Agent」為 MVP，而非炫技動畫。P0 保留靜態像素寵物作為產品識別與未來擴充入口；不允許任何 P1～P3 特性阻塞 P0 的交付。
