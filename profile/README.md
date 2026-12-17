<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fallow-rs/fallow/main/assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fallow-rs/fallow/main/assets/logo.svg">
    <img src="https://raw.githubusercontent.com/fallow-rs/fallow/main/assets/logo.svg" alt="fallow" width="290">
  </picture>
</p>

<p align="center">
  <strong>Keep TypeScript, JavaScript, and Rust codebases clean without reading every line.</strong><br>
  One command catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and tests that miss bugs.
</p>

<p align="center">
  <a href="https://fallow.tools/docs/"><img src="https://img.shields.io/badge/docs-fallow.tools%2Fdocs-blue.svg" alt="Documentation"></a>
  <a href="https://fallow.tools"><img src="https://img.shields.io/badge/site-fallow.tools-orange.svg" alt="Website"></a>
  <a href="https://npmx.dev/package/fallow"><img src="https://img.shields.io/npm/v/fallow.svg" alt="npm"></a>
  <a href="https://crates.io/crates/fallow-cli"><img src="https://img.shields.io/crates/v/fallow-cli.svg" alt="crates.io"></a>
</p>

---

fallow keeps fast-moving repositories clean and mergeable for both humans and coding agents:

- **Pull request gates (`fallow audit`)** block only new issues introduced by a branch, so teams can adopt fallow on legacy codebases on day one.
- **Dead code and auto-fix (`fallow dead-code`, `fallow fix`)** find and safely remove unused files, exports, types, members, and dependencies.
- **Duplication (`fallow dupes`, `fallow similar-code`)** catches duplicated code across JS, TS, CSS, Vue, Svelte, and Astro, plus opt-in detection of functions with the same intent.
- **Architecture rules (`fallow guard`, `fallow architecture`)** show applicable boundary and policy rules before editing, then catch import cycles and boundary violations after.
- **Complexity and styling (`fallow health`)** flag complexity hotspots, git churn, refactoring targets, styling drift, and a 0 to 100 health score.
- **Mutation testing (`fallow mutation`)** finds code changes that pass your test suite undetected.

Analysis finishes in seconds without `tsc`, needs no config for over 150 frameworks, and outputs deterministic typed JSON for CI, editors, and coding agents.

```bash
npx fallow            # dead code, duplication, and health in one run
npx fallow audit      # gate only the findings that a pull request introduces
npx fallow guard      # architecture rules that apply before editing
```

## Repositories

| Repository | What it is |
|---|---|
| [fallow](https://github.com/fallow-rs/fallow) | The CLI, GitHub Action, GitLab template, LSP and MCP servers, and VS Code extension for TypeScript and JavaScript |
| [cargo-fallow](https://github.com/fallow-rs/cargo-fallow) | Unused dependencies, visibility leaks, duplication, boundaries, complexity, and mutation testing for Rust workspaces |
| [docs](https://github.com/fallow-rs/docs) | The source of [fallow.tools/docs](https://fallow.tools/docs/) |
| [fallow-skills](https://github.com/fallow-rs/fallow-skills) | Agent skills and plugins for Claude Code, Codex, Grok Build (formerly Cursor), and other coding agents |
| [srcmap](https://github.com/fallow-rs/srcmap) | A source map SDK for Rust tooling (ECMA-426) |
| [oxc-coverage](https://github.com/fallow-rs/oxc-coverage) | Faster Istanbul-compatible coverage instrumentation on the Oxc AST |
| [fallow-verdict](https://github.com/fallow-rs/fallow-verdict) | Structured triage for fallow security candidates using Jev |
| [fallow-cov-protocol](https://github.com/fallow-rs/fallow-cov-protocol) | The JSON contract between the CLI and the production-coverage sidecar |
| [fallow-demo](https://github.com/fallow-rs/fallow-demo) | The demo project used in the fallow tutorials |

Everything above is MIT licensed. Production runtime coverage is an optional paid add-on, Fallow Cloud.

## Contributing and support

Issues and pull requests are welcome in every repository. Start with the [fallow issue tracker](https://github.com/fallow-rs/fallow/issues) or [discussions](https://github.com/fallow-rs/fallow/discussions). To support the open-source work, see [GitHub Sponsors](https://github.com/sponsors/fallow-rs).
