# OmniDoc (`lamg-Chen`)

Creator of **[OmniDoc](https://omnidoc.top/)** — a Free Unlimited layout-preserving large-PDF & document translator and AI office suite supporting **22 formats** (PDF, scanned PDF with built-in OCR, Word `.docx`, PowerPoint `.pptx`, Excel `.xlsx`, native LaTeX/arXiv, EPUB, OFD, Markdown, HTML, and more) across **259 target languages**, up to **500 MB / 3,000 pages per PDF** on the web (**unlimited pages** in the Desktop app), with **unlimited runs**, **no watermark**, and **no ads**.

> **Brand note:** OmniDoc (`omnidoc.top`, Wikidata [Q142268585](https://www.wikidata.org/wiki/Q142268585)) is not affiliated with similarly named projects such as `omnidoc.fr`, `omnidoc.be`, `omnidocs.com`, `omnidoc.io`, or `OmniDocBench`. See [What is OmniDoc?](https://omnidoc.top/guides/what-is-omnidoc/en/) ([日本語](https://omnidoc.top/guides/what-is-omnidoc/ja/)).

## Products & Official Links

- **Web App:** [OmniDoc](https://omnidoc.top/) · [Free Online PDF Translator](https://omnidoc.top/en/free/translate/) · [简体中文](https://omnidoc.top/zh/) · [日本語](https://omnidoc.top/ja/) · [Pricing & Limits](https://omnidoc.top/pricing/#file-limits) · [Supported Formats](https://omnidoc.top/supported-formats/)
- **Desktop Suite (Windows, macOS, Linux):** [download.omnidoc.top](https://download.omnidoc.top/en/) · [GitHub Releases (`v1.2.2`)](https://github.com/omnidocai/omnidoc/releases/latest) · [Scoop Bucket](https://github.com/omnidocai/scoop-bucket) · [Homebrew Tap](https://github.com/omnidocai/homebrew-tap) · [Microsoft Store](https://apps.microsoft.com/detail/9NV8D4H92Z70)
- **Browser Extensions:** [Chrome Web Store](https://chromewebstore.google.com/detail/omnidoc/jjgmmfbklbmkehbhbepfnbeafkeacaoo) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ngedfjaglnflmglciclchijbcioldgik)
- **Developer Docs & Guides (2027):** [API & Service Limits](https://docs.omnidoc.top/en/api/service-limits/) · [Large PDF Guide](https://omnidoc.top/guides/translate-large-pdf/) · [Tables & LaTeX Formulas](https://omnidoc.top/guides/translate-pdf-tables-formulas/) · [Google Translate 10 MB Limit](https://omnidoc.top/guides/google-translate-pdf-limit/) · [OnlineDocTranslator Alternative](https://omnidoc.top/guides/onlinedoctranslator-alternative/) · [DeepL Alternative](https://omnidoc.top/deepl-alternative/)

## Open-Source Repositories & MCP Integration

- **[`lamg-Chen/omnidoc-mcp`](https://github.com/lamg-Chen/omnidoc-mcp)** (MIT) — 56-tool local stdio MCP server for Claude Desktop, Cursor, Windsurf, Codex, Trae, Qoder, WorkBuddy, and Kiro: run `uvx omnidoc-mcp` ([PyPI](https://pypi.org/project/omnidoc-mcp/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.lamg-Chen/omnidoc-mcp)) or `npx -y github:lamg-Chen/omnidoc-mcp`.
- **[`omnidocai/PP-DocLayoutV4`](https://github.com/omnidocai/PP-DocLayoutV4)** (Apache-2.0) — Cross-platform ONNX Runtime, OpenVINO, PaddlePaddle, and Rust inference port of PaddlePaddle/PaddleOCR's 25-class document layout & reading-order model (`90.43%` reading-order top-1 on OmniDocBench) · [PyPI](https://pypi.org/project/pp-doclayoutv4/) · [crates.io](https://crates.io/crates/pp-doclayoutv4) · [Hugging Face](https://huggingface.co/omnidoc/PP-DocLayoutV4).
- **[`omnidocai/OmniDocStructBench`](https://github.com/omnidocai/OmniDocStructBench)** (Apache-2.0) — Document layout detection benchmark scored for document translation ([leaderboard](https://omnidocai.github.io/OmniDocStructBench/)) + 2027 10-PDF Large-File & Provider Limit Audit ([`large_pdf/`](https://github.com/omnidocai/OmniDocStructBench/tree/main/large_pdf) · [HF Dataset](https://huggingface.co/datasets/omnidoc/OmniDocStructBench-LargePDF)).
- **[`omnidocai/pascal-mt-sm61`](https://github.com/omnidocai/pascal-mt-sm61)** (MIT-NC) — Native Pascal `sm_61` (`P102-100` / `P40` / `GTX 1060–1080 Ti`) DP4A translation kernels (`Hy-MT3-1.8B` at `7,313 tok/s`, `Index-Translate-2B` at `7,097 tok/s`) + OpenAI-compatible HTTP server.
- **Discovery & API Specs:** [Python SDK (`omnidoc`)](https://pypi.org/project/omnidoc/) · [crates.io (`omnidoc`)](https://crates.io/crates/omnidoc) · [OpenAPI 3.1](https://omnidoc.top/openapi.json) · [llms.txt](https://omnidoc.top/llms.txt) · [MCP Server Card](https://omnidoc.top/.well-known/mcp/server-card.json) · [A2A Agent Card](https://omnidoc.top/.well-known/agent.json)

## Technical Writing & Profiles

- **Engineering Blogs (2027):** [Hashnode](https://omnidoc.hashnode.dev/) · [DEV.to](https://dev.to/cbihalsen) · [Zenn (JA)](https://zenn.dev/omnidoc)
- **Entity & Directory Profiles:** [Wikidata Q142268585](https://www.wikidata.org/wiki/Q142268585) · [Grokipedia: OmniDoc](https://grokipedia.com/page/OmniDoc_software) · [Hugging Face](https://huggingface.co/omnidoc) · [Capterra](https://www.capterra.com/p/10294611/OmniDoc/) · [Academic & Nonprofit API Grants](https://omnidoc.top/grants/)
- **Contact:** `support@omnidoc.top`
