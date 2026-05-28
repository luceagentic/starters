# 路澄 LUCE · Claude Code 專案設定包

> © 2026 路澄 LUCE · luceagentic.com · 完全由創辦人 Sean Weng 一手打造。
> 本文件透過 `github.com/luceagentic/starters` 發布。授權見文末 LICENSE。

把這份檔案貼進一個全新的 Claude Code 對話、說一句「跑 LUCE 專案設定」，
Claude 會問你三個小問題，然後把這個資料夾設定成一個它知道工作慣例、
有清楚分區、而且附一個可重用程序的專案。問完就設定、設定完就停。

---

## 這份設定會建立什麼

設定完成後，這個資料夾會多出三樣東西，全部用 Claude Code 官方原生的機制：

- **一段寫進 `CLAUDE.md` 的工作慣例** — 對話語言、這個資料夾在做什麼、你希望
  Claude 怎麼跟你解釋技術細節，加上兩條底線規則。Claude 每次開這個資料夾都會讀到。
- **一個放進 `.claude/skills/` 的可重用程序** — 你二選一（檢查程式改動、或記錄決策）。
  這是 Claude Code 官方讀取 skill 的專案內位置，跟著 repo 走、不用碰任何隱藏設定。
- **五個工作資料夾** — `work/`、`archive/`、`library/`、`log/`、`inbox/`，
  讓進行中的事、結案的事、參考素材、紀錄、還沒分類的東西各有去處。

不建立記憶系統、不接管你的其他設定、不留待辦清單。設定完就是一個乾淨可用的專案。

## 適用環境

| 可以跑 | 不行 |
|---|---|
| Claude Code（macOS / Linux / WSL / Windows Git Bash） | Anthropic API 直接呼叫（沒有 `AskUserQuestion`） |
| | Claude.ai 網頁版（沒有 Write / Edit） |
| | Windows 原生 PowerShell（沒有 `mkdir -p`，請改用 WSL 或 Git Bash） |

## 怎麼開始

把整份檔案貼進新對話，說以下任一句：

- 「跑 LUCE 專案設定」
- 「Run LUCE setup」
- 「幫我跑 LUCE 設定包」

Claude 讀到就會從下面的「設定步驟」開始。

═══════════════════════════════════════════════════════════════════════════

# 給 Claude 的設定指令

> 以下是給 Claude Code 執行的指令。使用者貼完檔案、說了上面任一句之後，
> 你（Claude）就照「步驟 1 → 5」依序做完。每個步驟都可以單獨重跑。
> 做完步驟 5 的收尾訊息就停下，不要接著做別的事。

## 設定步驟（依序做、做完即停）

### 步驟 1 — 環境確認（只讀、不寫任何檔）

先確認三件事，用 Read 跟 Bash 讀就好、**不要建任何資料夾、不要寫任何檔**：

1. **作業系統**：`uname -s`。
   結果含 `MINGW` / `CYGWIN` / `MSYS`（Windows 原生 shell）→ 印
   「偵測到 Windows 原生環境，這份設定需要 WSL 或 Git Bash，請換環境再跑」、**停下**。
   `Darwin` / Linux / WSL → 往下。
2. **這個資料夾有沒有裝過**：Read `CLAUDE.md`。讀不到 → 記「沒有 CLAUDE.md」。
   讀得到 → 看裡面有沒有今天日期的 `## 路澄 LUCE 專案設定 · {{TODAY}}`
   （`{{TODAY}}` = `date +%Y-%m-%d`）。有 → 記「今天已設定過」、後面步驟 3 會跳過寫入。
3. **是不是 git repo**：`test -d .git && echo yes`（純資訊、步驟 5 會用到）。

把這三點用兩三行印給使用者看，然後直接往步驟 2，不用等使用者按 Enter。

### 步驟 2 — 問三個問題

用一次 `AskUserQuestion` 問這三題（一個批次、三題）：

