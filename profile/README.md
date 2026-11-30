<div align="center">
  <img src="https://raw.githubusercontent.com/operon-system/.github/main/assets/logo.svg" alt="Operon Logo" width="88" height="92" />
  <h1>Operon</h1>
  <p><strong>Local-first automation runtime &amp; antidetect browser console</strong></p>
  <p>
    <a href="https://operon.tuquet.com">Website</a> ·
    <a href="https://github.com/operon-system/operon">Runtime &amp; Cloud</a> ·
    <a href="https://github.com/operon-system/console">Console (Vue / Tauri)</a> ·
    <a href="https://github.com/operon-system/storage">Profile Storage</a>
  </p>
</div>

---

## Architecture

Operon separates device-local execution from cloud orchestration across two decoupled planes:

1. **Device-Local Execution (`operon`):** Rust workspace (`cli`, `daemon`, `browser`) providing the `opn` CLI, local daemon API (`:8765`), SQLite runtime, antidetect Chromium driver management, and MCP stdio server.
2. **Cloud Control Plane (`operon/supabase`):** Supabase PostgreSQL (`workspace` RLS, Identity, Licensing, Vault KEK/DEK encryption, `SKIP LOCKED` job leases).
3. **Workstation Console (`console`):** Vue 3, TypeScript, Shadcn UI, TanStack Query, and Tauri v2 micro-app `host shell` connected via `@operon/kernel`.
4. **Profile Sync (`storage`):** Cloudflare Pages + D1 + R2 + WebDAV storage for encrypted browser profiles and media.

## Repositories

| Repository | Stack | Role |
| :--- | :--- | :--- |
| [**operon**](https://github.com/operon-system/operon) | Rust (Axum, Tokio, SQLite, CDP), Supabase | Core daemon (`opn`), browser sandbox, MCP server, Supabase control plane, and specs |
| [**console**](https://github.com/operon-system/console) | TypeScript, Vue 3, Tauri v2 | Micro-app workstation host shell (`@operon/kernel`) and cross-platform desktop app |
| [**storage**](https://github.com/operon-system/storage) | Cloudflare Workers, D1, R2, WebDAV | Multi-workspace encrypted browser profile &amp; media synchronization hub |