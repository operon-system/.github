<div align="center">
  <img src="https://raw.githubusercontent.com/operon-system/.github/main/assets/logo.svg" alt="Operon Logo" width="88" height="92" />
  <h1>Operon</h1>
  <p><strong>Local-first automation runtime &amp; antidetect browser console</strong></p>
  <p>
    <a href="https://operon.tuquet.com">Website</a> ·
    <a href="https://github.com/operon-system/operon">Umbrella</a> ·
    <a href="https://github.com/operon-system/core">Core (Rust)</a> ·
    <a href="https://github.com/operon-system/console">Console (Vue / Tauri)</a>
  </p>
</div>

---

## Architecture

Operon separates device-local execution from cloud orchestration across two decoupled planes:

1. **Device-Local Execution Plane (`core`):** Rust workspace (`cli`, `daemon`, `browser`) providing the `opn` CLI, local daemon API (`:8765`), SQLite runtime, antidetect Chromium driver management, and MCP stdio server.
2. **Workstation Console (`console`):** Vue 3, TypeScript, Shadcn UI, TanStack Query, and Tauri v2 micro-app `host shell` connected via `@operon/kernel`.
3. **Cloud Control & Sync (`id`, `storage`):** Supabase PostgreSQL (`workspace` RLS, Vault KEK/DEK, `SKIP LOCKED` job leases), IAM/Entitlements, and Cloudflare Pages + D1 + R2 + WebDAV profile storage.

## Repositories

| Repository | Stack | Role |
| :--- | :--- | :--- |
| [**operon**](https://github.com/operon-system/operon) | Submodules, Docs, CI/CD | Umbrella workspace, architecture specs (`CONSTRAINTS.md`, `GLOSSARY.json`, ADRs), and release automation |
| [**core**](https://github.com/operon-system/core) | Rust (Axum, Tokio, SQLite, CDP) | Local daemon (`opn`), single-instance arbitration, browser profile sandboxing, and MCP server |
| [**console**](https://github.com/operon-system/console) | TypeScript, Vue 3, Tauri v2 | Micro-app workstation shell (`@operon/kernel`) and cross-platform desktop app |
| [**id**](https://github.com/operon-system/id) | Supabase, PLpgSQL | Centralized identity, authentication, and workspace entitlements |
| [**storage**](https://github.com/operon-system/storage) | Cloudflare Workers, D1, R2, WebDAV | Multi-workspace encrypted profile & media synchronization hub |