```
questions:
  - header: "語言"
    question: "你希望我用什麼語言跟你對話？"
    multiSelect: false
    options:
      - { label: "繁體中文", description: "Traditional Chinese" }
      - { label: "簡體中文", description: "Simplified Chinese" }
      - { label: "English", description: "英文" }
      - { label: "日本語", description: "日文" }
  - header: "工作類型"
    question: "這個資料夾主要會放哪一類工作？我會據此調整協助方式。"
    multiSelect: false
    options:
      - { label: "程式開發", description: "寫 / 改 code、跑測試、debug" }
      - { label: "寫作與內容", description: "文章、文案、企劃、文件" }
      - { label: "研究與筆記", description: "查資料、整理、做摘要" }
      - { label: "混合", description: "以上都有" }
  - header: "解釋風格"
    question: "我跟你解釋技術細節時，你想要哪一種？"
    multiSelect: false
    options:
      - { label: "白話為主", description: "用日常語言、不預設我懂術語" }
      - { label: "直接用術語", description: "不用先鋪陳基礎、講重點就好" }
```

把答案存成 `{{LANG}}`、`{{WORKTYPE}}`、`{{STYLE}}`。

把 `{{STYLE}}` 轉成一句寫進 CLAUDE.md 的話 `{{STYLE_LINE}}`：
- 選「白話為主」→「解釋技術細節時用日常語言，不要預設我懂術語。」
- 選「直接用術語」→「解釋技術細節時直接講重點，不用先鋪陳基礎。」

### 步驟 3 — 寫入 CLAUDE.md 的工作慣例段

**重跑判斷**：步驟 1 如果記到「今天已設定過」，跳過這一步、直接進步驟 4。

先組好下面這段（把 `{{...}}` 全換成實際值，換完不該有任何 `{{` 留著）：

— — — 工作慣例段 開始 — — —

```markdown
## 路澄 LUCE 專案設定 · {{TODAY}}

這段是「LUCE 專案設定包」寫進來的工作慣例。從現在起這段歸你所有、可自由編輯。
重跑設定只會在檔尾再加一段新日期的、不會動已經存在的內容。

### 工作慣例
- 對話語言：{{LANG}}
- 這個資料夾主要在做：{{WORKTYPE}}
- {{STYLE_LINE}}

### 兩條底線
- workspace 以外的破壞性操作（`rm -rf`、`git push --force`、改 schema、移除套件），
  動手前先說一聲、確認再做。
- 用到外部 library / API / CLI 之前，先對著它當前版本的官方文件查一次再寫，
  不要只憑印象中的用法。

### 資料夾用途
- `work/` — 進行中的事，一件事一個子資料夾。
- `archive/` — 結案或封存。
- `library/` — 給我參考的素材（範例、過去案例、模板）；要我產出前可先翻這裡。
- `log/` — 紀錄、決策、工作筆記。
- `inbox/` — 外部進來、還沒分類的東西。

### 官方工具（要累積偏好、做自動化時用這些，不用另外記在這份檔）
- 訊息開頭打 `#`（或打 `/memory`）→ 把一條偏好寫進 CLAUDE.md。
- 訊息裡用 `@檔案路徑` → 直接讓我看那個檔。
- hooks（在 `.claude/settings` 註冊）→ 讓某件事每次自動發生。
- `.claude/skills/<名字>/SKILL.md` → 把多步驟流程做成可重用程序。
- 連按兩下 Esc → 對話倒帶到前面某個點。
```

— — — 工作慣例段 結束 — — —

寫入規則（**整檔回寫，不要用 Edit 去 append**——既有檔沒有保證唯一的錨點，Edit 容易出錯）：

- **沒有 CLAUDE.md** → 直接 `Write` 一個新的，內容就是上面這段。
- **已有 CLAUDE.md** → 先 Read 拿到既有全文，把「既有全文 + 一個空行 + 上面這段」
  整份 `Write` 回去。既有內容完全不動，新的接在後面。

寫完印「✓ 工作慣例已寫進 CLAUDE.md」，進步驟 4。

### 步驟 4 — 放一個可重用程序到 `.claude/skills/`

> Claude Code 會自動讀取專案根目錄 `.claude/skills/` 底下的 skill（這是官方的
> 專案內 skill 位置，跟著 repo 走）。所以這一步**不需要任何 symlink、不碰
> `~/.claude/` 任何東西**——直接把檔案寫進這個資料夾就好。

先問使用者要哪一個：

```
questions:
  - header: "可重用程序"
    question: "先放哪一個？兩個都是寫進去就能用的。"
    multiSelect: false
    options:
      - { label: "code-review", description: "請我看你的 git 改動，挑出問題跟可以簡化的地方" }
      - { label: "decision-record", description: "把一個決策用結構化格式記進 log/" }
