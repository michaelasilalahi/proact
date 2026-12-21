# ProAct

Aplikasi meeting desktop dengan asisten AI terintegrasi secara *real-time* yang dibangun menggunakan arsitektur **Modular Monolith Monorepo** berbasis Rust, Tauri v2, Svelte 5 / SvelteKit 3, TypeScript, PostgreSQL (`pgvector`), dan Redis.

## Tujuan Proyek

1. Merancang aplikasi meeting desktop dengan asisten AI yang terintegrasi secara *real-time*.
2. Mengimplementasikan transkripsi dan perangkuman percakapan meeting secara otomatis.
3. Mengembangkan kemampuan asisten untuk memahami konteks percakapan dan konten layar yang dibagikan.
4. Mengembangkan fitur deteksi pertanyaan atau masalah dalam meeting, lalu memberikan jawaban atau solusi secara langsung.

## Tech Stack Utama

| Lapisan | Teknologi | Peran |
| :--- | :--- | :--- |
| **Desktop Shell** | Tauri v2 (`@tauri-apps/api` v2) | Runtime desktop lintas OS, multi-window (*main* & *overlay*), izin keamanan (*capabilities*) |
| **Frontend UI** | Svelte 5, SvelteKit 3 (SPA), TypeScript | Antarmuka pengguna yang ringan dan reaktif untuk transkrip *live* & kartu saran AI |
| **Backend Server** | Rust, Tokio, Axum (`0.8.9`), `tower-http` | API Gateway REST, WebSocket/SSE *real-time*, autentikasi, orkestrasi AI |
| **Database & Vektor** | PostgreSQL, `sqlx` (`0.9.1`), `pgvector` (`0.4`) | Penyimpanan persisten ACID, *multi-tenancy* (RLS), pencarian semantik/RAG |
| **Cache & Antrean** | Redis (`1.8`) | Cache sesi aktif, *rate limiter*, *Pub/Sub* lintas replica, dan antrean *Redis Streams* |
| **Monorepo Tooling** | Cargo Workspace, pnpm Workspaces, Turborepo, `just` | Manajemen dependensi tunggal, build ter-cache, dan orkestrasi lintas bahasa |

---

## Struktur Direktori (Target Arsitektur Enterprise)

> **Catatan status repositori:** Pada tahap awal (MVP), aplikasi desktop berada di `proact/` (berisi `src/` dan `src-tauri/`) dan backend berada di `server/` di bawah satu Cargo Workspace root. Struktur di bawah merupakan cetak biru target *enterprise* saat modul berkembang bertahap.

```text
proact/
├── .github/        # CI/CD workflows & tata kelola repo
├── apps/           # Aplikasi deployable (desktop, server, worker, web-admin)
├── crates/         # Library Rust internal bersama
├── packages/       # Paket TypeScript / Svelte 5 bersama
├── database/       # Migrasi & seed PostgreSQL
├── .sqlx/          # Cache metadata query compile-time SQLx
├── infra/          # Docker Compose, Dockerfile, Helm, & observability
├── docs/           # ADR, diagram arsitektur, & runbooks
└── scripts/        # Skrip otomasi
```

<details>
<summary><b>Lihat struktur direktori lengkap (klik untuk membuka)</b></summary>

