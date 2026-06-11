# check-my-stack

一個 Claude Code skill：評估熱門 AI／agent 工具值不值得引入或借鑑時，強制「先盤點自己已有什麼、各自多成熟」再逐點對照工具賣點——而不是先讀工具亮點再回頭找對接處。

寫成 skill 的方法論與實戰背景見部落格文章：[你已經有的越多，新工具能給的越少](https://gggodlin.github.io/blog/check-my-stack/)。

## 安裝

複製到 Claude Code 的 skill 目錄：

    git clone https://github.com/gggodlin/check-my-stack ~/.claude/skills/check-my-stack

之後在對話裡請 Claude「評估 X 值不值得借鑑」或手動 `/check-my-stack` 觸發。

## 內容

- `SKILL.md` — 流程六步（盤點硬性門檻 → 價值主張與健康度 → 逐點對照 → 真缺口檢查 → 殘值清單 → 收斂判決）＋反面清單
- `references/output-template.md` — 報告輸出契約（四區塊＋判決）

## 授權

MIT
