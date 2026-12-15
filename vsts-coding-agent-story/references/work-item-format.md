# VSTS G11N Coding Agent 工作單格式

## 必填欄位

| 欄位 | 填寫規則 |
| --- | --- |
| Work item type | `User Story` |
| Project | `G11n` |
| Title | 以可辨識的功能或問題為主，包含預期成果。 |
| Assigned To | 實際負責人，由使用者指定。 |
| Description | 使用下方模板，保留所有小節。 |
| GitLab Repository | 完整 URL，且一張工作單只能有一個。 |
| Acceptance Criteria | 可由開發者或測試者驗證的結果。 |
| Runner | 在 Description 第一行填入單行指定，預設為 `Runner: backend`。 |

`ai-coding-agent` 不屬於建立時的預設 Tag；只有在使用者明確確認正式派工後才可加入。

## Runner 指定

- 使用者明確指定 `frontend` 時填 `Runner: frontend`，其餘預設填 `Runner: backend`。
- 將指定放在 Description 開頭，獨立成一段純文字，避免使用清單、粗體或程式碼區塊。建單時以 Description 傳遞 Runner；儲存後讀回欄位確認內容。
- 若 Coding Agent 仍回報缺少 Runner，沿用下列提示。需要補留言時，留言全文為單行 `Runner: frontend` 或 `Runner: backend`，並使用 Markdown 送出。

> ❓ 這個工作項目沒有指定 Runner；請在這張單回覆一則留言，內容寫一行「Runner: frontend」（前端工作）或「Runner: backend」（後端工作）。

## Description 模板

```markdown
Runner: backend

## Repository
<完整 GitLab Repository URL>

## 需求內容
<背景、要變更的行為與範圍；若有不在範圍內的項目，明確列出>

## 驗收條件
- [ ] <可驗證條件 1>
- [ ] <可驗證條件 2>

## 開發分支
<指定分支；未指定時填「未指定，請依 Repository 慣例處理」>
```

## 建立前檢核

- [ ] Repository URL 已提供且僅一個
- [ ] 需求有足以開始開發的範圍說明
- [ ] 驗收條件可測試
- [ ] 已指定實際負責人
- [ ] Description 第一行已有單行的 Runner 指定
- [ ] 若要派工，使用者已明確確認需求可開始開發

## 派工後的預期流程

1. 系統建立 Slack Thread 並啟動 Coding Agent。
2. Agent 在 Thread 提問時，直接在原 Thread 回覆。
3. Agent 進行開發、Build 與測試，完成後在 Slack 與 VSTS 回寫 Draft MR。
4. 實際負責人 Code Review；人工確認後才合併。

注意：執行狀態目前不會持久化；若 Pod 消失或重啟，可能需要重新執行。現階段 MR 身份可能是 `JackHuang`。
