<h1 align="center">Nicolas Corder</h1>

<p align="center">
  <strong>Developer tools, AI infrastructure, and code analyzers</strong><br>
  CLI utilities, Roslyn analyzers, MCP servers, and desktop apps — mostly things I wanted to exist.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" />
</p>

<br>

## AI & LLM Tooling

> Agents, prompt management, model training, and the MCP ecosystem.

| | Project | What it does | Stack |
|---|---|---|---|
| 🧠 | [**research-agent**](https://github.com/ndcorder/research-agent) | Autonomous research paper writing toolkit with multi-agent orchestration | Python |
| 📋 | [**promptcase**](https://github.com/ndcorder/promptcase) | Desktop app for managing, versioning, and composing LLM prompt templates | Rust/Svelte |
| 🤜 | [**claude-codex-team**](https://github.com/ndcorder/claude-codex-team) | MCP server that gives Claude Code a Codex sparring partner for planning and review | TypeScript |
| 🏛️ | [**contio**](https://github.com/ndcorder/contio) | Desktop app that orchestrates multi-model LLM discussions in rounds | Rust/Svelte |
| 🔗 | [**vibes**](https://github.com/ndcorder/vibes) | Cross-tool memory sync for Claude Code, Cursor, Codex, and other AI coding tools | TypeScript |
| 👾 | [**bmolm**](https://github.com/ndcorder/bmolm) | A ~9M parameter LLM trained from scratch that talks like BMO | Python |
| 🐕 | [**claude-buddy**](https://github.com/ndcorder/claude-buddy) | MCP server that restores the `/buddy` terminal pet companion for Claude Code | TypeScript |
| 🧪 | [**mcptest**](https://github.com/ndcorder/mcptest) | Pytest plugin for testing MCP servers without an LLM | Python |
| 📑 | [**smelt**](https://github.com/ndcorder/smelt) | MCP server that converts PDF/DOCX/web pages to LLM-ready text | Python |
| 🧩 | [**psychemark**](https://github.com/ndcorder/psychemark) | Profile LLM personalities by scoring responses across bipolar personality axes | Python |

## Developer Experience

> Visualization, debugging, and tools that make the terminal nicer.

| | Project | What it does | Stack |
|---|---|---|---|
| 🗺️ | [**git-repo-heatmap**](https://github.com/ndcorder/git-repo-heatmap) | Visualize code churn in any git repository as an interactive treemap | Python |
| 🚂 | [**regex-railroad**](https://github.com/ndcorder/regex-railroad) | Interactive railroad diagrams, plain English explanations, and NFA debugger for regex | TypeScript |
| 🔥 | [**fireclaw**](https://github.com/ndcorder/fireclaw) | Browser extension for one-click web scraping via Firecrawl | TypeScript |
| 🚢 | [**portmap**](https://github.com/ndcorder/portmap) | Terminal UI for viewing everything running on your local ports | Python |

## Security & Supply Chain

> Dependency health, secret scanning, and CI pipeline hardening.

| | Project | What it does | Stack |
|---|---|---|---|
| 🏥 | [**dephealth**](https://github.com/ndcorder/dephealth) | Score dependency health with maintenance & security grades | Python |
| 🔍 | [**actions-audit**](https://github.com/ndcorder/actions-audit) | GitHub Actions security scanner — mutable tags, CVEs, script injection | Python |

<br>

## Everything Else

<details>
<summary><strong>More AI & LLM tools</strong></summary>
<br>

| Project | What it does | Stack |
|---|---|---|
| [repo2ctx](https://github.com/ndcorder/repo2ctx) | Intelligently prepare your codebase as LLM context | Python |
| [aicodeaudit](https://github.com/ndcorder/aicodeaudit) | Pre-commit hook that catches AI-generated code antipatterns | Python |
| [gguf-peek](https://github.com/ndcorder/gguf-peek) | Inspect GGUF model file metadata without loading the model | Python |
| [model-scout](https://github.com/ndcorder/model-scout) | Fetch HuggingFace model info and quantization variants | Python |

</details>

<details>
<summary><strong>Security & supply chain</strong></summary>
<br>

| Project | What it does | Stack |
|---|---|---|
| [depwatch-python](https://github.com/ndcorder/depwatch-python) | Monitor Python dependencies for staleness and vulnerabilities | Python |
| [depwatch-dotnet](https://github.com/ndcorder/depwatch-dotnet) | Monitor NuGet dependencies for staleness and vulnerabilities | C# |
| [license-patrol](https://github.com/ndcorder/license-patrol) | Multi-language license scanning with SBOM generation | Python |
| [dotnet-secrets-scan](https://github.com/ndcorder/dotnet-secrets-scan) | .NET-aware secret scanner that understands appsettings.json | C# |
| [jwt-probe](https://github.com/ndcorder/jwt-probe) | CI/CD JWT security tester — alg-none, algorithm confusion attacks | C# |

</details>

<details>
<summary><strong>.NET analyzers & source generators</strong></summary>
<br>

| Project | What it does | Stack |
|---|---|---|
| [EFQueryGuard](https://github.com/ndcorder/EFQueryGuard) | Catches EF Core performance traps at compile time | C# |
| [BuilderGen](https://github.com/ndcorder/BuilderGen) | Source generator that creates fluent builders for records | C# |
| [ModernDotNetAnalyzer](https://github.com/ndcorder/ModernDotNetAnalyzer) | Analyzer for async deadlocks, mutable records, and more | C# |
| [FeatureFlagGen](https://github.com/ndcorder/FeatureFlagGen) | Source generator for strongly-typed feature flags | C# |
| [AppSettingsGen](https://github.com/ndcorder/AppSettingsGen) | Source generator for typed settings from appsettings.json | C# |
| [MinimalEndpoints](https://github.com/ndcorder/MinimalEndpoints) | Source-generated endpoint discovery for Minimal APIs | C# |
| [dotnet-migration-check](https://github.com/ndcorder/dotnet-migration-check) | Static analysis of EF Core migrations for risky operations | C# |
| [regexcraft](https://github.com/ndcorder/regexcraft) | Fluent API for building regex patterns with IntelliSense | C# |

</details>

<details>
<summary><strong>Python CLI tools</strong></summary>
<br>

| Project | What it does | Stack |
|---|---|---|
| [cronlens](https://github.com/ndcorder/cronlens) | Build, explain, validate, and lint cron expressions | Python |
| [fileshifter](https://github.com/ndcorder/fileshifter) | Convert between CSV, JSON, YAML, Parquet, SQLite, and Excel | Python |
| [confmerge](https://github.com/ndcorder/confmerge) | Unified config loader — env, .env, JSON, YAML, TOML | Python |
| [pyproject-lint](https://github.com/ndcorder/pyproject-lint) | Linter and auto-fixer for pyproject.toml | Python |
| [logfuse](https://github.com/ndcorder/logfuse) | DataDog-like structured log explorer for the terminal | Python |
| [actions-graph](https://github.com/ndcorder/actions-graph) | Visualize GitHub Actions dependency trees | Python |
| [git-gossip](https://github.com/ndcorder/git-gossip) | Catch-up summaries of repo activity since a date | Python |
| [readme-score](https://github.com/ndcorder/readme-score) | Grade your README quality against best practices | Python |

</details>

<details>
<summary><strong>PHP libraries</strong></summary>
<br>

| Project | What it does | Stack |
|---|---|---|
| [php-data-guardian](https://github.com/ndcorder/php-data-guardian) | Attribute-driven validation for PHP 8.2+ | PHP |
| [php-datapack](https://github.com/ndcorder/php-datapack) | Framework-agnostic DTOs with hydration and serialization | PHP |
| [php-shield-middleware](https://github.com/ndcorder/php-shield-middleware) | Unified PSR-15 security middleware pack | PHP |
| [php-pipe-utils](https://github.com/ndcorder/php-pipe-utils) | Curried data-last utilities for the PHP 8.5 pipe operator | PHP |
| [php-enum-utils](https://github.com/ndcorder/php-enum-utils) | Toolkit for PHP 8.2+ native enums — labels, collections, lookup | PHP |
| [env-sync](https://github.com/ndcorder/env-sync) | Keep .env files in sync with .env.example | PHP |

</details>

<br>

---

<p align="center">
  <em>Most of these started as "I wish this existed" moments. If something here is useful to you, that's the best outcome.</em>
</p>
