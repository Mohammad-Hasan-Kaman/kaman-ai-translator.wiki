# Getting started

## System requirements

- **Operating system:** Windows 10/11, 64-bit
- **Processor:** Intel Core i3 (4th generation) or equivalent
- **Memory:** 2 GB RAM minimum, 4 GB recommended
- **Disk space:** about 500 MB

1. Download `kaman-ai-translator-<version>-setup.exe` from the [latest release](https://github.com/Mohammad-Hasan-Kaman/kaman-ai-translator/releases/latest) and run it. No Python is required. Installing over a previous version keeps your settings, keys and saved translations.
2. Windows SmartScreen may warn about an unrecognized app because the installer is not code-signed. Only continue if you downloaded it from this repository's releases page.
3. Pick your interface language (Persian, English or Arabic — the interface is trilingual) and theme in **Settings**, then choose the engine (Gemini, Anthropic Claude, or OpenAI-compatible), paste your API key, optionally set a model name, then press **Test connection**. The connection test normally sends a single request. No separate VPN is needed.
4. Open a PDF or EPUB book, then translate a single page, a page range, or the whole book. Maximum-quality mode is the default: a draft pass, deterministic checks, and a targeted review pass only for sections the checks flag; fast mode usually uses one request per section. EPUB pages are read from the rendered text, with the native text layer as the fallback; scanned pages need a vision-capable model.
5. Every finished page is saved at once. Pause, resume or cancel at any time; saved pages are kept. Export a page as TXT, the translated pages as Markdown, or a complete HTML book of the translated pages.

## Local servers

With Ollama (`http://localhost:11434/v1`) or LM Studio (`http://localhost:1234/v1`) translation stays on your own machine and no API key is needed. Local servers stay direct by default; the optional localhost tunnel setting is only for 9Router.
