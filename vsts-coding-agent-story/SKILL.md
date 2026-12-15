---
name: vsts-coding-agent-story
description: "Create a VSTS G11N User Story that is ready to hand off to the Coding Agent. Use when the user asks to create, draft, or dispatch a Coding Agent work item; do not use for general backlog writing."
---

# VSTS Coding Agent User Story

建立或更新 VSTS G11N Board 的 **User Story**，使其可由 Coding Agent 安全執行。範例工作單：`https://91appinc.visualstudio.com/G11n/_workitems/edit/674992`。

先讀取 [work-item-format.md](references/work-item-format.md)，再依其中的欄位與 Description 模板操作。

## 建立原則

- 一張工作單只涵蓋一個 GitLab Repository；跨 Repository 的需求拆成多張 User Story。
- Repository URL、需求內容、驗收條件是建立前的必要資訊。Repository 必須是完整、可存取的 GitLab 網址，不能猜測或以專案名稱代替。
- 指派給使用者指定的實際負責人。未指定時，先詢問；不可自行推定。
- 開發分支可省略。使用者有指定時，原樣寫入 Description。
- User Story 建立後預設為「待確認」，**不得**加入 `ai-coding-agent` Tag。

## 執行方式

1. 從使用者提供的內容萃取標題、Repository、背景/需求、驗收條件、負責人與可選的開發分支。資訊不足時，先以最少的問題補齊必要欄位；若只有驗收條件不足，協助提出可驗證的條件供確認。
2. 使用目前可用的 Azure DevOps／VSTS 連線或使用者已開啟的瀏覽器工作階段，在 `G11n` 專案建立 **User Story**。將描述完整填入，並指派給指定負責人。
3. 建單時在 Description 第一行填入 `Runner: backend`。使用者明確指定 `frontend` 時，改填 `Runner: frontend`。儲存後讀回 Description，確認 Runner 恰好出現一次且獨立成行。格式見 [Runner 指定](references/work-item-format.md#runner-指定)。
4. 回報工作單 URL、標題、負責人、Repository、Runner 與派工狀態。若無法存取 VSTS，產出可直接貼上的標題、含 Runner 的 Description 與欄位值，並清楚說明建單狀態。不可虛構 work item ID 或連結。

## 正式派工的雙重確認

只有使用者明確表示「需求已確認、可以開始開發」或明確要求派工時，才在既有或新建工作單加上 `ai-coding-agent`。

加 Tag 前，重新確認工作單只有一個 Repository，且已儲存的 Description 中有獨立一行的 Runner、完整 Repository URL 與驗收條件。加 Tag 即會啟動 Agent、建立 Slack Thread 並消耗測試額度；不要把「建立」、「草稿」、「測試工單」或含糊的同意視為派工授權。

加 Tag 後，回報已正式派工，以及後續由 Agent 在 Slack Thread 提問、完成時回寫 Draft MR；Agent 不會自行合併主分支。

## 限制與例外

- 此流程目前是 QA／測試階段，沒有 queue 或持久化狀態。Pod 重啟造成中斷時，需由使用者決定是否重新執行。
- 現階段底層使用 Claude Code 的預設設定與個人額度，避免不必要的派工。
- Draft MR 目前可能顯示為 `JackHuang` 建立。這是既有 PAT 身份限制，不代表需求的實際負責人。
