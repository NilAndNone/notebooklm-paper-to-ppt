# NotebookLM Paper to PPT Codex 插件使用手册

这个仓库现在只保留 Codex plugin 版本。

它适合这类流程：

1. 输入论文 PDF，或一个能直接抓正文的单页 URL
2. 让 NotebookLM 生成 slide deck
3. 下载 `.pptx`
4. 需要时继续把来源相关的 speaker notes 写进最终 PPT

它不是 Google 官方 slide generation API。实际自动化依赖社区 `notebooklm-mcp-cli` 和 NotebookLM 网页能力。

## 目录

```text
plugins/notebooklm-paper-to-ppt/
├── .codex-plugin/plugin.json
├── .mcp.json
├── assets/
└── skills/notebooklm-paper-to-ppt/
    ├── SKILL.md
    ├── assets/
    ├── references/
    ├── scripts/
    └── tests/
```

Codex 发现插件用：

```text
.agents/plugins/marketplace.json
```

## 前置条件

先确认这些命令可用：

```bash
uv --version
codex --version
nlm --version
notebooklm-mcp --help
```

如果还没有 `nlm`：

```bash
uv tool install notebooklm-mcp-cli
```

如果 NotebookLM 登录失效：

```bash
nlm login
```

## 调用方式

在 Codex 里直接说要使用 `notebooklm-paper-to-ppt`，并给出参数。

本地 PDF：

```text
Use notebooklm-paper-to-ppt source=./papers/attention-is-all-you-need.pdf output=./out/attention-is-all-you-need.pptx language=zh-CN deck_format=presenter
```

网页：

```text
Use notebooklm-paper-to-ppt source=https://example.com/article output=./out/article-deck.pptx language=zh-CN
```

只生成 raw deck：

```text
Use notebooklm-paper-to-ppt mode=deck-only source=https://example.com/article output=./out/article-deck.pptx language=zh-CN
```

只给已有 raw deck 加 notes：

```text
Use notebooklm-paper-to-ppt mode=notes-only raw_pptx=./out/article-deck.raw.pptx source_url=https://example.com/article output=./out/article-deck.pptx
```

## 支持模式

- `mode=full`
  - 默认模式
  - 生成 NotebookLM deck
  - 下载 raw `.pptx`
  - 生成 speaker notes
  - 写出最终 `.pptx`
  - 只有 notes 写入最终 PPT 后才算完成
- `mode=deck-only`
  - 只生成并下载 raw `.pptx`
- `mode=notes-only`
  - 不创建 NotebookLM notebook
  - 不重新生成 deck
  - 基于已有 `raw_pptx=...` 加 notes

## 输入输出约定

`full` 和 `deck-only` 的 `source=` 支持：

- 本地 PDF
- 可直接抓正文的单页 URL

`notes-only` 必须给：

- `raw_pptx=...`

并且三选一：

- `source_pdf=...`
- `source_text=...`
- `source_url=...`

如果最终输出是：

```text
./out/deck.pptx
```

默认派生：

- raw deck：`./out/deck.raw.pptx`
- notes 目录：`./out/deck.notes-artifacts/`
- 网页正文缓存：`./out/deck.notes-artifacts/tmp/source_webpage.txt`

## 网页输入边界

网页只抓你给的那个 URL。

不支持：

- 递归抓子链接
- 登录态页面
- 验证码页面
- 必须重度 JS 渲染后才有正文的页面

## 验证

代码和配置验证：

```bash
python3 -m unittest discover -s plugins/notebooklm-paper-to-ppt/skills/notebooklm-paper-to-ppt/tests -p 'test_*.py' -v
python3 -m json.tool plugins/notebooklm-paper-to-ppt/.codex-plugin/plugin.json >/dev/null
python3 -m json.tool plugins/notebooklm-paper-to-ppt/.mcp.json >/dev/null
python3 -m json.tool .agents/plugins/marketplace.json >/dev/null
```

环境验证：

```bash
bash plugins/notebooklm-paper-to-ppt/skills/notebooklm-paper-to-ppt/scripts/check_env.sh
```

如果 PDF notes 后处理使用的 Python 缺少 `pypdf`，环境检查会直接报错；可以安装 `pypdf`，或设置 `NOTEBOOKLM_PPT_PYTHON` 指向已经带 `pypdf` 的 Python。

如果卡在 NotebookLM 登录，先跑：

```bash
nlm login
```

## 重要限制

- 不要把它当成 Google 官方稳定 slide API。
- 不要把本地生成的 PPT 冒充成 NotebookLM 生成的 deck。
- 如果明确要中文 deck，参数里写 `language=zh-CN`。
- NotebookLM 生成 deck 可能较慢，默认每 2 分钟检查一次；15 分钟内都属于正常等待。
- `deck-only` 不会生成 notes。
- `notes-only` 不会重新创建 deck。
