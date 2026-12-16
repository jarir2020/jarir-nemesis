# Nemesis Framework (`v7.2.0`)

[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/php-%3E%3D%208.2-777bb4.svg)](https://php.net)

A modular PHP `8.2+` web and API framework built around a self-contained MVC/ORM core (`src/`) paired with standard ecosystem adapters (`PHPMailer`, `Flysystem` / `AWS S3`, `swagger-php`). Designed for multi-module SaaS applications, strict plugin sandboxing, and lightweight CLI workflows without heavy framework bootstrapping.

## Architecture & Engineering Decisions

- **Sandboxed Plugin Lifecycle (`src/Reactor`, `src/Interceptors`, `src/Security`):** Plugins run with explicit permission checks and isolated `open_basedir`/session paths so extensions cannot mutate host request-wide state.
- **Routing & Middleware Pipeline (`src/Router`, `src/Middleware`, `src/Attributes`):** Supports PHP attributes (`#[Route]`), named route groups, route caching, fallback handlers, and IP allow/block filtering.
- **Fluent Database & ORM Layer (`src/Database`):** ActiveRecord models, relationship loaders (`hasOne`, `hasMany`, `belongsTo`), query builder column projections, and versioned schema migrations.
- **SaaS Primitives Built In (`src/Tenancy`, `src/Queue`, `src/Auth`):** Multi-tenancy scaffolding, RBAC policies (`Gate`), CSRF/HMAC/JWT utilities, typed form requests, composable mailables, and database-backed queues.
- **Tree-Shaking & Developer Tooling (`bin/nemesis`):** Includes `vendor:compress` to detect and prune provably unused vendor classes (with dry-run and archive/restore safety), Swagger doc generation, and an opt-in `packages/nemesis-ui` layer.

## Module Overview

- **Core HTTP & DI:** `Core`, `Http`, `Router`, `Middleware`, `Interceptors`, `Attributes`, `Exceptions`
- **Data & Commerce:** `Database`, `Cache`, `Search`, `Media`, `Cart`, `Catalog`, `Orders`, `Payment`, `Inventory`
- **Security & Auth:** `Auth`, `Security`, `Activity`, `Telemetry`
- **DX & Presentation:** `Console`, `View`, `Documentation`, `Scaffolder`, `Testing`, `Helpers`, `I18n`

Backed by `105` PHP test files under [`tests/`](tests/). See [`CHANGELOG.md`](CHANGELOG.md) for version history (`v7.1.x -> v7.2.0`).

## Quick Start

```bash
composer create-project jarir/nemesis-framework my-project
cd my-project
php nemesis serve
```

> **Note:** An isolated `examples/` gallery (`examples:list`) contains copy-only MVC, API, module, and plugin references and is not autoloaded into runtime paths.

## Documentation

### Getting Started
- [Installation Guide](docs/INSTALLATION.md) — Environment and server setup
- [Directory Structure](docs/STRUCTURE.md) — Application layout
- [CLI Commands](docs/CLI_COMMANDS.md) — `bin/nemesis`, `vendor:compress`, and generators

### Architecture & Data
- [Routing](docs/ROUTING.md) & [Middleware](docs/MIDDLEWARE.md)
- [Dependency Injection](docs/DEPENDENCY_INJECTION.md) & [Modules](docs/MODULES.md)
- [Plugin System](docs/PLUGINS.md) & [Plugin Audit](docs/PLUGIN_AUDIT.md)
- [Models](docs/MODELS.md), [Relationships](docs/RELATIONSHIPS.md), and [Migrations](docs/MIGRATIONS.md)

### Security
- [Authentication](docs/AUTHENTICATION.md) & [Authorization (RBAC)](docs/AUTHORIZATION.md)

## License

Licensed under the [MIT License](LICENSE).
