# urpey-agent-workflow

通用的 AI agent 工作規範（BDD 最小實作、高內聚），以及在新專案初始化時自動填入的腳本。

## 安裝

```bash
git clone https://github.com/urpey/urpey-agent-workflow.git ~/dsh_projects/urpey-agent-workflow
ln -s ~/dsh_projects/urpey-agent-workflow/bin/ai-init ~/.local/bin/ai-init
```

## 使用

```bash
ai-init            # 填入目前目錄
ai-init my-project # 填入指定目錄（不存在會建立）
```

會建立 `AGENTS.md`（規範本文）與 `CLAUDE.md`（以 `@AGENTS.md` 匯入，給 Claude Code 讀）。已存在的檔案會略過，不會覆蓋。專案專屬規則請寫在複製後的 `AGENTS.md` 下方。
