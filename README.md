# Plugins Catalog

Catalog of the **9** repositories in the SudarshanTechLabs **Plugins** category.

## Repositories

| Repository | Description | Primary language | Visibility |
|---|---|---|---|
| [DroidForge](https://github.com/SUDARSHANCHAUDHARI/DroidForge) | DroidForge — Claude Code plugin for Android developers. Automates keystore, signing, Gradle, version management, and app scaffolding. | Python | Public |
| [KotlinSense](https://github.com/SUDARSHANCHAUDHARI/KotlinSense) | Kotlin language server plugin for Claude Code. Automatic type-error diagnostics, import resolution, and code navigation for Android and Kotlin projects. | Shell | Public |
| [PlayCraft](https://github.com/SUDARSHANCHAUDHARI/PlayCraft) | Google Play Store publishing automation — store listings, ASO, release notes, policy declarations, and compliance for Android developers. | Python | Public |
| [PrivacyPilot](https://github.com/SUDARSHANCHAUDHARI/PrivacyPilot) | Claude Code plugin — auto-generate Play Store-compliant privacy policies and deploy to GitHub Pages for Android apps | HTML | Public |
| [RepoMem](https://github.com/SUDARSHANCHAUDHARI/RepoMem) | Persistent memory for AI coding agents — SQLite + FTS5, zero dependencies, zero API keys | Python | Public |
| [ScrollMyWorld](https://github.com/SUDARSHANCHAUDHARI/ScrollMyWorld) | Codex and Claude skill for building validated scroll-driven cinematic worlds. | Python | Public |
| [TestProof](https://github.com/SUDARSHANCHAUDHARI/TestProof) | Claude Code plugin that builds Playwright and Jest suites and proves the tests catch real bugs. | JavaScript | Private |
| [TokenTrim](https://github.com/SUDARSHANCHAUDHARI/TokenTrim) | Measure where a Claude Code session's tokens go before the first prompt, and prove each cut with an A/B count from the transcripts. | Python | Public |
| [WarmProof](https://github.com/SUDARSHANCHAUDHARI/WarmProof) | Keeps Claude Code's one-hour prompt cache warm while you step away, and proves whether it held. | TypeScript | Public |

## Install from this catalog

`.claude-plugin/marketplace.json` lists the seven repositories that are Claude Code plugins
(DroidForge, KotlinSense, PlayCraft, PrivacyPilot, TestProof, TokenTrim, WarmProof). RepoMem and ScrollMyWorld have
no plugin manifest and are not listed. Each plugin installs from its own repository. TestProof is private for now, so
it installs only for accounts with access to it.

```text
/plugin marketplace add SUDARSHANCHAUDHARI/PluginsCatalog
/plugin install playcraft@sudarshantechlabs
```

A local clone works too (`/plugin marketplace add /path/to/PluginsCatalog`).

## Catalog policy

- Child repositories remain independent and keep their own source, issues, releases, and documentation.
- This catalog records safe repository metadata only; it does not copy source, secrets, sessions, or generated memory data.
- Repository visibility is reported, never changed by the catalog.
- Update entries from actual repository and GitHub evidence.

See [AUDIT.md](AUDIT.md) for category health, documentation coverage, and local-worktree cautions.

---

## About

I'm Sudarshan Kishor Chaudhari, a Senior Quality Engineer, Test Automation specialist, and AI systems builder based in Bangkok, Thailand.

I have 13+ years of experience in software quality engineering, working across SaaS, fintech, gaming, web, mobile, cloud, and digital signage platforms. My background combines hands-on test automation with QA leadership, test strategy, CI/CD, release quality, production investigation, and cross-platform validation.

Alongside my professional QA career, I run [SudarshanTechLabs](https://sudarshantechlabs.com/), my independent engineering and product lab where I design, build, test, and ship software across Android, web, AI, cybersecurity, developer tooling, and cross-platform applications.

### What I work on

- ⚙️ **Quality Engineering & Test Automation** — Playwright, Selenium, Cypress, Appium, API testing, automation frameworks, end-to-end testing, CI/CD, release gates, GitHub Actions, risk-based testing, and production validation
- 🤖 **AI Systems & Automation** — AI agents, multi-agent orchestration, MCP servers, AI-assisted QA, prompt tooling, developer workflows, automation systems, and Claude Code plugins
- 📱 **Mobile & Cross-Platform Applications** — Android applications built with Kotlin and Jetpack Compose, Google Play releases, automated build and publishing pipelines, and cross-platform development spanning iOS, web, Windows, and macOS
- 🌐 **Web Applications & Platforms** — Full-stack applications using Next.js, TypeScript, Firebase, Cloudflare, REST APIs, and modern web infrastructure
- 🛠️ **Developer Tooling & CLI Engineering** — Rust, Python, TypeScript, CLI utilities, multi-repository tooling, build automation, release tooling, and engineering productivity systems
- 🛡️ **Cybersecurity & Observability** — Threat detection, log analysis, security auditing, vulnerability assessment, monitoring, and security-focused developer tools
- 📺 **Digital Signage & Device Platforms** — Content validation, playback testing, device compatibility, production investigation, monitoring, and QA across diverse hardware and operating-system environments

My work sits at the intersection of quality engineering, automation, AI, and software development. I approach products with a QA mindset from the beginning: understanding failure modes, designing for testability, automating repetitive work, and building release confidence into the engineering process.

Through SudarshanTechLabs, I also build products and tools from idea to production, covering architecture, development, testing, CI/CD, release automation, monitoring, and ongoing maintenance.

🌐 [sudarshantechlabs.com](https://sudarshantechlabs.com/) · 💼 [LinkedIn](https://linkedin.com/in/sudarshan-chaudhari) · 🐙 [GitHub](https://github.com/SUDARSHANCHAUDHARI) · ✉️ [sunny.sudarshan@gmail.com](mailto:sunny.sudarshan@gmail.com)