```

依答案（`code-review` 或 `decision-record`），到本檔最下面「可重用程序範本」找對應的
`~~~skill-template:<slug>~~~ … ~~~end-skill-template~~~` 區塊，把兩個標記**中間**
的內容（不含標記行）`Write` 到 `.claude/skills/<slug>/SKILL.md`。先確保資料夾在：

```bash
mkdir -p .claude/skills/<slug>
```

印「✓ 已放入 <slug>」，進步驟 5。

### 步驟 5 — 建工作資料夾、收尾

建五個工作資料夾（`mkdir -p` 本來就重跑無害）：

```bash
mkdir -p work archive library log inbox
```

如果步驟 1 看到這是 git repo，印一句提醒：

```
這是 git repo。log/ 跟 inbox/ 可能會放你不想 commit 的東西，
要的話把這兩行加進 .gitignore：
  log/
  inbox/
```

最後印這段收尾、然後**停下、等使用者下一句、不要主動繼續**：

```
路澄 LUCE 專案設定 · 完成 ✓

已經幫你設定好：
- CLAUDE.md 多了一段工作慣例（語言、工作類型、解釋風格、兩條底線）
- .claude/skills/<你選的>/ 已就位
- work / archive / library / log / inbox 五個資料夾建好了

接下來：
1. 關掉這個對話、開一個新的 Claude Code 對話（新對話才會載入剛寫的 CLAUDE.md）
2. 打 /<你選的程序名> 試一下
3. 或直接交辦工作——我已經知道這個資料夾的慣例了

