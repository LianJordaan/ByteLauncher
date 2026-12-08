# ByteLauncher

An independently maintained fork of the [Modrinth App](https://modrinth.com/app) (`modrinth/code`) that bakes in a **Vencord-style plugin system** — toggle plugins in-app that hide ads, run the same Minecraft instance multiple times, or apply custom CSS/themes. Plugins load on every launch with **no debug port and no background process**.

- **Keeps your data.** Releases ship a standalone `ByteLauncher.exe` (no installer) — put it wherever you like (e.g. `%LOCALAPPDATA%\ByteLauncher\`). It reads the **same data directory** as the Modrinth App (`%AppData%\ModrinthApp\`), so your instances, accounts, settings and worlds carry over automatically. ByteLauncher and the Modrinth App can even sit side by side.
- **Updates on your terms.** Upstream Modrinth updates are optional. Run the manual sync workflow whenever you want, choose a release or use the latest stable version, and publish a ByteLauncher release separately when ready. There is no sync or release schedule.
- **Built-in plugins.** Hide Ads, Multi-Launch, and Custom CSS — manage them in **Settings → Plugins**.
- **Managed Java maintenance.** The launcher checks its own Java installations for updates within the required major version, validates replacements before switching paths, and defers old-runtime cleanup while games or installs are active. User-provided Java installations are preserved.

Latest published ByteLauncher release: **[v0.24.0-fork.1](https://github.com/LianJordaan/ByteLauncher/releases/tag/v0.24.0-fork.1)**, based on Modrinth **v0.24.0** (optional instance sandboxing, settings autosave, library-integrity checks). Its Windows CI build passed 51 compiled Rust tests plus sandbox JVM/helper smoke checks and produced the standalone exe and both installers; it is live on the updater feed. Interactive managed-Java migration and cleanup smoke testing remains outstanding.

Add your own plugin by dropping a folder into your plugins directory (open it from **Settings → Plugins → Open plugins folder**) containing a `manifest.json` plus its referenced `.js`/`.css`:

```json
{
	"id": "my-plugin",
	"name": "My Plugin",
	"description": "What it does.",
	"version": "1.0.0",
	"author": "you",
	"js": "index.js",
	"css": "styles.css",
	"enabledByDefault": false
}
```

See **[MAINTAINING.md](MAINTAINING.md)** for how the fork is built, released, optionally updated from upstream, and how the plugin system works.

> **Unofficial.** This is a personal build and is **not affiliated with or endorsed by Modrinth (Rinth, Inc.)**. All credit for the underlying app goes to the Modrinth team. Source is kept public per the upstream [COPYING.md](COPYING.md).

---

# Modrinth Monorepo

![Issues](https://img.shields.io/github/issues-raw/Modrinth/code?color=c78aff&label=issues&style=for-the-badge)
![Pull Requests](https://img.shields.io/github/issues-pr-raw/Modrinth/code?color=c78aff&label=PRs&style=for-the-badge)
![Contributors](https://img.shields.io/github/contributors/Modrinth/code?color=c78aff&label=contributors&style=for-the-badge)
![Lines of Code](https://img.shields.io/endpoint?url=https://loctopus.creeperkatze.dev/github/modrinth/code/badge?style=flat&logoColor=white&color=c78aff&style=for-the-badge)
![Commit Activity](https://img.shields.io/github/commit-activity/m/Modrinth/code?color=c78aff&label=commits&style=for-the-badge)
![Last Commit](https://img.shields.io/github/last-commit/Modrinth/code?color=c78aff&label=last%20commit&style=for-the-badge)

## Modrinth Monorepo

Welcome to the Modrinth Monorepo, the primary codebase for the Modrinth website, app, API and documentation. It contains ![Lines of code](https://img.shields.io/endpoint?url=https://loctopus.creeperkatze.dev/github/modrinth/code/badge%3Fformat%3Dhuman&logoColor=white&color=black&label=) lines of code and has ![Contributors](https://img.shields.io/github/contributors/Modrinth/code?color=black&label=) contributors!

If you're not a developer and you've stumbled upon this repository, you can access the web interface on the [Modrinth website](https://modrinth.com) and download the latest release of the app [here](https://modrinth.com/app).

## Development

This repository contains several projects. For detailed development information, please refer to their respective guides:

| Project       | Directory              | Guide                                                     |
| ------------- | ---------------------- | --------------------------------------------------------- |
| Website       | `apps/frontend`        | [Guide](https://docs.modrinth.com/contributing/knossos/)  |
| App           | `apps/app`             | [Guide](https://docs.modrinth.com/contributing/theseus/)  |
| API           | `apps/labrinth`        | [Guide](https://docs.modrinth.com/contributing/labrinth/) |
| Documentation | `apps/docs`            | [Guide](https://docs.modrinth.com/contributing/docs/)     |

Shared libraries live in `packages/`.

## Contributing

We welcome contributions! Before submitting any contributions, please read our [contributing guidelines](https://docs.modrinth.com/contributing/getting-started/).

If you plan to fork this repository for your own purposes, please review our [copying guidelines](COPYING.md).

## Sponsors

[![CI powered by Namespace](https://namespace.so/oss/badge.svg)](https://namespace.so/github-actions/?utm_source=oss&utm_campaign=modrinth)

Thanks to [Namespace](https://namespace.so/github-actions/?utm_source=oss&utm_campaign=modrinth) for sponsoring Modrinth's CI.

## Security

If you discover a security vulnerability within our codebase, please follow our [responsible disclosure guidelines](https://modrinth.com/legal/security).

## Support

If you need help with the Modrinth web interface or app, please visit our [support page](https://support.modrinth.com). For general inquiries, you can also join our [Discord server](https://discord.modrinth.com).

## License

All packages in this repository are licensed under their respective licenses. See the [copying guidelines](COPYING.md) for details, including restrictions on Modrinth branding.
