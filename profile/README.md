<p align="center">
  <img src="logo.jpg" alt="entertain-and-more logo" width="925">
</p>

<p align="center">
  <a href="https://github.com/entertain-and-more/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/Public_Repos-4-blue?style=flat-square&logo=github" alt="Public Repositories" /></a>
  <a href="https://github.com/open201miles"><img src="https://img.shields.io/badge/Sister_Org-open201miles-0A2540?style=flat-square&logo=github" alt="Sister Org: open201miles" /></a>
  <a href="https://github.com/13upto200"><img src="https://img.shields.io/badge/Sister_Org-13upto200-1D4ED8?style=flat-square&logo=github" alt="Sister Org: 13upto200" /></a>
  <a href="https://github.com/entertain-and-more"><img src="https://img.shields.io/badge/Focus-Games_%26_Entertainment-emerald?style=flat-square" alt="Focus: Games & Entertainment" /></a>
  <a href="https://github.com/entertain-and-more"><img src="https://img.shields.io/badge/Architecture-Local--First-informational?style=flat-square" alt="Architecture: Local-First" /></a>
  <a href="https://github.com/entertain-and-more/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Security_SLA-48h_Response-brightgreen?style=flat-square&logo=security" alt="Security SLA: 48h Response" /></a>
  <a href="https://github.com/entertain-and-more/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-brightgreen?style=flat-square" alt="License: MIT" /></a>
  <a href="https://github.com/entertain-and-more/.github/blob/main/llms.txt"><img src="https://img.shields.io/badge/LLM--Context-llms.txt-orange?style=flat-square" alt="LLM Context: llms.txt" /></a>
  <a href="https://github.com/entertain-and-more"><img src="https://img.shields.io/badge/Verified-2026--12--08-blue?style=flat-square" alt="Verified 2026-12-08" /></a>
  <a href="https://github.com/entertain-and-more/.github/blob/main/profile/README_de.md"><img src="https://img.shields.io/badge/Language-Deutsch-blue?style=flat-square" alt="German Version" /></a>
</p>

# entertain-and-more

