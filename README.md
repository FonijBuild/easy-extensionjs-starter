<div align="center">

# Easy Extension.js Starter

**A production-capable React and TypeScript foundation for cross-browser extensions.**

[![Use this template](https://img.shields.io/badge/use%20this%20template-2EA44F?logo=github&logoColor=white)](https://github.com/FonijBuild/easy-extensionjs-starter/generate)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

![Extension.js](https://img.shields.io/badge/Extension.js-0971FE) ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Cross-browser](https://img.shields.io/badge/cross--browser-Chrome%20%7C%20Edge%20%7C%20Firefox-2EA44F)

[Contribute](https://github.com/FonijBuild/.github/blob/main/CONTRIBUTING.md) · [Discussions](https://github.com/orgs/FonijBuild/discussions) · [Issues](https://github.com/FonijBuild/easy-extensionjs-starter/issues)

</div>

> “What do we build for, if not to lessen each other’s hardship?”

## Best for

- Popup, options, side-panel, and new-tab extensions
- Content-script page enhancements
- Productivity and AI assistant extensions
- Chrome, Edge, and Firefox releases from one codebase

**Not for:** Ordinary websites or products that do not need browser-extension APIs.

## Features

- Extension.js, React, and TypeScript
- Background, content, popup, options, and shared boundaries
- Permission-minimization and secure messaging conventions
- Browser-specific development and production packaging
- Testing, CI, agent rules, specs, and release guidance

## Quick start

**Using Fonij CLI (recommended):**

```bash
npx @fonijbuild/cli create my-browser-extension
```

**Using GitHub CLI:**

```bash
gh repo create my-browser-extension \
  --template FonijBuild/easy-extensionjs-starter \
  --private --clone

cd my-browser-extension
cp .env.example .env.local
pnpm install
pnpm dev
```
