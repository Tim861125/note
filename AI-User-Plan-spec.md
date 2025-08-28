# AI - User Plan

# 評估 總共約 44 小時
### ai-user-plan-view
#### Layout 設計 - 4H
#### 一般使用者
- 與 crm sso token 串接，驗證 - 3H
- 顯示該使用者的 AI 功能分佈 - 圓餅圖 - 4H ?
- 顯示該使用者的 AI 功能近期點數使用量 - 折線或長條圖 - 4H
- 顯示點數使用歷史資料表，可以選擇「日期區間」，「AI 功能」篩選，欄位如下 - 4H
	 - AI 名稱
   - 點數狀況，例如：扣除 4 點，請顯示紅色 「-4」，新增 500 點，請顯示綠色「+500」
   - 日期：顯示 yyyyMMdd hh:mm:ss
#### 管理者
- 顯示使用者列表，提供「名稱」、「LoginId」查詢，需要有分頁，欄位如下： - 4H
	- 序號
  - loginId
  - 名稱
  - 產品名稱
  - 剩餘點數
  - 查看詳細資料: 與一般使用者查看資料是一樣的
  - 修改功能設定
- 修改使用者功能設定： - 2H
  - 設定 AI 功能開關
  - 新增點數
- 新增使用者功能設定：- 2H
  - 在 crm 裡，新增一個連結，將 memberid 及 application name 帶入此功能，新增設定，如果有存在，就顯示編輯功能
  - 設定 AI 功能開關
  - 新增點數，預設帶入 500 點
- 一般功能設定： - 2H
  - 新增 AI 功能及點數使用數
  - 設定預設點數
### IPTECH、WEBPAT
- AI 功能開關切換 - 4H
- 每頁右上角，顯示剩餘點數 - 4H
- 使用者設定區塊，新增「點數紀錄」連結 - 2H
- 在使用每個 AI 功能前，提示訊息 - 5H
	- 如果點數足夠，告知使用者「即將扣除 X 點，是否繼續？」
  - 如果點數不足，告知使用者「點數不足，無法使用。」
  - 若使用 AI 功能時，確認完成後，告知使用者，「已扣 4 點，剩餘點數 496 點」

## PBI: [連結](http://devops.ltc:8080/tfs/DefaultCollection/!Backlog/_workitems/edit/138857)
## Plan: [連結](https://docs.google.com/document/d/1D6BxoOFsr83MwjiFBxX3nrLz9wsZqu0XpW-v08K0eTE/edit?tab=t.c3xbrbospomx)
## App 建立

- ai-user-plan-view
  - 一般使用者
    - 提供使用者 dashboard，統計圖表
    - 查看所有 AI 功能，使用狀況及點數消耗
    - 預估每個 AI 功能使用次數
    - 與 crm sso token 串接，驗證顯示
  - 管理者
	  - 使用者點數使用量，統計圖表
    - 各別查詢使用者使用狀況
    - 開關 AI 功能
    - 設定使用者點數
    - 設定預設使用點數

- ai-user-plan-service (Server API)
  - 需要 JWT 驗證使用
  - 考量在 MCP 上，可以運用


## Database
 - 延用 patentPilot Database
 - 加上 crm member id 整合
以下是資料表結構的 markdown 格式：

#### 1. UserPlan

| Column Name     | Data Type  | Description                 |
|-----------------|------------|-----------------------------|
| id              | int     | 流水號             |
| crm_id        | uniqueidentifier    | CRM 識別碼                    |
| created_at      | datetime   | 建立時間               |
| updated_at      | datetime   | 更新時間                 |

#### 2. FeatureSettings

| Column Name     | Data Type  | Description                 |
|-----------------|------------|-----------------------------|
| id              | int     | 流水號      |
| name            | nvarchar(50)    | 功能名稱               |
| description     | nvarchat(max)  | 功能描述        |
| points_cost     | int        | 每次使用所需點數             |
| defalut_points     | int        | 初始點數             |
| created_at      | datetime   | 建立時間              |
| updated_at      | datetime   | 更新時間               |

#### 3. PointTransactions

| Column Name     | Data Type  | Description                                                                 |
|-----------------|------------|-----------------------------------------------------------------------------|
| id              | int     | 流水號                                                          |
| plan_id         | int     | UserPlan 識別碼                                                                   |
| change_type     | nvarchar(50)    |點數異動類型（例如：topup, deduct, refund, bonus）                     |
| points_changed  | int        | 點數增減（正數為加分，負數為扣分）              |
| balance_after   | int        | 本次異動後的剩餘點數                                            |
| feature_id      | int     | 對應使用的功能ID（可為NULL，如點數加值時）                         |
| remark          | nvarchar(max)       | 備註（備註說明或內容）                                                     |
| created_at      | datetime   | 建立時間                                                          |

#### 4. FeaturePointsBalance

| Column Name     | Data Type  | Description                                                                 |
|-----------------|------------|--------------------------------------------------------------|
| id              | int     | 流水號                                                          |
| plan_id         | int     | UserPlan 識別碼     |
| feature_id      | int     | 對應使用的功能ID（可為NULL，如點數加值時）                         |
| points_balance      | int   | 點數剩餘                                                 |
| is_enabled      | boolean    | Whether the feature is enabled (true/false)|
| created_at      | datetime   | 建立時間                                                          |



此表可用於動態控管各項功能的開關狀態，支援定時啟用/關閉。

#### 備註
change_type建議可能值
topup（加值）
deduct（扣除）
refund（退款）
bonus（系統獎勵）

## 顯示參考資料功能

### 即時點數顯示

- 首頁顯示目前剩餘點數，讓用戶隨時掌握狀態。

### 點數扣除提示

- 當功能會扣點，操作前跳出提示視窗：「即將扣除 X 點，是否繼續？」可避免誤按。

### 點數消耗紀錄

- 新增一個「點數紀錄」頁面，明細顯示每次消耗，如：功能、時間、點數數量，可篩選及搜尋。

### 扣點成功/失敗通知

- 扣點後即時顯示提醒（toast/通知），成功顯示剩餘點數，失敗則引導充值。

### 消耗預估/提醒

- 多步驟操作前，預估本次共需扣除幾點，避免最後才發現不足。

### 低點數警告

- 點數低於門檻自動顯示醒目提示或推播，促使用戶儲值。

### 快速儲值入口

- 點數區及警告區設有明顯「快速儲值」按鈕，降低操作門檻。

### 新手體驗教學

- 首次使用時，以導覽或簡單說明，告知哪些功能會扣點、如何查紀錄。

### 自訂通知/限制設定

- 讓用戶自訂每日/每次最大使用點數限制，達到時提醒或限制操作。

### 友善文案與介面

- 協助性、正向且明瞭的文案設計，減輕焦慮，提高信任感。




