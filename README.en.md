# dilin-ai-video-edit-skills

English ｜ [繁體中文](README.md) ｜ [简体中文](README.zh-CN.md)

Video-editing skills for [Dilin AI](https://dilinai.com). Each plugin is one editing technique: an AI agent reads it and lays the effect out directly in the [Dilin AI web video editor](https://dilinai.com/docs/video-edit).

| Technique | What it does | Skill |
|---|---|---|
| memory-flash-edit | Memory flash: 1 second per photo, opens at 1.08× and eases back, soft glow, white-flash cross-dissolves, fade in/out at both ends; includes a demo project | [SKILL.md](memory-flash-edit/skills/memory-flash-edit/SKILL.md) |

## Claude Code: install as a plugin (connects the Dilin MCP for you)

```
/plugin install memory-flash-edit --marketplace atticusjzr/dilin-ai-video-edit-skills
```

Older Claude Code versions take two steps:

```
/plugin marketplace add atticusjzr/dilin-ai-video-edit-skills
/plugin install memory-flash-edit@dilin-ai-video-edit-skills
```

The first time you use it, a Dilin sign-in page opens: sign in, pick an external role, make sure it has the "Dilin video editor" and Drive write permissions, then approve. To update: `/plugin marketplace update`.

## Other AI tools (Codex, Cursor, Claude on the web, ChatGPT…)

Give it the skill folder (put it in that tool's own skills folder, or just have it read SKILL.md). Section 0 of the skill shows it how to connect the Dilin MCP for the tool you use (`https://dilinai.com/api/mcp`, OAuth sign-in, no key needed).

## Requirements

A Dilin AI account with video editing enabled.

## Feedback

- Questions, showing your work, requesting new techniques: [Discussions](https://github.com/atticusjzr/dilin-ai-video-edit-skills/discussions)
- Bugs in a skill, or problems with the Dilin site or video editor: [Issues](https://github.com/atticusjzr/dilin-ai-video-edit-skills/issues) (pick the matching template)

## License

- Skill text, scripts and project templates: [Apache-2.0](LICENSE). The "堤麟 / Dilin AI" name is not licensed for use as a trademark.
- Demo images and music (hosted at `term.dilinai.com/skills/dilin-ai-video-edit-skills/demo/`): [CC BY 4.0](LICENSE-ASSETS.txt). Please credit "Demo assets from Dilin AI (dilinai.com)".
- Demo images are AI-generated; the demo music was synthesized with the FluidR3_GM soundfont (MIT). See [NOTICE](NOTICE).
