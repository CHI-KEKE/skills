# Article skills 使用流程

這個資料夾收錄技術文章與心得文章的編輯流程，以及兩類共用的文章編排、圖解、Hexo 排版與文字潤飾 skills。先選適合題材的編輯流程，再按素材與交付形式搭配工具。

## Hexo 技術文章流程

| 順序 | Skill | 這一步的產出 |
| --- | --- | --- |
| 1. 查證內容 | [`tech-analysis`](tech-analysis/SKILL.md) | 需要從程式碼分析時，確認入口、執行鏈路、條件分支、狀態、例外及再次觸發的來源。已有可靠素材時可略過程式碼探索。 |
| 2. 規劃技術文章 | [`technical-article-editor`](technical-article-editor/SKILL.md) | 按讀者要回答的問題規劃 tabs；有跨服務關係時，在總覽放架構圖，再依章節拆出必要的服務關係圖。 |
| 3. 選擇圖解 | [`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 依分支、先後、狀態、跨系統互動或比較關係選圖。一張圖回答一個主要問題，圖上的箭頭必須有素材或程式碼支持。 |
| 4. 製作 Hexo 文章 | [`hexo-article-creator`](hexo-article-creator/SKILL.md) | 確認整體風格與逐段呈現方案後，寫入 `source/_posts/**/*.md`，依方案使用 tabs、圖表與視覺元件，並同步純文字版本。 |
| 5. 回讀文字 | [`speak-human-tw`](speak-human-tw/SKILL.md) | 刪除空轉導語、重複結論與不增加資訊的解釋；保留事實、條件、例外與作者原意。依該 skill 的確認流程處理改稿。 |
| 6. 驗證結果 | [`hexo-article-creator`](hexo-article-creator/SKILL.md) | 執行 Hexo 建置，檢查產出的 HTML 與瀏覽器畫面，包括各 tab、Mermaid 圖、桌面與手機版、純文字內容；任務包含部署時再核對線上版本。 |

順序的核心是 **先查證，再編排，最後畫圖與排版**。例如說明兩個獨立 Job 時，先找出誰建立 Task、誰執行 Task、失敗後由哪個機制再次觸發，才畫重試箭頭。文章完成前可以回到前一步修正，但不能以圖面看起來順暢為由補出未查證的流程。

新文章若尚未定調，先確認讀者、用途、素材及視覺方向。既有文章先盤點原有風格，依 Hexo skill 確認是否沿用及逐段呈現方案；本次工作已確認的選擇可直接沿用。分頁、卡片及圖表都由內容關係決定，沒有固定數量。

## 心得文章流程

觀後感、閱讀心得與個人散文使用 [`reflective-essay-editor`](reflective-essay-editor/SKILL.md)。正文第一句用直擊核心的問句或陳述句，接著讓作品細節、場景與個人反思沿同一條閱讀線推進。篇幅長時用普通小標，Hexo 版也維持連續正文，不分 tabs，預設只新增正式版。

## 這次 2C2P 退款文章的七項經驗

| 項目 | 收錄位置 | 可重用的判斷 |
| --- | --- | --- |
| 1. 問題總覽圖 | [`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 多個故障先在總覽標出不同分歧點與結果，局部細節留給各案例。 |
| 2. 各案例獨立呈現 | [`article-structure-editor`](article-structure-editor/SKILL.md)；Hexo 分頁實作見 [`hexo-article-creator`](hexo-article-creator/references/information-density.md) | 讓每個案例各自交代原因、經過與結果；只有獨立閱讀面向才使用 tabs。 |
| 3. 時間軸歸回案例 | [`article-structure-editor`](article-structure-editor/SKILL.md) | 時間軸、證據與狀態變化靠近它支持的案例，避免讀者跨章拼接。 |
| 4. Mermaid 正確渲染 | [`hexo-article-creator`](hexo-article-creator/references/hexo-conventions.md) | 本站使用 `{% mermaid %}`／`{% endmermaid %}` 包住圖表定義，檢查建置結果與實際畫面。 |
| 5. 分清兩階段與重試路徑 | [`tech-analysis`](tech-analysis/SKILL.md)、[`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 狀態、Task 建立、執行及重新觸發分開查證與繪製。 |
| 6. 各改善方案分開 | [`article-structure-editor`](article-structure-editor/SKILL.md)；Hexo 分頁判斷見 [`hexo-article-creator`](hexo-article-creator/references/information-density.md) | 能獨立評估的方案分別說明問題、做法與限制；不為了對稱硬拆。 |
| 7. 刪除重複的否定解釋 | [`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 已交代的責任邊界不反覆重述；有新條件或操作影響的否定句仍須保留。 |

## Stripe Apple Pay 文章的十項經驗

以下是改寫第一個「全貌」tab 時提煉的判斷。由各 skill 的規則負責實作，這裡記錄案例與選用位置；不要求每篇文章都使用互動圖。

| 項目 | 收錄位置 | 可重用的判斷 |
| --- | --- | --- |
| 1. 開頭呈現商家、Apple Pay、Stripe 的關係 | [`article-structure-editor`](article-structure-editor/SKILL.md)、[`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 多個角色同時登場時，先讓讀者看到角色與連線，再展開設定細節。 |
| 2. 移除開頭重複總述 | [`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 標題與圖已交代的關係，不再換句話說一次。 |
| 3. 分成兩個可點選的具體問題 | [`article-structure-editor`](article-structure-editor/SKILL.md)；互動呈現見 [`hexo-article-creator`](hexo-article-creator/references/information-density.md) | 各問題對應獨立關係，措辭符合已查證的機制；只有可獨立選讀時才使用切換。 |
| 4. CSR 與憑證申請分步呈現 | [`speak-human-tw`](speak-human-tw/references/technical-writing.md)、[`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 有先後的動作依序列出；清單足以說清時不額外加圖。 |
| 5. 保留細部關係圖 | [`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md)、[`hexo-article-creator`](hexo-article-creator/references/information-density.md) | 總覽交代角色，細圖補設定流轉；名稱與方向一致。 |
| 6. 標題縮成段落任務 | [`article-structure-editor`](article-structure-editor/SKILL.md)、[`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 「付款前準備」「付款過程」等標題讓讀者直接定位內容。 |
| 7. 精簡圖說與名詞卡片 | [`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 圖說只補圖中看不出的機制；卡片直接寫用途與必要條件。 |
| 8. 移除重複結尾 | [`speak-human-tw`](speak-human-tw/references/technical-writing.md)、[`article-structure-editor`](article-structure-editor/SKILL.md) | 資訊已落在具體動作或結果時即可停止。 |
| 9. 名詞卡片不用機械的「回答……」句式 | [`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 名詞後直接交代誰使用、做什麼、必要的結果或範圍；真正的問答區可保留問句。 |
| 10. 跨平台操作流程用圖搭配說明 | [`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md)、[`hexo-article-creator`](hexo-article-creator/references/information-density.md) | 在圖上標出操作位置、交付物與交接方向；短說明保留實際按鈕、連結及必要條件。 |

## 帳戶切換與付款鏈路的選圖經驗

這次調整 Stripe Apple Pay 文章的「帳戶與金鑰」及「付款鏈路」時，先依 [`article-structure-editor`](article-structure-editor/SKILL.md) 安排「現況 → 困擾 → 改善後 → 舊交易如何處理」，再依 [`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) 選圖，由 [`hexo-article-creator`](hexo-article-creator/references/information-density.md) 實作與檢查畫面。

| 要說明的關係 | 選用的圖 | 為何適合 |
| --- | --- | --- |
| 設定值如何決定執行時帳戶與 App／後端金鑰 | 依賴圖／資料流圖 | 讓多個來源匯入判定點，再看結果流向誰。 |
| 切換期間的兩次讀取，以及缺資料時的預設來源 | 讀取時間線與缺資料分支圖 | 分別看清切換時點與各欄位的回退路徑，並區分現行行為和風險推演。 |
| 切換前後建立的付款如何延續各自設定 | 以切換點為界的交易泳道／生命週期圖 | 每筆交易的版本線跨越切換點，讀者可看出後續操作仍依該筆付款的資料。 |
| 一筆付款跨越 App、網站、後端與 Stripe | 帶系統邊界的交互／時序圖 | 固定參與者位置，用有資料名稱的箭頭追蹤請求與回傳。 |

卡片只承載可獨立選讀的摘要或方案。當理解依賴箭頭、時間先後、資料分支或系統邊界是關鍵時，應讓相應的圖形承擔這些關係。

## WebStore 退貨退費文章的十二項經驗

以下是從 `Refund-WebStores.md` 的翻修整理出的判準。流程查證、文章結構、圖解、文字與 Hexo 呈現分別由對應 skill 執行；七個分頁和八張圖是該篇文章的結果，不是新文章的固定數量。

| 項目 | 主責 skill | 可重用的判斷 |
| --- | --- | --- |
| 1. 按閱讀目的拆分頁 | [`article-structure-editor`](article-structure-editor/SKILL.md)、[`hexo-article-creator`](hexo-article-creator/references/information-density.md) | 總覽、計算、畫面欄位、條件與跨庫處理若能各自閱讀，可分頁；依問題決定數量。 |
| 2. 全貌先給架構 | [`article-structure-editor`](article-structure-editor/SKILL.md)、[`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 總覽可先畫入口、服務、實際資料表、Job 與 Task 的交接，再補縮寫和對照表。 |
| 3. 各章先定位再展開 | [`article-structure-editor`](article-structure-editor/SKILL.md)、[`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 方法與公式先標在總流程的位置；標題說明要算出、檢查或顯示什麼。模糊章名先用一句話交代所在畫面。 |
| 4. 數量與金額用可核對的例子 | [`tech-analysis`](tech-analysis/SKILL.md)、[`hexo-article-creator`](hexo-article-creator/references/information-density.md) | 排成資料來源、公式、具體輸入與結果；數字和正負號與程式碼、圖保持一致。 |
| 5. 退款欄位交代畫面用途 | [`article-structure-editor`](article-structure-editor/SKILL.md)、[`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 先指出欄位屬於會員訂單明細，再分別說明金額計算與資訊區塊顯示條件。 |
| 6. 抽象欄位追到寫入來源 | [`tech-analysis`](tech-analysis/SKILL.md)、[`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 追操作入口、金額轉換、單據、資料表欄位、同步和前台讀取；例如 `OrderSpreadsAmount` 要以已查證的「待出貨 TS 部分金額取消」流程解釋。 |
| 7. 密集判斷拆開 | [`speak-human-tw`](speak-human-tw/references/technical-writing.md)、[`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 不把多個旗標與 true／false 條件擠成一段；先說目的，再逐項列出輸入與結果。 |
| 8. 運費區分兩個使用情境 | [`article-structure-editor`](article-structure-editor/SKILL.md)、[`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 退貨頁讀運費規則、會員訂單明細查運費退款紀錄；類型以條列呈現，建立入口另列執行鏈路。 |
| 9. 資格檢查用分支與條件表 | [`tech-analysis`](tech-analysis/SKILL.md)、[`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 標出檢查順序、通過與失敗分支；表格列清每個條件及結果。 |
| 10. 資料關係與跨庫交接分清楚 | [`tech-analysis`](tech-analysis/SKILL.md)、[`doc-diagram-optimizer`](doc-diagram-optimizer/SKILL.md) | 寫出 WebStoreDB、ERPDB 的確切表名，以及誰匯入、誰建 Task、誰執行與回寫；桌面時序圖可搭配手機精簡圖。 |
| 11. 清掉無助理解的旁白 | [`speak-human-tw`](speak-human-tw/references/technical-writing.md) | 刪重複結論、無資訊的否定句、示範後的常識提醒與無關追查碼；真正的篩選條件和限制仍保留。 |
| 12. 驗證圖與線上版本 | [`hexo-article-creator`](hexo-article-creator/references/hexo-conventions.md)、[`hexo-article-creator`](hexo-article-creator/references/information-density.md) | 用本站相容的 Mermaid 標籤，建置後檢查各 tab、圖、桌面與手機畫面；部署後核對公開版本，區分 HTTP 內容與視覺渲染驗證。 |

## 其他文章任務的選路

- 一般觀點文、敘事文或生活文章：從 `article-structure-editor` 開始；需要學習範文語氣時才用 [`writing-voice-skill`](writing-voice-skill/SKILL.md)。
- 使用者要共同規劃提案、規格或文件：依需求選用 [`doc-coauthoring`](doc-coauthoring/SKILL.md)。
- 輸出是獨立的側欄式 HTML 分析文件及純 Markdown：使用 [`html-markdown-creator`](html-markdown-creator/SKILL.md) 製作，不把該版面直接搬進 Hexo 文章。
- 只要求潤稿或去 AI 味：使用 `speak-human-tw`；只要求圖解優化：使用 `doc-diagram-optimizer`，不必啟動完整建文流程。