```text
proact/
├── .github/
│   ├── CODEOWNERS
│   ├── dependabot.yml / renovate.json
│   └── workflows/
│       ├── ci-rust.yml
│       ├── ci-frontend.yml
│       ├── ci-migrations.yml
│       ├── release-server.yml
│       └── release-desktop.yml
│
├── apps/
│   ├── desktop/                             # Paket TS: @proact/desktop (eks proact/proact/)
│   │   ├── package.json
│   │   ├── vite.config.ts                   # Saat ini: vite.config.js
│   │   ├── tsconfig.json
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   │   ├── +layout.ts
│   │   │   │   ├── (main)/
│   │   │   │   └── (overlay)/
│   │   │   └── lib/
│   │   │       ├── features/                # meeting/, transcript/, assistant/, screen/
│   │   │       └── stores/
│   │   └── src-tauri/                       # Crate Rust: proact-desktop
│   │       ├── Cargo.toml
│   │       ├── build.rs
│   │       ├── tauri.conf.json
│   │       ├── capabilities/
│   │       │   ├── main.json
│   │       │   └── overlay.json
│   │       ├── icons/
│   │       └── src/
│   │           ├── main.rs
│   │           ├── lib.rs
│   │           ├── commands/
│   │           ├── events.rs
│   │           └── state.rs
│   │
│   ├── server/                              # Crate Rust: proact-server (eks proact/server/)
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── main.rs
│   │       ├── router.rs
│   │       ├── handlers/
│   │       └── extractors/
│   │
│   ├── worker/                              # Crate Rust: proact-worker
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── main.rs
│   │       └── jobs/                        # summarize_meeting, embed_chunks, detect_action_items, cleanup
│   │
│   └── web-admin/                           # Paket TS (opsional): @proact/web-admin
│       ├── package.json
│       └── src/
│
├── crates/                                  # Library Rust internal bersama (tanpa binary mandiri)
│   ├── core-domain/                         # Crate: proact-core
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── meeting.rs
│   │       ├── assistant.rs
│   │       ├── ports/
│   │       └── error.rs
│   ├── shared-config/                       # Crate: proact-config
│   ├── shared-telemetry/                    # Crate: proact-telemetry
│   ├── shared-proto/                        # Crate: proact-proto
│   ├── infra-postgres/                      # Crate: proact-postgres
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── pool.rs
│   │       ├── repositories/                # meeting_repo.rs, transcript_repo.rs, vector_repo.rs
│   │       └── row_mappers.rs
│   ├── infra-redis/                         # Crate: proact-redis
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── client.rs
│   │       ├── cache.rs
│   │       ├── pubsub.rs
│   │       ├── streams.rs
│   │       └── rate_limit.rs
│   ├── media-capture/                       # Crate: proact-capture
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── audio/
│   │       ├── screen/
│   │       └── vad/
│   └── ai-engine/                           # Crate: proact-ai
│       ├── Cargo.toml
│       └── src/
│           ├── stt/
│           ├── multimodal/
│           ├── detection/
│           ├── rag/
│           └── prompts/
│
├── packages/                                # Library TS/Svelte internal bersama
│   ├── bindings/                            # @proact/bindings
│   │   ├── package.json
│   │   └── src/
│   │       ├── tauri.ts
│   │       └── api.ts
│   ├── ui/                                  # @proact/ui
│   ├── api-client/                          # @proact/api-client
│   └── config-ts/                           # @proact/config-ts
│
├── database/
│   ├── migrations/
│   │   ├── 202612210001_init_extensions.sql
│   │   ├── 202612210002_tenants_and_users.sql
│   │   ├── 202612210003_meetings_transcripts.sql
│   │   └── 202612210004_embeddings_hnsw.sql
│   └── seeds/
│
├── .sqlx/
│
├── infra/
│   ├── compose/
│   │   └── compose.dev.yaml
│   ├── docker/
│   │   ├── server.Dockerfile
│   │   └── worker.Dockerfile
│   ├── helm/
│   └── observability/
│
├── docs/
│   ├── adr/
│   ├── architecture/
│   └── runbooks/
│
├── scripts/
├── target/                                  # Output kompilasi Cargo (masuk .gitignore)
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── deny.toml
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── package.json
├── turbo.json
├── Justfile
├── .env.example
├── .gitignore
└── README.md
```

