<div align="center">

# Easy Browser Extension Starter

**A production-capable React and TypeScript foundation for cross-browser extensions.**

[![Use this template](https://img.shields.io/badge/use%20this%20template-2EA44F?logo=github&logoColor=white)](https://github.com/FonijBuild/easy-browser-extension-starter/generate)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
![Status: Foundation](https://img.shields.io/badge/status-foundation-F59E0B)
![Extension.js](https://img.shields.io/badge/Extension.js-0971FE) ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Cross-browser](https://img.shields.io/badge/cross--browser-Chrome%20%7C%20Edge%20%7C%20Firefox-2EA44F)

[Documentation](https://github.com/FonijBuild/fonij-docs) · [Discussions](https://github.com/orgs/FonijBuild/discussions) · [Issues](https://github.com/FonijBuild/easy-browser-extension-starter/issues)

</div>

> “What do we build for, if not to lessen each other’s hardship?”

> [!IMPORTANT]
> This repository is currently in the **foundation stage**. Do not treat it as production-ready until the first stable release.

## Best for

- Popup, options, side-panel, and new-tab extensions
- Content-script page enhancements
- Productivity and AI assistant extensions
- Chrome, Edge, and Firefox releases from one codebase

**Not for:** Ordinary websites or products that do not need browser-extension APIs.

## Baseline

- Extension.js, React, and TypeScript
- Background, content, popup, options, and shared boundaries
- Permission-minimization and secure messaging conventions
- Browser-specific development and production packaging
- Testing, CI, agent rules, specs, and release guidance

## Quick start

Preferred:

```bash
fonij create my-product
```

Direct template use:

```bash
gh repo create my-product --template FonijBuild/easy-browser-extension-starter --private --clone
cd my-product
cp .env.example .env.local
pnpm install
pnpm dev
```

## Project contract

- `.fonij/starter.json` describes this foundation to Fonij.
- `AGENTS.md` defines repository rules for AI coding agents.
- `specs/` contains implementation-ready feature specifications.
- `docs/` contains architecture and repository-specific guidance.
- Keep quality checks green before merging changes.

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before contributing. Security issues must follow [`SECURITY.md`](SECURITY.md).