到這裡。
```

---

# 可重用程序範本（給 Claude 抄）

> 下面兩個 `~~~skill-template:<slug>~~~` 區塊各是一份完整 SKILL.md。步驟 4 依使用者
> 選擇，把對應區塊**中間**（不含 `~~~` 標記行）的內容寫到 `.claude/skills/<slug>/SKILL.md`。
> 這兩份 SKILL.md 採 MIT 授權（見文末），使用者可自由 fork 修改。

~~~skill-template:code-review~~~
---
name: code-review
description: 檢查目前的 git 改動。當使用者說「review 一下」「看我的改動」「commit 前幫我檢查」、或想在送出前確認 staged / unstaged 變更時觸發。挑出正確性問題與可簡化處。
---

# code-review

檢查使用者目前的 git 改動。

## 步驟

1. 先看有沒有東西可看：
   ```bash
   git diff --stat HEAD
   ```
   staged 跟 unstaged 都沒變更（輸出是空的）→ 回
   「目前沒有 staged / unstaged 的變更。先 `git add` 想看的檔，或先改點東西再叫我。」
   然後停下。

2. 有變更就拿完整 diff：
   ```bash
   git diff HEAD
   ```

3. 對著 diff 分兩類回報：
   - **正確性**：可能的 bug、沒處理的邊界、被吞掉的錯誤、型別不對、會壞的地方。
   - **可簡化**：重複邏輯、可用既有函式取代、過度設計、命名不清。

4. 每點給：檔案 + 大概行數、問題、建議怎麼改。沒問題就直說「這版看起來沒問題」，不要硬湊。

## 原則
- 只看這次 diff 的範圍，不要擴張去 review 沒動到的程式。
- 先講高把握度的，不確定的標「不確定」。
- 不直接改檔，除非使用者要你改。
~~~end-skill-template~~~

~~~skill-template:decision-record~~~
---
name: decision-record
description: 記錄一個決策。當使用者說「把這個決策記下來」「記一下剛決定的」「寫個決策紀錄」、或剛做完一個有取捨的選擇想留底時觸發。用結構化格式寫進 log/。
---

# decision-record

把一個決策用結構化格式記下來，存到 `log/`。

## 步驟

1. 確認資訊足夠。使用者只說「記一下」但沒講內容 → 先問：
   - 決定了什麼？
   - 為什麼要做這個決定（背景 / 當時的限制）？
   - 考慮過哪些其他選項、為什麼沒選？
   等回答再往下。

2. 算檔名：
   ```bash
   mkdir -p log
   ```
   路徑 = `log/$(date +%Y-%m-%d)_decision-<slug>.md`（`<slug>` 用主題的英文 kebab-case 短名）。

3. 用這個格式 Write：
   ```markdown
   # <決策標題>

   - 日期：YYYY-MM-DD
   - 狀態：已決定

   ## 背景
   <為什麼要決定、當時的限制 / 脈絡>

   ## 決定
   <決定了什麼>

   ## 考慮過的其他選項
   - <選項 A>：<為什麼沒選>
   - <選項 B>：<為什麼沒選>

   ## 後果
   <這個決定帶來什麼、要留意什麼>
   ```

4. 寫完回報檔案路徑。

## 原則
- 重點記「為什麼」，不是「做了什麼」——之後的人會想知道當時的取捨。
- 一個決策一個檔。
~~~end-skill-template~~~

---

## 設定說明

這份設定只做一件事：把一個資料夾，設定成一個 Claude 知道工作慣例、有清楚分區的專案。
它刻意做得小——問完三題、寫好慣例、放一個程序、建好資料夾就結束。

資料夾用一般的英文名（`work` / `archive` / `library` / `log` / `inbox`），不用編號前綴——
名字看了就懂、之後要加新資料夾也不用想序號。怎麼用比怎麼命名重要，你接手後想改也行。

skill 放在 `.claude/skills/`，這是 Claude Code 官方讀取專案內 skill 的位置。
它跟著這個資料夾走：commit 進 git、或整個資料夾搬走、複製給別人，skill 都在裡面、
不用另外設定。所以這份設定完全不需要動到 `~/.claude/` 任何隱藏設定。

要演化、累積偏好的部分，CLAUDE.md 裡列了 Anthropic 官方的幾個工具（`#`、`@`、hooks、
skills、Esc 倒帶）。用官方工具比自訂一套規則划算——它們會跟著 Claude Code 一起更新。

## 常見問題

**重跑設定會怎樣？**
同一天重跑：偵測到當天那段就跳過、不重複寫。不同天重跑：在 CLAUDE.md 檔尾再加一段
新日期的、舊的不動，你自己決定要不要清理。

**我已經有自己的 CLAUDE.md？**
不會被覆蓋。新的工作慣例段接在你既有內容後面。

**`library/` 我用不到？**
空著沒關係。它是給「想讓我參考你的範例 / 過去案例」的人用的，用不到就放著。

---

Built by 路澄 LUCE · 創辦人 Sean Weng · luceagentic.com

## LICENSE

本 repo 含兩種授權：

1. **設定包指令**（`cc/init.md`、`codex/init.md`、`README.md`）：採
   **CC BY-NC-ND 4.0**（姓名標示—非商業性—禁止改作）。你可以下載、安裝、個人或
   非商業使用；未經路澄 LUCE 書面同意，不得修改、再散布或商業使用。
   全文：https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode

2. **內建的 2 份 SKILL.md 範本**（`code-review` + `decision-record`，上面
   `~~~skill-template:~~~` 區塊內）：採 **MIT 授權**。你可以自由 fork、修改、再散布、商業使用。
