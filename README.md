<div align="center">

<a href="https://smanedn.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Smane — Full-Stack &amp; Systems Engineer" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</a>

<br />

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-smanedn.github.io-0284c7?style=for-the-badge&logo=githubpages&logoColor=white)](https://smanedn.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-@smanedn-0f172a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/smanedn)
[![Focus](https://img.shields.io/badge/Focus-Full--Stack_%7C_Systems_%7C_DevSecOps-131a27?style=for-the-badge)](#core-technical-stack)
[![Location](https://img.shields.io/badge/Based_in-Italy_%C2%B7_Remote_EU-10b981?style=for-the-badge)](https://smanedn.github.io)

</div>

---

## Flagship Engineering Systems

| # | System | Domain | Stack | Verified Highlights |
| :-: | :--- | :--- | :--- | :--- |
| `01` | **[AegisInfra](https://github.com/smanedn/AegisInfra)** | DevSecOps / Security CLI | `Python 3.11+` `Typer` `Docker` `Proxmox VE` `Jinja2` `pytest` | Concurrent TCP scanner, Docker & Proxmox posture auditor, `--dry-run` interactive remediation, zero-CDN offline HTML/PDF reports |
| `02` | **[AegisSentinel](https://github.com/smanedn/AegisSentinel)** | Network Security Sensor | `Python 3.11+ (Stdlib)` `AF_PACKET` `Linux netns` `802.1Q` `SQLite` `Docker` | Zero-dependency LAN asset discovery (ARP/mDNS/OUI), explainable TOML classification, rogue & ARP spoof detection, per-VLAN `netns` firewall verification & embedded dashboard |
| `03` | **[AegisVault](https://github.com/smanedn/AegisVault)** | Backup Resilience Auditor | `Python 3.11+ (Stdlib)` `Restic` `Borg` `Proxmox PBS` `Rsync` `SARIF 2.1.0` `Tkinter` | Zero-dependency dual-mode (live/offline) backup auditor (17 rules across 6 domains), sandbox restore drills, SHA-256 hash-chained Restore Ledger & Config UI |
| `04` | **[Crown of Ashes](https://github.com/smanedn/Crown-of-Ashes)** | Real-Time Multiplayer | `Node.js 22` `WebSockets` `SQLite` `Canvas 2D` `Web Audio` `Docker` | Authoritative 60 Hz simulation & 20 Hz snapshots, deterministic seeded maps, 14-track procedural Web Audio, 43 Node tests + stress bots |
| `05` | **[Stardew Valley Mod Creator](https://github.com/smanedn/stardew_mod_tool)** | Native Desktop Studio | `React 19` `TypeScript 5.7` `Tauri v2` `Zod` `Vitest` `CI/CD` | Security-first visual studio, pixel-art canvas, path-traversal & magic-byte guards, 56 Vitest tests, Win/macOS/Linux release builds |
| `06` | **[Solco](https://github.com/smanedn/Solco)** | Local-First Web App | `Python Stdlib` `Vanilla JS` `FFmpeg` `yt-dlp` | Zero-build-step Hi-Fi vinyl-inspired audio workstation bound strictly to `127.0.0.1` with 3-track concurrent pipeline & multi-codec mastering |
| `07` | **[Stardew Valley Mod Manager](https://github.com/smanedn/stardew_mod_manager)** | Desktop Utility | `Python` `CustomTkinter` `OS Symlinks` `SMAPI` `Nexus API` `CI/CD` | Zero-copy `O(1)` junction/symlink modpack switcher, Nexus browser & `nxm://` IPC, parallel GitHub/Nexus updater, Content Patcher conflict resolver, co-op parity & Windows `.exe` CI releases |

<details>
<summary><strong>Architectural &amp; Security Deep-Dives (click to expand)</strong></summary>

<br />

#### `01` AegisInfra — Self-Hosted Infrastructure Auditor
- **Architecture:** Modular scanners (`network.py`, `docker_audit.py`, `proxmox_audit.py`) decoupled through typed `Finding` & `AuditReport` dataclasses with fault-tolerant execution and standalone offline HTML/PDF rendering (`0` external CDNs).
- **Security & QA:** Flags privileged containers, sensitive mounts (`/var/run/docker.sock`, `/`, `/etc`), `0.0.0.0` bindings, and privileged LXC guests; `--fix --dry-run` always previews commands before confirmation; verified with `pytest` + E2E `healthcheck.py`.

#### `02` AegisSentinel — Zero-Dependency Network Security Sensor
- **Architecture:** 100% Python 3.11+ stdlib (`0` runtime dependencies): active + passive `AF_PACKET` ARP discovery, ephemeral-port mDNS/DNS-SD browser, longest-prefix IEEE OUI lookup (`MA-S`/`MA-M`/`MA-L`), explainable TOML scoring classifier, SQLite store, multi-channel cooldown-deduplicated alerting (`webhook`, `ntfy`, `Telegram`, `email`, `syslog`), and an embedded web dashboard + authenticated REST API (`127.0.0.1:8088`).
- **Security & QA:** Isolates 802.1Q VLAN sub-interfaces inside per-zone Linux `netns` workers so inter-VLAN reachability probes traverse the real firewall (flagging `MISPLACED_DEVICE`, `SEGMENTATION_VIOLATION`, `ARP_SPOOF_SUSPECT`, and rogue/randomized-MAC hosts); verified with stdlib `unittest`, strict `mypy`/`ruff`, and a multi-VLAN Docker `iptables` integration lab (`lab/verify_lab.sh`).

#### `03` AegisVault — Zero-Dependency Backup Resilience Auditor
- **Architecture:** 100% Python 3.11+ stdlib (`0` external packages) auditing `restic`, `BorgBackup`, Proxmox Backup Server (`PBS` HTTPS REST API + `.cfg`), and `rsync` in both live and offline-bundle modes; exports JSON (`schema_version: "1.0"`, correlated with AegisInfra), Markdown, and `SARIF 2.1.0` reports, plus a built-in `tkinter`/`ttk` Config UI with headless terminal fallback.
- **Resilience & Verification:** Evaluates 17 rules across Freshness/RPO, Encryption & Secrets, 3-2-1 Isolation, Retention, Restore Verification, and Collection Health; executes non-destructive sandbox canary restore drills (`verify-restore`) and records observed RTO into a tamper-evident SHA-256 hash-chained Restore Ledger (`ledger --verify`).

#### `04` Crown of Ashes — 60 Hz Authoritative Multiplayer Engine
- **Architecture:** Shared deterministic ES modules (`shared/sim.js`) running 60 Hz server ticks + 20 Hz state snapshots, client prediction/interpolation, seeded `mulberry32` floor generation (`0%` soft-locks), and a 24-voice-capped procedural Web Audio synthesizer (14 adaptive themes, 24+ SFX).
- **Security & Ops:** Passwordless 32-byte SHA-256 identity tokens in `node:sqlite`, non-root `node:22-alpine` Docker image, `/healthz` probes, graceful `SIGTERM` shutdown, 43 automated tests, and 4-player WebSocket stress bots.

#### `05` Stardew Valley Mod Creator — Security-First Desktop Studio
- **Architecture:** Dual-mode UX (7-step Simple Mode + Advanced Mode with GMCM ConfigSchema & i18n), async `node:fs/promises` I/O, `O(1)` `GameDataIndex` hash maps, LRU asset caching, built-in pixel-art canvas, and cross-platform Tauri v2 GitHub Actions builds.
- **Security & QA:** Content Patcher-only policy (no arbitrary DLL execution), `path.resolve`/`fs.realpath` path-traversal guards, PNG/TMX/XNB magic-byte validation, SHA-256 auto-recovery snapshots, and 56 Vitest tests.

#### `06` Solco — Local-First Audio Mastering Workstation
- **Architecture:** Pure Python stdlib HTTP server + vanilla JS/CSS frontend (zero bundler, zero Node runtime), 3 concurrent `yt-dlp`/`FFmpeg` workers (`MP3`, `M4A`, `Opus`, `FLAC`, `WAV`), tactile animated tonearm UI, and persistent `history.json` record crate.
- **Privacy:** Bound strictly to `127.0.0.1` with zero telemetry, zero cloud accounts, path confinement, and upfront queue validation.

#### `07` Stardew Valley Mod Manager — Zero-Copy Profile Switcher & Mod Hub
- **Architecture:** OS-level Windows directory junctions (`mklink /J`) and POSIX symlinks for instant `O(1)` modpack switching with 0% disk duplication, modular `app`/`core`/`ui` controllers, in-app Nexus Mods browser & single-instance loopback `nxm://` IPC, parallel GitHub/Nexus/SMAPI update checker, live `smapi.io` compatibility badges, Content Patcher asset conflict resolver, co-op modlist parity sync, farm save binding with auto-backups, and 10+ themes + Custom Theme Studio.
- **Safety & QA:** Safe link verification backs up unmanaged `Mods` folders to `Mods_Backup` rather than overwriting; zip-slip & symlink-safe `.zip`/`.7z`/`.rar` extraction preserves `config.json`; verified with `ruff`, blocking `mypy`, `pytest` CI, and Windows PyInstaller `.exe` + `SHA256SUMS` release builds.

</details>

---

## Infrastructure, Backend & Systems Labs

| Repository | Domain | Stack | Overview |
| :--- | :--- | :--- | :--- |
| **[proxmox-web-portal](https://github.com/smanedn/proxmox-web-portal)** | Infrastructure Web UI | `Python` `Proxmox VE` | Custom web portal for managing and monitoring Proxmox VE virtualization environments |
| **[docker_Multimachine](https://github.com/smanedn/docker_Multimachine)** | Container Orchestration | `Docker` `Compose` `PHP` | Multi-container Docker stack wiring isolated app and database services across custom networks |
| **[vagrant_Multimachine](https://github.com/smanedn/vagrant_Multimachine)** | Infrastructure as Code | `Vagrant` `Linux` `PHP` | Reproducible multi-VM lab for automated provisioning, Linux networking, and service deployment |
| **[pictoFlask](https://github.com/smanedn/pictoFlask)** | Full-Stack Web | `Python` `Flask` | Interactive server-rendered web application with visual media workflows |
| **[lablaravel](https://github.com/smanedn/lablaravel)** | Backend MVC | `PHP` `Laravel` | MVC architecture, Eloquent ORM modeling, routing, and authentication lab |
| **[labunity](https://github.com/smanedn/labunity)** | Game Engineering | `C#` `Unity` | Gameplay systems, physics, and interactive scene prototyping |

---

## Core Technical Stack

| Area | Technologies & Tools |
| :--- | :--- |
| **Frontend & Desktop** | `TypeScript (strict)` · `React 19` · `Tauri v2` · `Vite` · `HTML5 Canvas 2D` · `Web Audio API` · `Zod` · `CustomTkinter` · `Tkinter` |
| **Backend & Real-Time** | `Node.js 22` · `WebSockets` · `Python 3.11+ (Stdlib)` · `SQLite` · `REST APIs` · `Flask` · `PHP / Laravel` · `ES Modules` |
| **DevSecOps & Infra** | `Docker & Compose` · `Proxmox VE / PBS / LXC` · `Linux netns & 802.1Q` · `Restic / Borg / Rsync` · `Vagrant` · `GitHub Actions CI/CD` · `Caddy / Nginx` |
| **Engineering Discipline** | `Vitest` · `pytest` · `unittest` · `node:test` · `mypy (strict) & ruff` · `SARIF 2.1.0` · Path & Magic-Byte Validation · Deterministic Simulation · Zero-Dependency / Local-First Design |

---

## Engineering Principles

- **Security by default** — non-root containers, strict `127.0.0.1` local bindings, isolated Linux `netns` probes, schema & magic-byte validation, SHA-256 tamper-evident audit ledgers, and interactive `--dry-run` before touching infrastructure.
- **Zero unnecessary bloat** — reach for full frameworks when they pay for themselves (`React 19` + `Tauri v2`), or ship zero-dependency Python stdlib & Vanilla ES modules when simplicity and portability win (`AegisSentinel`, `AegisVault`, `Solco`, `Crown of Ashes`).
- **Verified, not just working** — automated test suites (`100+` tests across `pytest`, `unittest`, `Vitest`, `node:test`), multi-VLAN Docker labs, headless stress bots, cross-platform CI pipelines, and clear documentation.

---

<div align="center">

**Explore live interactive previews, an interactive terminal shell, and full architectural breakdowns:**

### [smanedn.github.io](https://smanedn.github.io)

*Open to Full-Stack, Systems, and DevSecOps engineering opportunities.*

</div>