</details>
proact/
├── .github/
│   ├── CODEOWNERS
│   ├── dependabot.yml / renovate.json
│   └── workflows/
│       ├── ci-rust.yml
│       ├── ci-frontend.yml
│       ├── ci-migrations.yml
│       ├── release-server.yml
│       └── release-desktop.yml
│
├── apps/
│   ├── desktop/                             # Paket TS: @proact/desktop (eks proact/proact/)
│   │   ├── package.json
│   │   ├── vite.config.ts                   # Saat ini: vite.config.js
│   │   ├── tsconfig.json
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   │   ├── +layout.ts
│   │   │   │   ├── (main)/
│   │   │   │   └── (overlay)/
│   │   │   └── lib/
│   │   │       ├── features/                # meeting/, transcript/, assistant/, screen/
│   │   │       └── stores/
│   │   └── src-tauri/                       # Crate Rust: proact-desktop
│   │       ├── Cargo.toml
│   │       ├── build.rs
│   │       ├── tauri.conf.json
│   │       ├── capabilities/
│   │       │   ├── main.json
│   │       │   └── overlay.json
│   │       ├── icons/
│   │       └── src/
│   │           ├── main.rs
│   │           ├── lib.rs
│   │           ├── commands/
│   │           ├── events.rs
│   │           └── state.rs
│   │
│   ├── server/                              # Crate Rust: proact-server (eks proact/server/)
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── main.rs
│   │       ├── router.rs
│   │       ├── handlers/
│   │       └── extractors/
│   │
│   ├── worker/                              # Crate Rust: proact-worker
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── main.rs
│   │       └── jobs/                        # summarize_meeting, embed_chunks, detect_action_items, cleanup
│   │
│   └── web-admin/                           # Paket TS (opsional): @proact/web-admin
│       ├── package.json
│       └── src/
│
├── crates/                                  # Library Rust internal bersama (tanpa binary mandiri)
│   ├── core-domain/                         # Crate: proact-core
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── meeting.rs
│   │       ├── assistant.rs
│   │       ├── ports/
│   │       └── error.rs
│   ├── shared-config/                       # Crate: proact-config
│   ├── shared-telemetry/                    # Crate: proact-telemetry
│   ├── shared-proto/                        # Crate: proact-proto
│   ├── infra-postgres/                      # Crate: proact-postgres
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── pool.rs
│   │       ├── repositories/                # meeting_repo.rs, transcript_repo.rs, vector_repo.rs
│   │       └── row_mappers.rs
│   ├── infra-redis/                         # Crate: proact-redis
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── client.rs
│   │       ├── cache.rs
│   │       ├── pubsub.rs
│   │       ├── streams.rs
│   │       └── rate_limit.rs
│   ├── media-capture/                       # Crate: proact-capture
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── audio/
│   │       ├── screen/
│   │       └── vad/
│   └── ai-engine/                           # Crate: proact-ai
│       ├── Cargo.toml
│       └── src/
│           ├── stt/
│           ├── multimodal/
│           ├── detection/
│           ├── rag/
│           └── prompts/
│
├── packages/                                # Library TS/Svelte internal bersama
│   ├── bindings/                            # @proact/bindings
│   │   ├── package.json
│   │   └── src/
│   │       ├── tauri.ts
│   │       └── api.ts
│   ├── ui/                                  # @proact/ui
│   ├── api-client/                          # @proact/api-client
│   └── config-ts/                           # @proact/config-ts
│
├── database/
│   ├── migrations/
│   │   ├── 202612210001_init_extensions.sql
│   │   ├── 202612210002_tenants_and_users.sql
│   │   ├── 202612210003_meetings_transcripts.sql
│   │   └── 202612210004_embeddings_hnsw.sql
│   └── seeds/
│
├── .sqlx/
│
├── infra/
│   ├── compose/
│   │   └── compose.dev.yaml
│   ├── docker/
│   │   ├── server.Dockerfile
│   │   └── worker.Dockerfile
│   ├── helm/
│   └── observability/
│
├── docs/
│   ├── adr/
│   ├── architecture/
│   └── runbooks/
│
├── scripts/
├── target/                                  # Output kompilasi Cargo (masuk .gitignore)
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── deny.toml
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── package.json
├── turbo.json
├── Justfile
├── .env.example
├── .gitignore
└── README.md
```

---

## Penjelasan Direktori & File

### 1. `.github/` — CI/CD & Tata Kelola Repositori

| Path | Deskripsi |
| :--- | :--- |
| `CODEOWNERS` | Menetapkan reviewer wajib per domain (`core`, `desktop`, `ai`, `infra`). |
| `dependabot.yml` / `renovate.json` | Otomasi PR pembaruan dependensi dan patch keamanan Cargo & pnpm (pilih salah satu). |
| `workflows/ci-rust.yml` | Validasi `cargo fmt`, `clippy`, `nextest`, mode offline `sqlx`, dan `cargo-deny`. |
| `workflows/ci-frontend.yml` | Validasi `svelte-check`, `eslint`, `vitest`, dan build Turborepo. |
| `workflows/ci-migrations.yml` | Pengujian migrasi SQL *up/down* pada instance PostgreSQL sementara. |
| `workflows/release-server.yml` | Build image Docker *multi-stage* untuk `proact-server` dan `proact-worker` ke registry. |
| `workflows/release-desktop.yml` | *Matrix build* Windows/macOS/Linux + penandatanganan *auto-updater* Tauri. |

### 2. `apps/` — Aplikasi *Deployable*

Antar folder di dalam `apps/` **tidak boleh saling mengimpor kode secara langsung**; seluruh logika bersama ditempatkan di `crates/` atau `packages/`.

#### `apps/desktop/` (`@proact/desktop`)

| Path | Deskripsi |
| :--- | :--- |
| `package.json` | Dependensi & skrip frontend (`dev`, `build`, `check`, `tauri`). |
| `vite.config.ts` | Konfigurasi Vite + SvelteKit 3 SPA (`@sveltejs/adapter-static`) & abaikan folder `src-tauri/`. |
| `tsconfig.json` | Konfigurasi TypeScript yang mewarisi `$app/tsconfig`. |
| `src/routes/+layout.ts` | Mematikan SSR (`export const ssr = false;`) agar kompatibel dengan WebView Tauri. |
| `src/routes/(main)/` | Jendela utama: daftar rapat, transkrip penuh, ringkasan, dan pengaturan. |
| `src/routes/(overlay)/` | Jendela *floating overlay*: deteksi Q&A *real-time* dan kartu saran AI. |
| `src/lib/features/` | *Vertical slice* fitur: `meeting/`, `transcript/`, `assistant/`, dan `screen/`. |
| `src/lib/stores/` | State global reaktif berbasis Svelte 5 *runes* (`*.svelte.ts`). |
| `src-tauri/Cargo.toml` | Manifest Rust untuk shell desktop (`proact-desktop`). |
| `src-tauri/build.rs` | Skrip *pre-build* metadata dan izin Tauri. |
| `src-tauri/tauri.conf.json` | Identitas aplikasi, `frontendDist`, konfigurasi multi-window, dan *updater public key*. |
| `src-tauri/capabilities/main.json` | Kebijakan izin *least-privilege* khusus jendela utama. |
| `src-tauri/capabilities/overlay.json` | Kebijakan izin minimal khusus jendela *overlay*. |
| `src-tauri/icons/` | Aset ikon lintas OS (`.ico`, `.icns`, `.png`). |
| `src-tauri/src/main.rs` | Entrypoint tipis yang memanggil `run()` dari `lib.rs`. |
| `src-tauri/src/lib.rs` | Registrasi plugin, *command*, *event* (`tauri-specta`), dan inisialisasi `AppState`. |
| `src-tauri/src/commands/` | Handler `#[tauri::command]` untuk interaksi UI Svelte → Rust lokal. |
| `src-tauri/src/events.rs` | Definisi *event* bertipe kuat Rust → Svelte untuk *streaming* transkrip & token AI. |
| `src-tauri/src/state.rs` | Penyimpan state hidup desktop (handle audio/screen capture, koneksi WS, *keyring* OS). |

