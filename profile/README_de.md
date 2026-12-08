<p align="center">
  <img src="logo.jpg" alt="entertain-and-more Logo" width="925">
</p>

<p align="center">
  <a href="https://github.com/entertain-and-more/.github/blob/main/profile/README_de.md"><img src="https://img.shields.io/badge/Öffentliche_Repos-4-blue?style=flat-square&logo=github" alt="Öffentliche Repositories" /></a>
  <a href="https://github.com/open201miles"><img src="https://img.shields.io/badge/Schwester--Org-open201miles-0A2540?style=flat-square&logo=github" alt="Schwester-Org: open201miles" /></a>
  <a href="https://github.com/13upto200"><img src="https://img.shields.io/badge/Schwester--Org-13upto200-1D4ED8?style=flat-square&logo=github" alt="Schwester-Org: 13upto200" /></a>
  <a href="https://github.com/entertain-and-more"><img src="https://img.shields.io/badge/Fokus-Spiele_%26_Unterhaltung-emerald?style=flat-square" alt="Fokus: Spiele & Unterhaltung" /></a>
  <a href="https://github.com/entertain-and-more"><img src="https://img.shields.io/badge/Architektur-Lokal--Zuerst-informational?style=flat-square" alt="Architektur: Lokal-Zuerst" /></a>
  <a href="https://github.com/entertain-and-more/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Sicherheits--SLA-48h_Reaktionszeit-brightgreen?style=flat-square&logo=security" alt="Sicherheits-SLA: 48h Reaktionszeit" /></a>
  <a href="https://github.com/entertain-and-more/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/Lizenz-MIT-brightgreen?style=flat-square" alt="Lizenz: MIT" /></a>
  <a href="https://github.com/entertain-and-more/.github/blob/main/llms.txt"><img src="https://img.shields.io/badge/LLM--Kontext-llms.txt-orange?style=flat-square" alt="LLM-Kontext: llms.txt" /></a>
  <a href="https://github.com/entertain-and-more"><img src="https://img.shields.io/badge/Geprüft-2026--12--08-blue?style=flat-square" alt="Geprüft 2026-12-08" /></a>
  <a href="https://github.com/entertain-and-more/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/Sprache-English-blue?style=flat-square" alt="Englische Version" /></a>
</p>

# entertain-and-more

[🇩🇪 Deutsch](README_de.md) | [🇬🇧 English Version](README.md)

**Lokale Spiele-, RPG- und Podcast-Werkzeuge mit optionalen KI-Funktionen.**