*[Deutsch](#deutsch) · [English](README.md) | [Deutsche Version](README_de.md)*

**Local-first games, tabletop RPG tools, and local podcast production.**

`entertain-and-more` is the dedicated organization for games and entertainment software — intentionally separated from productivity and assistant infrastructure under **[open201miles](https://github.com/open201miles)** and standalone desktop utilities under **[13upto200](https://github.com/13upto200)**. Its public repositories focus on practical, inspectable local-first software: terminal chess, tabletop role-playing support (`rpx`), and local podcast production tooling (`KlangpultLight`). Every public application keeps user data local while offering optional AI enhancements for players, game masters, and creators.

> [!NOTE]
> **Public Navigation Index:** Verified against live GitHub API metadata on **2026-12-08** (`gh repo list entertain-and-more --visibility public`: **4** public repositories total — **3** active applications plus **1** profile repository). Non-public repositories are intentionally omitted from this public directory.

> [!TIP]
> **Local-First & Offline Resilience:** The public applications in `entertain-and-more` run offline by default. Optional AI layers such as API modes, file-worker integrations, JSON-RPC bridges, and live transcription enhance gameplay and studio workflows without requiring cloud lock-in.

## Showcase

The banners are the links; details in the tables below.

<p align="center">
  <a href="https://github.com/entertain-and-more/rpx"><img src="https://raw.githubusercontent.com/entertain-and-more/rpx/master/assets/banner.svg" alt="rpx — RolePlay Xtreme" width="680" style="border:2px solid #a78bfa;border-radius:8px;display:block;margin:0 auto 16px auto"></a>
  <a href="https://github.com/entertain-and-more/KlangpultLight"><img src="https://raw.githubusercontent.com/entertain-and-more/KlangpultLight/main/docs/assets/banner.svg" alt="KlangpultLight — podcast recorder" width="680" style="border:2px solid #2dd4bf;border-radius:8px;display:block;margin:0 auto 16px auto"></a>
  <a href="https://github.com/entertain-and-more/ChatAndChess"><img src="https://raw.githubusercontent.com/entertain-and-more/ChatAndChess/master/README/screenshots/gameplay.jpg" alt="ChatAndChess — Terminal Chess & Tactics Analyzer" width="680" style="border:2px solid #f59e0b;border-radius:8px;display:block;margin:0 auto"></a>
</p>

## Start Here

| Need | Repository | Best Entry Point |
|---|---|---|
| Play or study a Python chess game with local play, Minimax, and optional AI modes | [ChatAndChess](https://github.com/entertain-and-more/ChatAndChess) | Rules, tactics analyzer (`chess_analyze.py`), worker mode (`--worker`), and test workflow |
| Run a tabletop RPG control center for sessions, maps, music, player screens, and AI prompts | [rpx](https://github.com/entertain-and-more/rpx) | RPX Pro dashboard, campaign bundle (`rpx-campaign-bundle-v1`), JSON-RPC, and PWA companion |
| Record and plan a podcast episode locally (freeware edition) | [KlangpultLight](https://github.com/entertain-and-more/KlangpultLight) | Recorder + Planer quickstart, live transcription, teleprompter, AI monitor |
| Understand this organization profile and shared community files | [.github](https://github.com/entertain-and-more/.github) | Organization profile, issue templates, PR template, community health files, and `llms.txt` |

## System Architecture & Interaction Flow

```mermaid
graph TD
    subgraph Org ["entertain-and-more (Public Games, RPG & Podcast Tools)"]
        subgraph Gaming ["Games & RPG Workflows"]
            CC["ChatAndChess (Terminal Chess, Minimax & Worker Mode)"]
            RPX["rpx (RolePlay Xtreme, PySide6 RPG Control Center & PWA)"]
        end
        subgraph Content ["Podcast & Content Tools"]
            KLANG["KlangpultLight (Recorder + Planer, Freeware Edition)"]
        end
    end

    subgraph Eco ["Sister Organizations"]
        OPEN201["open201miles (mile201 Assistance Ecosystem)"]
        TOOLS13["13upto200 (Standalone Local-First Tools)"]
    end

    CC -.->|"Optional LLM Worker"| OPEN201
    RPX -.->|"JSON-RPC Bridge"| OPEN201
    KLANG -.->|"Companion Desktop Tooling"| TOOLS13
```

## Public Repository Directory

Verified **2026-12-08**: the public organization contains **4** public repositories (**3** software applications plus **1** profile repository).

| Project | Focus | Stack | Discovery Terms | Public Activity |
|---|---|---|---|---|
| [rpx](https://github.com/entertain-and-more/rpx) | RPX Pro / RolePlay Xtreme: offline tabletop RPG control center for worlds, maps, characters, sound, player screens, AI prompts, JSON-RPC control, and import/exportable campaign bundles (`rpx-campaign-bundle-v1`) with offline PWA companion | Python, PySide6, JSON-RPC, static PWA companion | `RPX Pro`, `RolePlay Xtreme`, `tabletop RPG control center`, `game-master tools`, `rpx-campaign-bundle-v1`, `offline RPG PWA`, `JSON-RPC LLM control`, `soundboard` | Public repo; last push **2026-12-07** |
| [KlangpultLight](https://github.com/entertain-and-more/KlangpultLight) | Free Recorder + Planer podcast/streaming production tool with an optional commercial edition — local audio/video recording, system-audio capture, live transcription, episode planning, teleprompter, AI monitor | Python, PySide6 (Recorder), Python/HTTP (Planer) | `KlangpultLight`, `podcast recorder`, `podcast planner`, `local podcast production`, `live transcription`, `teleprompter`, `USB podcast studio freeware` | Public repo; last push **2026-12-01** |
| [ChatAndChess](https://github.com/entertain-and-more/ChatAndChess) | Terminal chess with local play, Minimax depth (1–5), optional Claude API mode, file-worker mode (`chess.py --worker`), full chess rules, UCI input, engine-hint modes, and tactics analyzer (`chess_analyze.py`) | Python standard library, optional Anthropic API | `terminal chess`, `Python Minimax chess`, `Claude Code chess worker`, `UCI chess moves`, `engine hint chess`, `chess tactics analyzer`, `AI chess bot` | Public repo; last push **2026-11-22** |
| [.github](https://github.com/entertain-and-more/.github) | Organization profile, shared issue templates, PR template, `llms.txt`, and community defaults | GitHub profile repo | `entertain-and-more`, `organization profile`, `llms.txt`, `public repo directory`, `community templates` | Public profile repo; checked **2026-12-08** |

## Sister Organizations

`entertain-and-more` is the games and entertainment branch alongside a wider local-first software and research ecosystem:

| Organization | Domain Focus | Role / Highlights |
|---|---|---|
| **[open201miles](https://github.com/open201miles)** | Personal LLM Assistance (**mile201**) | Bundles, `201miles-adaptive-installer`, shared UI, agent memory, skills, and MCP servers |
| **[13upto200](https://github.com/13upto200)** | Standalone Local-First Tools | Desktop utilities for files, documents, mail, and software development |
| **[research-line](https://github.com/research-line)** | Open Science & Math Physics | `functional-stability-theory`, `crm-cosmology`, `rh-even-dominance`, `abc-hct`, `fst-nash`, `VFDistiller`, `genotype-to-vcf` |
| **[entertain-and-more](https://github.com/entertain-and-more)** | Games, RPG & Podcast Tools | `ChatAndChess`, `rpx`, `KlangpultLight` |
| **[um-bruch](https://github.com/um-bruch)** | Applied Health & Public Policy | Clinical risk analysis, prescribing models, systems medicine |
| **[lukisch](https://github.com/lukisch)** | Personal GitHub Profile | Overview across all public organizations, curated lists, and legal imprint |

## Project Families

### Board games and AI-assisted play

- [ChatAndChess](https://github.com/entertain-and-more/ChatAndChess) explores a compact terminal chess interface with chat-driven interaction patterns. It is useful as a lightweight Python game codebase, a rules-and-engine testbed, and a playground for AI-assisted play modes, including API play and file-based worker runs.

### Tabletop RPG and game-master tooling

- [rpx](https://github.com/entertain-and-more/rpx) (RolePlay Xtreme) is a local-first control center for pen-and-paper role-playing sessions. It centers the human game master and supports practical session work such as maps, ambience, notes, character state, missions, a second-screen player view, JSON-RPC control for LLM workflows, import/exportable `rpx-campaign-bundle-v1` ZIP files, and an offline PWA companion.

### Local podcast production

- [KlangpultLight](https://github.com/entertain-and-more/KlangpultLight) is the free Recorder + Planer podcast production tool with an optional commercial edition. It pairs a PySide6 desktop Recorder (system-audio/video capture, live transcription) with a browser-based Planer (episode and asset planning, teleprompter, AI monitor).

## Design Principles

- **Player & Game-Master First:** AI features support human gameplay and session workflows without replacing human agency or creativity.
- **Local-First & Offline First:** Core applications remain 100% functional without cloud subscriptions or external servers.
- **Inspectable & Modifiable:** Small, clear codebases designed to be easily inspected, extended, forked, or adapted.
- **Practical Session Utility:** Features are prioritized by their real-world value at the gaming table or in the studio.
- **Clear Domain Separation:** Games and entertainment live here in `entertain-and-more`, separate from personal LLM assistance in [open201miles](https://github.com/open201miles) and standalone utilities in [13upto200](https://github.com/13upto200).

## For Developers and LLMs

- Machine-readable organization context: [llms.txt](https://github.com/entertain-and-more/.github/blob/main/llms.txt)
- Main organization page: [github.com/entertain-and-more](https://github.com/entertain-and-more)
- Personal assistance ecosystem: [open201miles](https://github.com/open201miles)
- Standalone local-first tools: [13upto200](https://github.com/13upto200)

---

## Deutsch

**Lokale Spiele-, RPG- und Podcast-Werkzeuge mit optionalen KI-Funktionen (Stand: 2026-12-08).**

`entertain-and-more` ist die eigenständige Organisation für Spiele und Unterhaltung — bewusst getrennt vom persönlichen Assistenz-Ökosystem **[open201miles](https://github.com/open201miles)** (`mile201`) und den eigenständigen Desktop-Werkzeugen unter **[13upto200](https://github.com/13upto200)**. Im öffentlichen Bestand liegen **4** öffentliche Repositories (**3** aktive Anwendungen und **1** Profil-Repository): **[rpx](https://github.com/entertain-and-more/rpx)** (Pen-and-Paper-Steuerzentrale), **[KlangpultLight](https://github.com/entertain-and-more/KlangpultLight)** (Podcast-Recorder und -Planer) sowie **[ChatAndChess](https://github.com/entertain-and-more/ChatAndChess)** (Terminal-Schach mit Taktikanalyse). Alle Details auf Deutsch stehen in [README_de.md](README_de.md).

---

<sub>Idea & review: Geiger · Text assistance: LLM-assisted · Updated: 2026-12-08</sub>