#### `apps/server/`, `apps/worker/`, & `apps/web-admin/`

| Path | Deskripsi |
| :--- | :--- |
| `apps/server/` (`proact-server`) | API Gateway Axum & server WebSocket/SSE (`main.rs`, `router.rs`, `handlers/`, `extractors/`). |
| `apps/worker/` (`proact-worker`) | Konsumen *Redis Streams* untuk tugas berat latar belakang: `summarize_meeting`, `embed_chunks`, `detect_action_items`, dan `cleanup`. |
| `apps/web-admin/` (`@proact/web-admin`) | *(Opsional)* Dashboard web admin perusahaan untuk manajemen organisasi, kuota AI, dan analitik. |

### 3. `crates/` — Library Rust Bersama

| Crate | Nama Paket | Tanggung Jawab |
| :--- | :--- | :--- |
| `core-domain/` | `proact-core` | Entity (`meeting.rs`, `assistant.rs`), `ports/` (trait repository/AI), dan `error.rs` — **nol I/O**. |
| `shared-config/` | `proact-config` | Loader & validator konfigurasi *environment* (terpisah antara desktop dan server). |
| `shared-telemetry/` | `proact-telemetry` | OpenTelemetry, log JSON `tracing-subscriber`, dan metrik Prometheus. |
| `shared-proto/` | `proact-proto` | Kontrak DTO jaringan HTTP/WS (`serde` + ekspor otomatis `ts-rs`). |
| `infra-postgres/` | `proact-postgres` | Implementasi `sqlx` + `pgvector` (`pool.rs`, `repositories/`, `row_mappers.rs`). |
| `infra-redis/` | `proact-redis` | Implementasi `redis` (`client.rs`, `cache.rs`, `pubsub.rs`, `streams.rs`, `rate_limit.rs`). |
| `media-capture/` | `proact-capture` | Modul khusus lokal desktop: tangkapan audio mic/loopback, layar (*frame diffing*), dan Silero VAD. |
| `ai-engine/` | `proact-ai` | Orkestrasi AI: `stt/`, `multimodal/`, `detection/`, `rag/`, dan template `prompts/`. |

### 4. `packages/` — Paket TypeScript & Svelte 5 Bersama

