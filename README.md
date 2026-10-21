# dilin-ai-video-edit-skills

[English](README.en.md) ｜ 繁體中文 ｜ [简体中文](README.zh-CN.md)

堤麟AI的剪輯技巧技能集。每個外掛是一個單獨的剪輯技巧：AI 讀了就能在[堤麟AI網頁剪輯](https://dilinai.com/docs/video-edit)裡把效果直接排好。

| 技巧 | 做什麼 | 技能直達 |
|---|---|---|
| memory-flash-edit | 回憶快閃：照片每張 1 秒、1.08 緩出縮回、柔光、閃白疊化、頭尾漸顯漸隱；附示範工程 | [SKILL.md](memory-flash-edit/skills/memory-flash-edit/SKILL.md) |

## Claude Code：當外掛裝（會自動接上堤麟 MCP）

```
/plugin install memory-flash-edit --marketplace atticusjzr/dilin-ai-video-edit-skills
```

舊版 Claude Code 分兩步：

```
/plugin marketplace add atticusjzr/dilin-ai-video-edit-skills
/plugin install memory-flash-edit@dilin-ai-video-edit-skills
```

裝好後第一次用會跳出堤麟登入頁：登入、選一隻外部角色、權限要有「堤麟剪輯」和雲端硬碟寫入，按同意即可。更新：`/plugin marketplace update`。

## 其他 AI（Codex、Cursor、Claude 網頁版、ChatGPT…）

把技能直達那一層資料夾交給它（放進它自己的技能夾，或直接讓它讀 SKILL.md）。技能第 0 節會教它按你用的軟體接上堤麟 MCP（`https://dilinai.com/api/mcp`，OAuth 登入，不用鑰匙）。

## 前提

堤麟AI帳號，且帳號已開放「剪輯」。

## 回報與討論

- 使用問題、作品分享、想要的新技巧：[Discussions](https://github.com/atticusjzr/dilin-ai-video-edit-skills/discussions)
- 技能本身的錯誤、堤麟網站／剪輯頁的問題：[Issues](https://github.com/atticusjzr/dilin-ai-video-edit-skills/issues)（選對應模板）

## 授權

- 技能說明、腳本、工程模板：[Apache-2.0](LICENSE)。不授權使用「堤麟／Dilin AI」名稱作為商標。
- 示範圖與配樂（放在 `term.dilinai.com/skills/dilin-ai-video-edit-skills/demo/`）：[CC BY 4.0](LICENSE-ASSETS.txt)，使用時請註明「示範素材來自 堤麟AI（dilinai.com）」。
- 示範圖為 AI 生成；示範配樂用 FluidR3_GM 音色庫（MIT）合成。詳見 [NOTICE](NOTICE)。
