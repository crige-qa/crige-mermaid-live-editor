# Mermaid Live Editor for Crige

Write diagrams as text and see them drawn as you type: flowcharts, sequence diagrams, class and state diagrams, Gantt charts, mind maps and more. Export to SVG or PNG, or copy a link that holds the whole diagram. Everything runs in your browser; nothing is stored on a server.

This repository is the built, static website of **Mermaid Live Editor**, packaged to run as a Crige App (Cloudflare Workers static assets).

- Upstream: https://github.com/mermaid-js/mermaid-live-editor
- Built from upstream commit: fbdf292e9eea474133a1c0969a54c3221a3651aa (develop, 2026-12-16)
- Licence: MIT (see LICENSE). Copyright belongs to the upstream authors (Knut Sveidqvist and contributors).

## What changed from upstream

- Built with the upstream's default settings (`pnpm build`): analytics are off (no MERMAID_ANALYTICS_URL), Mermaid Chart links are off, and no external renderer (Kroki or mermaid.ink) is set.
- The files at the repository root are the build output (`docs/`), plus this README, LICENSE and wrangler.jsonc. Source maps are not deployed.
- No code changes. The bundle is about 36 MB in about 490 files, so it uses Crige's larger static-assets allowance.
