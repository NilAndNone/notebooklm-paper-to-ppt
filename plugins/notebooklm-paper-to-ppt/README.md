# NotebookLM Paper to PPT

Codex plugin for creating NotebookLM-generated `.pptx` decks from papers or single-page web sources.

Main entrypoint:

```text
Use notebooklm-paper-to-ppt source=./papers/paper.pdf output=./out/paper.pptx language=zh-CN
```

The plugin declares:

- skill: `skills/notebooklm-paper-to-ppt/SKILL.md`
- MCP server: `.mcp.json`
- metadata: `.codex-plugin/plugin.json`

See the repository root `README.md` and `MANUAL.zh-CN.md` for full usage.
