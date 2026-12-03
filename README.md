# Codex CLI — Banglish Edition

**Codex CLI** holo OpenAI-er ekta coding agent, ja tomar nijer computer-e locally run kore. Eta diye code explore, write, edit, debug, ebong software development-er onek kaj korte parba.

<p align="center">
  <img src="https://github.com/openai/codex/blob/main/.github/codex-cli-splash.png" alt="Codex CLI splash" width="80%" />
</p>

## Kothay use korba?

- **VS Code / Cursor / Windsurf:** Code editor-er moddhe Codex use korte [IDE setup guide](https://developers.openai.com/codex/ide) follow koro.
- **Desktop app:** `codex app` command run koro, ba [Codex App](https://chatgpt.com/codex?app-landing-page=true) page visit koro.
- **Cloud-based agent:** OpenAI-er Codex Web use korte [chatgpt.com/codex](https://chatgpt.com/codex) e jao.

---

## Quickstart

### 1. Codex CLI install ebong run kora

**macOS / Linux** terminal-e run koro:

```shell
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

**Windows PowerShell**-e run koro:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

Standalone installer default hisebe `https://releases.openai.com/codex` theke download kore. Metadata ba asset download available na hole GitHub Releases fallback hisebe use hoy.

GitHub Releases force korte **macOS / Linux**-e:

```shell
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh
```

**Windows PowerShell**-e:

```powershell
$env:CODEX_INSTALLER_USE_RELEASES_OPENAI_COM='false'; irm https://chatgpt.com/codex/install.ps1 | iex
```

### 2. Package manager diye install

**npm:**

```shell
npm install -g @openai/codex
```

**Homebrew:**

```shell
brew install --cask codex
```

Install complete hole terminal-e `codex` type kore Enter dao. Ebar Codex start hobe.

### 3. GitHub Release theke download

Chaile [latest GitHub Release](https://github.com/openai/codex/releases/latest) theke tomar platform-er suitable binary download korte paro.

Common options:

- **macOS**
  - Apple Silicon / arm64: `codex-aarch64-apple-darwin.tar.gz`
  - Older Mac / x86_64: `codex-x86_64-apple-darwin.tar.gz`
- **Linux**
  - x86_64: `codex-x86_64-unknown-linux-musl.tar.gz`
  - arm64: `codex-aarch64-unknown-linux-musl.tar.gz`

Archive extract korle platform-specific name-er ekta executable pabe. Proyojon hole extract korar por file-tar naam `codex` kore nao.

---

## ChatGPT plan diye Codex use kora

Terminal-e `codex` run kore **Sign in with ChatGPT** select koro.

Plus, Pro, Business, Edu, ba Enterprise plan-er part hisebe Codex use korte ChatGPT account diye sign in korar recommendation deya hoy. Plan-e ki ki included ache, seta [ekhane dekho](https://help.openai.com/en/articles/11369540-codex-in-chatgpt).

API key diyeo Codex use kora jay, kintu tar jonno extra configuration lagbe. Details-er jonno [API key sign-in guide](https://developers.openai.com/codex/auth#sign-in-with-an-api-key) follow koro.

## aro documentation

- [Codex Documentation](https://developers.openai.com/codex)
- [Contributing Guide](./docs/contributing.md)
- [Install & Build Guide](./docs/install.md)
- [Open Source Fund](./docs/open-source-fund.md)

## Language note

Ei branch-e README documentation Banglish-e adapt kora hoyeche. Codex-er source code, command, configuration key, API, technical identifier, ebong upstream behavior unchanged rakha hoyeche. Original technical meaning maintain korar jonno proyojon moto English technical terms use kora hoyeche.

## License

Ei repository [Apache-2.0 License](LICENSE)-er under-e licensed. Original project-er license ebong attribution terms follow koro.
