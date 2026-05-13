# NotebookLM Paper to PPT Codex Plugin

This repository packages the NotebookLM paper-to-PowerPoint workflow as a Codex plugin.

It creates NotebookLM-generated slide decks from a local PDF or crawlable single-page web URL, downloads the raw deck as `.pptx`, and adds source-aware speaker notes into the final `.pptx` in `mode=full`.

## Layout

```text
.
├── .agents/plugins/marketplace.json
├── plugins/notebooklm-paper-to-ppt/
│   ├── .codex-plugin/plugin.json
│   ├── .mcp.json
│   ├── assets/
│   └── skills/notebooklm-paper-to-ppt/
│       ├── SKILL.md
│       ├── assets/
│       ├── references/
│       ├── scripts/
│       └── tests/
└── MANUAL.zh-CN.md
```

The old Claude Code entrypoint is no longer maintained.

## What It Does

Supported modes:

- `mode=full`: create a NotebookLM deck, download `<output>.raw.pptx`, generate notes, and write the final `<output>.pptx`
- `mode=deck-only`: create and download the raw NotebookLM deck only
- `mode=notes-only`: start from an existing `raw_pptx=...` and only run notes generation

Supported source inputs:

- local PDF
- crawlable single-page web URL
- local text or markdown file for `notes-only`

## Example Prompts

```text
Use notebooklm-paper-to-ppt source=./papers/paper.pdf output=./out/paper.pptx language=zh-CN deck_format=presenter
```

```text
Use notebooklm-paper-to-ppt mode=deck-only source=https://example.com/article output=./out/article-deck.pptx language=zh-CN
```

```text
Use notebooklm-paper-to-ppt mode=notes-only raw_pptx=./out/article.raw.pptx source_url=https://example.com/article output=./out/article.pptx
```

## Requirements

- Codex with repo-local plugin discovery
- `uv`
- `notebooklm-mcp-cli`, which provides `nlm` and `notebooklm-mcp`
- a valid NotebookLM login via `nlm login`
- `pypdf` in the Python used for notes postprocessing when the source is a PDF

The plugin declares the NotebookLM MCP server in `plugins/notebooklm-paper-to-ppt/.mcp.json`.

## Verify

```bash
python3 -m unittest discover -s plugins/notebooklm-paper-to-ppt/skills/notebooklm-paper-to-ppt/tests -p 'test_*.py' -v
python3 -m json.tool plugins/notebooklm-paper-to-ppt/.codex-plugin/plugin.json >/dev/null
python3 -m json.tool plugins/notebooklm-paper-to-ppt/.mcp.json >/dev/null
python3 -m json.tool .agents/plugins/marketplace.json >/dev/null
bash plugins/notebooklm-paper-to-ppt/skills/notebooklm-paper-to-ppt/scripts/check_env.sh
```

Read `MANUAL.zh-CN.md` before using this on important work.
