# 路澄 LUCE · Agentic Starters

把一個資料夾，設定成 Claude Code / CodeX 知道工作慣例、有清楚分區的專案。
一份 `init.md`、貼進新對話、說一句話、問完三題就設定好。

```
你用 Claude Code  →  拿 cc/init.md
你用 CodeX        →  拿 codex/init.md

1. 打開檔案 → Raw → 全選複製
2. 貼進一個全新的對話
3. 說：跑 LUCE 專案設定
```

剩下交給 AI。它會問你三個問題，然後把這個資料夾設定好。

---

## 設定完你會拿到

- **一段工作慣例** — 對話語言、這個資料夾在做什麼、你要的解釋風格，加兩條底線規則，
  寫進 `CLAUDE.md`（CodeX 版是 `AGENTS.md`）。AI 開這個資料夾就讀得到。
- **一個可重用程序** — `code-review`（看 git 改動）或 `decision-record`（記決策），
  放進官方的專案內 skill 位置 `.claude/skills/`（CodeX 是 `.codex/skills/`），跟著 repo 走。
- **五個工作資料夾** — 進行中、結案、參考素材、紀錄、未分類，各有去處。

全部用 Claude Code / CodeX 官方原生的機制。不建記憶系統、不碰你的全域設定、不留待辦。

## 資料夾長這樣

```
work/       進行中的事（一件一個子資料夾）
archive/    結案 / 封存
library/    給 AI 參考的素材（範例、過去案例、模板）
log/        紀錄、決策、工作筆記
inbox/      外部進來、還沒分類的東西
CLAUDE.md   工作慣例（CodeX 版是 AGENTS.md）
.claude/skills/   官方專案內 skill 位置（CodeX 是 .codex/skills/）
```

## 適用環境

- ✅ Claude Code / CodeX（macOS、Linux、WSL、Windows Git Bash）
- ❌ Anthropic API 直接呼叫、Claude.ai 網頁版、Windows 原生 PowerShell

設定完就結束——開個新對話直接開始用。

---

## 授權

| 內容 | 授權 | 你可以 |
|---|---|---|
| `cc/init.md`、`codex/init.md`、`README.md` | CC BY-NC-ND 4.0 | 下載、安裝、個人 / 非商業使用 |
| 內建 2 份 SKILL.md 範本 | MIT | 自由 fork、修改、商業使用 |

完整條款見 [`LICENSE`](LICENSE)。

---

Built by 路澄 LUCE · 創辦人 Sean Weng · [luceagentic.com](https://luceagentic.com)