`entertain-and-more` ist die eigenständige Organisation für Spiele und Unterhaltung — bewusst getrennt von der Produktivitäts- und Assistenz-Infrastruktur unter **[open201miles](https://github.com/open201miles)** (`mile201`) und den eigenständigen Desktop-Werkzeugen unter **[13upto200](https://github.com/13upto200)**. Die öffentlichen Projekte sind lokal zuerst, nachvollziehbar und für den praktischen Einsatz gedacht: Terminal-Schach (`ChatAndChess`), Pen-and-Paper-RPG-Unterstützung (`rpx`) und lokale Podcast-Produktion (`KlangpultLight`). Jede Anwendung bewahrt die volle Datenhoheit lokal auf dem System der Nutzer und bietet optionale KI-Erweiterungen für Spieler, Spielleitungen und Medienschaffende.

> [!NOTE]
> **Öffentlicher Navigationsindex:** Abgeglichen mit der Live-GitHub-API am **2026-12-08** (`gh repo list entertain-and-more --visibility public`: **4** öffentliche Repositories gesamt — **3** aktive Softwareprojekte sowie **1** Profil-Repository). Nicht-öffentliche Arbeitsstände werden hier bewusst nicht aufgeführt.

> [!TIP]
> **Lokal-Zuerst & Offline-Betrieb:** Die öffentlichen Werkzeuge von `entertain-and-more` funktionieren standardmäßig 100 % offline. KI-Funktionen wie API-Anbindung, dateibasierte Worker, JSON-RPC-Brücken und Live-Transkription sind optionale Ergänzungen ohne Cloud-Zwang.

## Showcase

Die Banner dienen als Direktlinks; Detailinformationen finden sich in den nachfolgenden Tabellen.

<p align="center">
  <a href="https://github.com/entertain-and-more/rpx"><img src="https://raw.githubusercontent.com/entertain-and-more/rpx/master/assets/banner.svg" alt="rpx — RolePlay Xtreme" width="680" style="border:2px solid #a78bfa;border-radius:8px;display:block;margin:0 auto 16px auto"></a>
  <a href="https://github.com/entertain-and-more/KlangpultLight"><img src="https://raw.githubusercontent.com/entertain-and-more/KlangpultLight/main/docs/assets/banner.svg" alt="KlangpultLight Podcast-Recorder" width="680" style="border:2px solid #2dd4bf;border-radius:8px;display:block;margin:0 auto 16px auto"></a>
  <a href="https://github.com/entertain-and-more/ChatAndChess"><img src="https://raw.githubusercontent.com/entertain-and-more/ChatAndChess/master/README/screenshots/gameplay.jpg" alt="ChatAndChess — Terminal-Schach & Taktikanalysator" width="680" style="border:2px solid #f59e0b;border-radius:8px;display:block;margin:0 auto"></a>
</p>

## Einstieg

| Bedarf | Repository | Empfohlener Einstiegspunkt |
|---|---|---|
| Schach im Terminal spielen oder studieren mit Minimax-Engine & KI-Modus | [ChatAndChess](https://github.com/entertain-and-more/ChatAndChess) | Schachregeln, Taktikanalyse (`chess_analyze.py`), Dateiarbeiter-Modus (`--worker`) und Test-Suite |
| Pen-and-Paper-Rollenspielsitzungen steuern (Karten, Musik, Spielschirm, KI) | [rpx](https://github.com/entertain-and-more/rpx) | RPX Pro Dashboard, Kampagnenbündel (`rpx-campaign-bundle-v1`), JSON-RPC und PWA-Begleiter |
| Podcast-Folgen lokal aufnehmen und strukturieren (kostenlose Edition) | [KlangpultLight](https://github.com/entertain-and-more/KlangpultLight) | Recorder + Planer Schnellstart, Live-Transkription, Teleprompter, KI-Monitor |
| Organisationsprofil und geteilte Community-Standards verstehen | [.github](https://github.com/entertain-and-more/.github) | Organisationsprofil, Vorlagen für Issues/PRs, Community-Standards und `llms.txt` |

## Architektur und Zusammenspiel

```mermaid
graph TD
    subgraph Org ["entertain-and-more (Öffentliche Spiele-, RPG- & Podcast-Tools)"]
        subgraph Gaming ["Spiele- & Rollenspiel-Workflows"]
            CC["ChatAndChess (Terminal-Schach, Minimax & Worker-Modus)"]
            RPX["rpx (RolePlay Xtreme, PySide6 RPG-Kontrollzentrum & PWA)"]
        end
        subgraph Content ["Podcast- & Medien-Werkzeuge"]
            KLANG["KlangpultLight (Recorder + Planer, kostenlose Edition)"]
        end
    end

    subgraph Eco ["Schwesterorganisationen"]
        OPEN201["open201miles (mile201 Assistenz-Ökosystem)"]
        TOOLS13["13upto200 (Eigenständige Local-First-Werkzeuge)"]
    end

    CC -.->|"Optionaler LLM-Worker"| OPEN201
    RPX -.->|"JSON-RPC Brücke"| OPEN201
    KLANG -.->|"Ergänzende Desktop-Werkzeuge"| TOOLS13
```

## Öffentlicher Repository-Index

Geprüft am **2026-12-08**: Die Organisation umfasst derzeit **4** öffentliche Repositories (**3** aktive Softwareanwendungen und **1** Profil-Repository).

| Projekt | Schwerpunkt | Technologie-Stack | Suchbegriffe | Öffentliche Aktivität |
|---|---|---|---|---|
| [rpx](https://github.com/entertain-and-more/rpx) | RPX Pro / RolePlay Xtreme: Offline-Kontrollzentrum für Pen-and-Paper-Spielleitung, Welten, Karten, Charaktere, Sound, Spielerschirm, KI-Prompts, JSON-RPC-Steuerung und importierbare Kampagnenbündel (`rpx-campaign-bundle-v1`) mit PWA-Begleiter | Python, PySide6, JSON-RPC, statische PWA | `RPX Pro`, `RolePlay Xtreme`, `tabletop RPG control center`, `game-master tools`, `rpx-campaign-bundle-v1`, `offline RPG PWA`, `JSON-RPC LLM control`, `soundboard` | Öffentliches Repo; letzter Push **2026-12-07** |
| [KlangpultLight](https://github.com/entertain-and-more/KlangpultLight) | Kostenloses Recorder- und Planer-Werkzeug für Podcast- und Streaming-Produktion mit optionaler kommerzieller Edition — lokale Audio/Video-Aufnahme, System-Audio-Erfassung, Live-Transkription, Episodenplanung, Teleprompter, KI-Monitor | Python, PySide6 (Recorder), Python/HTTP (Planer) | `KlangpultLight`, `podcast recorder`, `podcast planner`, `local podcast production`, `live transcription`, `teleprompter`, `USB podcast studio freeware` | Öffentliches Repo; letzter Push **2026-12-01** |
| [ChatAndChess](https://github.com/entertain-and-more/ChatAndChess) | Terminal-Schach mit lokalem 2-Spieler-Modus, Minimax-Tiefe (1–5), optionalem Claude-API-Modus, Dateiarbeiter (`chess.py --worker`), vollständigen Schachregeln, UCI-Eingabe, Engine-Hinweisen und Taktikanalyse (`chess_analyze.py`) | Python Standardbibliothek, optionale Anthropic-API | `terminal chess`, `Python Minimax chess`, `Claude Code chess worker`, `UCI chess moves`, `engine hint chess`, `chess tactics analyzer`, `AI chess bot` | Öffentliches Repo; letzter Push **2026-11-22** |
| [.github](https://github.com/entertain-and-more/.github) | Organisationsprofil, Standard-Issue- und PR-Templates, `llms.txt` und Community-Standards | GitHub Profil-Repository | `entertain-and-more`, `organization profile`, `llms.txt`, `public repo directory`, `community templates` | Öffentliches Profil-Repo; geprüft **2026-12-08** |

## Schwesterorganisationen

`entertain-and-more` bildet den spezialisierten Spiele- und Unterhaltungszweig neben dem übrigen Local-First-Ökosystem:

| Organisation | Fachbereich | Relevante Repositories / Rolle |
|---|---|---|
| **[open201miles](https://github.com/open201miles)** | Persönliche LLM-Assistenz (**mile201**) | Bundles, `201miles-adaptive-installer`, gemeinsame Oberfläche, Gedächtnis, Skills und MCP-Server |
| **[13upto200](https://github.com/13upto200)** | Eigenständige Local-First-Werkzeuge | Desktop-Anwendungen für Dateien, Dokumente, E-Mail und Softwareentwicklung |
| **[research-line](https://github.com/research-line)** | Offene Forschung & Bioinformatik | `functional-stability-theory`, `crm-cosmology`, `rh-even-dominance`, `abc-hct`, `fst-nash`, `VFDistiller`, `genotype-to-vcf` |
| **[entertain-and-more](https://github.com/entertain-and-more)** | Spiele, RPG- & Podcast-Tools | `ChatAndChess`, `rpx`, `KlangpultLight` |
| **[um-bruch](https://github.com/um-bruch)** | Angewandte Medizin & Gesundheitspolitik | Klinische Risikoanalyse, Verordnungsmodelle, Systemmedizin |
| **[lukisch](https://github.com/lukisch)** | Persönliches Hauptprofil | Überblick über alle öffentlichen Organisationen, kuratierte Listen und Impressum |

## Projektfamilien

### Brettspiele und KI-unterstütztes Spiel

- [ChatAndChess](https://github.com/entertain-and-more/ChatAndChess) realisiert ein kompaktes Schachspiel für das Terminal mit textbasierten Interaktionsmustern. Es dient als leichtgewichtige Python-Codebasis, Testumgebung für Schachregeln und Taktikalgorithmen sowie als Erprobungsfeld für KI-Spielmodi (API und dateibasierte Worker).

### Pen-and-Paper-RPG und Spielleitungs-Werkzeuge

- [rpx](https://github.com/entertain-and-more/rpx) (RolePlay Xtreme) ist eine lokal betriebene Steuerzentrale für Pen-and-Paper-Rollenspielsitzungen. Das Werkzeug stellt die Spielleitung in den Mittelpunkt und unterstützt praktische Vor-Ort-Abläufe: Kartenanzeige, Hintergrundmusik, Notizen, Charakterzustände, Missionen, ein separater Spielerschirm für Zweitmonitore, JSON-RPC-Schnittstellen für LLM-Agenten, portable `rpx-campaign-bundle-v1` ZIP-Dateien und ein offlinefähiger PWA-Begleiter.

### Lokale Podcast-Produktion

- [KlangpultLight](https://github.com/entertain-and-more/KlangpultLight) ist das kostenlose Recorder- und Planer-Werkzeug mit optionaler kommerzieller Edition. Es kombiniert einen PySide6-Desktop-Recorder (System-Audio/Video-Aufnahme, Live-Transkription) mit einem browserbasierten Planer (Episoden- und Asset-Planung, Teleprompter, KI-Monitor).

## Design- und Entwicklungsprinzipien

- **Mensch und Spielleitung zuerst:** KI-Funktionen unterstützen Spielleitung und Kreativität, ohne menschliche Entscheidungen oder Gestaltungskraft zu ersetzen.
- **Lokal zuerst & Offline-Betrieb:** Die Kernanwendungen funktionieren vollständig autonom ohne Cloud-Zwang oder externe Server.
- **Prüfbar und anpassbar:** Kompakte, saubere Codebasen ermöglichen einfache Code-Audits, Erweiterungen und Anpassungen.
- **Praktischer Nutzen am Spieltisch:** Features werden nach ihrem konkreten Mehrwert am Spieltisch oder im Aufnahmestudio priorisiert.
- **Klare Domänentrennung:** Spiele und Unterhaltung liegen hier in `entertain-and-more`, getrennt vom persönlichen Assistenzsystem unter [open201miles](https://github.com/open201miles) und den Einzelwerkzeugen unter [13upto200](https://github.com/13upto200).

## Für Entwickler und KI-Agenten

- Maschinenlesbarer Kontext: [llms.txt](https://github.com/entertain-and-more/.github/blob/main/llms.txt)
- Organisations-Hauptseite: [github.com/entertain-and-more](https://github.com/entertain-and-more)
- Assistenz-Ökosystem: [open201miles](https://github.com/open201miles)
- Eigenständige Werkzeuge: [13upto200](https://github.com/13upto200)

---

<sub>Idee & Abnahme: Geiger · Textassistenz: LLM-gestützt · Stand: 2026-12-08</sub>
