# Hey, I'm Nicolas 👋

I build developer tools — CLI utilities, code analyzers, and libraries that solve specific problems.

**Python** · **C#** · **PHP** · **TypeScript** · **Go** · **Rust**

---

### AI & LLM Tooling

| Project                                                | What it does                                                  | Stack  |
|--------------------------------------------------------|---------------------------------------------------------------|--------|
| [repo2ctx](https://github.com/ndcorder/repo2ctx)       | Intelligently prepare your codebase as LLM context            | Python |
| [aicodeaudit](https://github.com/ndcorder/aicodeaudit) | Pre-commit hook that catches AI-generated code antipatterns   | Python |
| [mcptest](https://github.com/ndcorder/mcptest)         | Pytest plugin for testing MCP servers without an LLM          | Python |
| [smelt](https://github.com/ndcorder/smelt)             | MCP server that converts PDF/DOCX/web pages to LLM-ready text | Python |
| [gguf-peek](https://github.com/ndcorder/gguf-peek)     | Inspect GGUF model file metadata without loading the model    | Python |
| [model-scout](https://github.com/ndcorder/model-scout) | Fetch HuggingFace model info and quantization variants        | Python |

### Security & Supply Chain

| Project                                                                | What it does                                                           | Stack  |
|------------------------------------------------------------------------|------------------------------------------------------------------------|--------|
| [dephealth](https://github.com/ndcorder/dephealth)                     | Score dependency health with maintenance & security grades             | Python |
| [depwatch-python](https://github.com/ndcorder/depwatch-python)         | Monitor Python dependencies for staleness and vulnerabilities          | Python |
| [depwatch-dotnet](https://github.com/ndcorder/depwatch-dotnet)         | Monitor NuGet dependencies for staleness and vulnerabilities           | C#     |
| [actions-audit](https://github.com/ndcorder/actions-audit)             | GitHub Actions security scanner — mutable tags, CVEs, script injection | Python |
| [license-patrol](https://github.com/ndcorder/license-patrol)           | Multi-language license scanning with SBOM generation                   | Python |
| [dotnet-secrets-scan](https://github.com/ndcorder/dotnet-secrets-scan) | .NET-aware secret scanner that understands appsettings.json            | C#     |
| [jwt-probe](https://github.com/ndcorder/jwt-probe)                     | CI/CD JWT security tester — alg-none, algorithm confusion attacks      | C#     |

### .NET Analyzers & Source Generators

| Project                                                                      | What it does                                               | Stack |
|------------------------------------------------------------------------------|------------------------------------------------------------|-------|
| [EFQueryGuard](https://github.com/ndcorder/EFQueryGuard)                     | Catches EF Core performance traps at compile time          | C#    |
| [BuilderGen](https://github.com/ndcorder/BuilderGen)                         | Source generator that creates fluent builders for records  | C#    |
| [ModernDotNetAnalyzer](https://github.com/ndcorder/ModernDotNetAnalyzer)     | Analyzer for async deadlocks, mutable records, and more    | C#    |
| [FeatureFlagGen](https://github.com/ndcorder/FeatureFlagGen)                 | Source generator for strongly-typed feature flags          | C#    |
| [AppSettingsGen](https://github.com/ndcorder/AppSettingsGen)                 | Source generator for typed settings from appsettings.json  | C#    |
| [MinimalEndpoints](https://github.com/ndcorder/MinimalEndpoints)             | Source-generated endpoint discovery for Minimal APIs       | C#    |
| [dotnet-migration-check](https://github.com/ndcorder/dotnet-migration-check) | Static analysis of EF Core migrations for risky operations | C#    |
| [regexcraft](https://github.com/ndcorder/regexcraft)                         | Fluent API for building regex patterns with IntelliSense   | C#    |

### Python CLI Tools

| Project                                                      | What it does                                                | Stack  |
|--------------------------------------------------------------|-------------------------------------------------------------|--------|
| [cronlens](https://github.com/ndcorder/cronlens)             | Build, explain, validate, and lint cron expressions         | Python |
| [fileshifter](https://github.com/ndcorder/fileshifter)       | Convert between CSV, JSON, YAML, Parquet, SQLite, and Excel | Python |
| [confmerge](https://github.com/ndcorder/confmerge)           | Unified config loader — env, .env, JSON, YAML, TOML         | Python |
| [pyproject-lint](https://github.com/ndcorder/pyproject-lint) | Linter and auto-fixer for pyproject.toml                    | Python |
| [logfuse](https://github.com/ndcorder/logfuse)               | DataDog-like structured log explorer for the terminal       | Python |
| [actions-graph](https://github.com/ndcorder/actions-graph)   | Visualize GitHub Actions dependency trees                   | Python |
| [git-gossip](https://github.com/ndcorder/git-gossip)         | Catch-up summaries of repo activity since a date            | Python |
| [readme-score](https://github.com/ndcorder/readme-score)     | Grade your README quality against best practices            | Python |

### PHP Libraries

| Project                                                                    | What it does                                                    | Stack |
|----------------------------------------------------------------------------|-----------------------------------------------------------------|-------|
| [php-data-guardian](https://github.com/ndcorder/php-data-guardian)         | Attribute-driven validation for PHP 8.2+                        | PHP   |
| [php-datapack](https://github.com/ndcorder/php-datapack)                   | Framework-agnostic DTOs with hydration and serialization        | PHP   |
| [php-shield-middleware](https://github.com/ndcorder/php-shield-middleware) | Unified PSR-15 security middleware pack                         | PHP   |
| [php-pipe-utils](https://github.com/ndcorder/php-pipe-utils)               | Curried data-last utilities for the PHP 8.5 pipe operator       | PHP   |
| [php-enum-utils](https://github.com/ndcorder/php-enum-utils)               | Toolkit for PHP 8.2+ native enums — labels, collections, lookup | PHP   |
| [env-sync](https://github.com/ndcorder/env-sync)                           | Keep .env files in sync with .env.example                       | PHP   |

---

### What I'm into

- Developer tooling that fits into existing workflows — pre-commit hooks, CI pipelines, IDE analyzers
- AI/LLM infrastructure — MCP tooling, model inspection, prompt management
- Supply chain security and dependency health
- Roslyn analyzers and source generators for .NET
- Modern PHP libraries for 8.2+ and the upcoming pipe operator
