# Praxis

**Praxis** is a Student led engineering collective at 1337 Rabat building production grade systems from scratch through collaborative workflows and real-world project management.

We operate like a production engineering team, taking systems from initial architecture and task management through collaborative development, code reviews, testing, and release pipelines.

## How We Work
- **End-to-End Systems Engineering:** Members collaborate on complex, from-scratch software rather than isolated exercises.
- **Production Workflows:** Hands-on experience with Git workflows, issue tracking, project management, security hardening, and CI/CD pipelines.
- **Team Collaboration:** Structured cross-disciplinary teams designing, building, and maintaining real software used by peers.

## Featured Projects

### [Sauron](https://github.com/Praxis1337/Sauron)
A native Linux desktop application written in Rust for students sharing workstations at 1337 Rabat. Sauron consolidates workstation security, privacy monitoring, and productivity into a single lightweight application:
- **Encrypted Vault & Multi-Factor Unlock:** In-place `gocryptfs` folder encryption and protected browser profiles with automatic re-locking, supporting vault passwords, phone passkeys (FIDO2/CTAP2 hybrid QR + Bluetooth), and IR face unlock.
- **Cluster Share:** Peer-to-peer encrypted LAN transfers for files, folders, and text between campus workstations using a 6-digit PIN (SPAKE2 + AES-256-GCM) with zero cloud uploads.
- **Privacy Watch & Process Hardening:** Real-time alerts for screenshots, screen sharing, camera/mic access, foreign logins, and remote sessions (SSH, VNC, RDP), backed by `PR_SET_DUMPABLE = 0` process hardening and Ed25519-signed updates.
- **Log Time, Focus & Eyes Comfort:** Active session tracking with screen-lock exclusion, Kanban tasks and Pomodoro/Sprint timers compatible with Obsidian vaults, and click-through X11 screen dimming with 20-20-20 break reminders.

### [13SQL](https://github.com/Praxis1337/13SQL)
A self-contained, serverless relational database engine built from scratch in C and C++:
- **Embedded & Zero-Config Architecture:** Ships as both a static library (`lib13sql.a`) and a standalone CLI (`bin/13sql`), storing data in a single cross-platform file with no separate server process.
- **Full ACID Compliance:** Supports atomic commits, rollbacks, and crash recovery.
- **Complete SQL Engine:** Implements full SQL support including joins, triggers, views, subqueries, and complex query execution with a minimal memory footprint.

## How to Get Invited to the Praxis GitHub Org

Anyone who lands **1 validated and merged meaningful PR** on any `Praxis1337` repository—or actively contributes to a club project—receives a direct invite to the GitHub organization.

**What counts as a meaningful contribution:**
- Bug fixes, crash or memory-safety fixes, and edge-case hardening
- New features, architecture support, or performance and security improvements
- Real regression tests, fuzzing harnesses, or build and CI improvements
- Substantial technical documentation or examples that help users and contributors

**What does not count:**
- Low-effort typo, formatting, or README-only PRs
- Unverified or untested AI-generated PRs that break builds or fail to reproduce the issue

**How it works:**
1. Pick an open issue, report a bug you found, or propose a feature with the team on Discord.
2. Open a PR with a clear explanation (and a reproduction or test when fixing a bug).
3. Once your PR is reviewed, validated, and merged, you will receive your `Praxis1337` GitHub org invite directly.