| Paket | Nama Paket | Deskripsi |
| :--- | :--- | :--- |
| `bindings/` | `@proact/bindings` | Tipe TS hasil generate otomatis (`tauri.ts` dari `tauri-specta`, `api.ts` dari `ts-rs`). **Jangan diedit manual.** |
| `ui/` | `@proact/ui` | Komponen *design system* Svelte 5 bersama (`desktop` & `web-admin`). |
| `api-client/` | `@proact/api-client` | Klien HTTP & WebSocket/SSE bertipe kuat dengan mekanisme *auto-reconnect*. |
| `config-ts/` | `@proact/config-ts` | Preset `tsconfig`, ESLint, dan Prettier terpadu. |

### 5. `database/`, `.sqlx/`, `infra/`, `docs/`, & `scripts/`

| Path | Deskripsi |
| :--- | :--- |
| `database/migrations/` | Skema PostgreSQL terversi via `sqlx-cli` (ekstensi `pgvector`, RLS tenant, tabel rapat/transkrip, indeks HNSW). |
| `database/seeds/` | Data dummy khusus *development*/*staging* (dilarang di produksi). |
| `.sqlx/` | Metadata query SQL *compile-time* (wajib di-commit agar build CI/Docker berjalan offline). |
| `infra/compose/compose.dev.yaml` | Docker Compose lokal untuk PostgreSQL (`pgvector`), Redis, dan OpenTelemetry Collector. |
| `infra/docker/` | `server.Dockerfile` & `worker.Dockerfile` (*multi-stage build* + `cargo-chef`). |
| `infra/helm/` | Helm chart Kubernetes (HPA, PDB, secret references). |
| `infra/observability/` | Dasbor Grafana, alert Prometheus, dan konfigurasi OTel. |
| `docs/` | Dokumentasi rekayasa: `adr/` (keputusan arsitektur), `architecture/` (diagram C4/sequence), `runbooks/` (panduan insiden). |
| `scripts/` | Skrip otomasi pengembangan (generate bindings, pengecekan versi, seeding). |

### 6. File Konfigurasi Root

| File / Folder | Deskripsi |
| :--- | :--- |
| `Cargo.toml` / `Cargo.lock` | Definisi Cargo Workspace & satu lockfile tunggal untuk seluruh proyek Rust. |
| `rust-toolchain.toml` | Mengunci versi compiler Rust dan komponen `rustfmt` / `clippy`. |
| `deny.toml` | Konfigurasi `cargo-deny` (audit kerentanan keamanan, duplikasi crate, & lisensi). |
| `pnpm-workspace.yaml` / `pnpm-lock.yaml` | Definisi workspace & satu lockfile tunggal untuk seluruh paket JS/TS. |
| `package.json` / `turbo.json` | Skrip root & orkestrasi cache pipeline build/check JS/TS via Turborepo. |
| `Justfile` | Perintah tunggal lintas bahasa (`just dev-server`, `just dev-desktop`, `just migrate`, `just check`). |
| `.env.example` | Template variabel lingkungan tanpa nilai rahasia (salin menjadi `.env` lokal). |
| `.gitignore` | Mengabaikan `target/`, `node_modules/`, `.env`, `build/`, `.svelte-kit/`. |
| `target/` | Hasil kompilasi otomatis Rust (tidak di-commit). |

---

## Konvensi Keamanan & Arsitektur

* **Isolasi Kredensial:** `apps/desktop/src-tauri/` **tidak boleh** terhubung langsung ke PostgreSQL, Redis, atau menyimpan API key AI. Seluruh akses dipusatkan di `apps/server/` dan `apps/worker/`.
* **Domain Bersih:** `crates/core-domain/` tidak boleh bergantung pada framework I/O (`sqlx`, `redis`, `axum`, `tauri`).
* **Least-Privilege Tauri:** Setiap jendela (`main` & `overlay`) memiliki file `capabilities/*.json` terpisah.
* **Sinkronisasi Kontrak Tipe:** Perubahan command Tauri atau DTO server wajib diikuti regenerasi file di `packages/bindings/`.

---

## Menjalankan Proyek (Struktur Awal Saat Ini)

1. **Salin konfigurasi environment** (sesuaikan nilai `DATABASE_URL` dan `REDIS_URL` lokal):
   ```bash
   cp .env.example .env
   ```

2. **Verifikasi seluruh workspace Rust:**
   ```bash
   cargo check --workspace
   ```

3. **Jalankan backend server** (dari root `proact/`):
   ```bash
   cargo run -p server
   ```

4. **Jalankan aplikasi desktop** (dari subfolder frontend `proact/proact/`, atau `apps/desktop/` setelah restrukturisasi):
   ```bash
   pnpm install
   pnpm tauri dev
   ```