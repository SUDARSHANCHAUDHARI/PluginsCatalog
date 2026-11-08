# Plugins Catalog

Private umbrella catalog for the **7** repositories in the SudarshanTechLabs **Plugins** category.

## Repositories

| Repository | Description | Primary language | Visibility |
|---|---|---|---|
| [DroidForge](https://github.com/SUDARSHANCHAUDHARI/DroidForge) | DroidForge — Claude Code plugin for Android developers. Automates keystore, signing, Gradle, version management, and app scaffolding. | Unknown | Public |
| [KotlinSense](https://github.com/SUDARSHANCHAUDHARI/KotlinSense) | Kotlin language server plugin for Claude Code. Automatic type-error diagnostics, import resolution, and code navigation for Android and Kotlin projects. | Shell | Public |
| [PlayCraft](https://github.com/SUDARSHANCHAUDHARI/PlayCraft) | Google Play Store publishing automation — store listings, ASO, release notes, policy declarations, and compliance for Android developers. | Unknown | Public |
| [PrivacyPilot](https://github.com/SUDARSHANCHAUDHARI/PrivacyPilot) | Claude Code plugin — auto-generate Play Store-compliant privacy policies and deploy to GitHub Pages for Android apps | HTML | Public |
| [RepoMem](https://github.com/SUDARSHANCHAUDHARI/RepoMem) | Persistent memory for AI coding agents — SQLite + FTS5, zero dependencies, zero API keys | Python | Public |
| [ScrollMyWorld](https://github.com/SUDARSHANCHAUDHARI/ScrollMyWorld) | Codex and Claude skill for building validated scroll-driven cinematic worlds. | Python | Private |
| [WarmProof](https://github.com/SUDARSHANCHAUDHARI/WarmProof) | Keeps Claude Code's one-hour prompt cache warm while you step away, and proves whether it held. | TypeScript | Public |

## Install from this catalog

`.claude-plugin/marketplace.json` lists the five repositories that are Claude Code plugins
(DroidForge, KotlinSense, PlayCraft, PrivacyPilot, WarmProof). RepoMem and ScrollMyWorld have no
plugin manifest and are not listed. Each plugin installs from its own repository.

```text
/plugin marketplace add SUDARSHANCHAUDHARI/PluginsCatalog
/plugin install playcraft@sudarshantechlabs
```

This repository is private, so adding it by name needs GitHub access to it; a local clone works too
(`/plugin marketplace add /path/to/PluginsCatalog`).

## Catalog policy

- Child repositories remain independent and keep their own source, issues, releases, and documentation.
- This catalog records safe repository metadata only; it does not copy source, secrets, sessions, or generated memory data.
- Repository visibility is reported, never changed by the catalog.
- Update entries from actual repository and GitHub evidence.

See [AUDIT.md](AUDIT.md) for category health, documentation coverage, and local-worktree cautions.
