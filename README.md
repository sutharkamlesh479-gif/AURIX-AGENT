<!-- AURIX // Premium Project Overview -->

<div align="center">

# ⚡ AURIX

### INTELLIGENT WORKSPACE AUTOMATION · EVIDENCE-DRIVEN CYBER INVESTIGATION

**A dual-engine Python toolkit for building, inspecting, and understanding software workflows.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-5865F2?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Status-Active%20Development-orange?style=for-the-badge)](#roadmap)

*Created and developed by **Kamlesh Suthar***

</div>

---

## ◈ The AURIX ecosystem

AURIX brings together two distinct, complementary tools in one repository:

| Engine | What it does | Best for |
|---|---|---|
| **AURIX Agent** | A desktop AI agent that can inspect a selected workspace and use bounded tools, with optional file editing and test execution. | Assisted development workflows |
| **AURIX OMEGA** | A local-first investigation workbench for static artifact inspection, event analysis, build comparison, and evidence-led reports. | Defensive analysis and investigation |

> **Important:** These are separate applications with separate run instructions. AURIX Agent uses a configured AI provider. OMEGA runs locally and does not require an external AI service.

## ◈ Explore the system

```mermaid
flowchart TB
    A["⚡ AURIX ECOSYSTEM"] --> B["AURIX Agent"]
    A --> C["AURIX OMEGA"]

    B --> B1["Desktop GUI"]
    B --> B2["OpenAI-compatible provider"]
    B --> B3["Workspace-scoped tools"]
    B --> B4["Opt-in file edits & test runs"]

    C --> C1["Artifact inspection"]
    C --> C2["JSON / JSONL event analysis"]
    C --> C3["Build comparison"]
    C --> C4["JSON & HTML reports"]

    B4 --> D["Human review"]
    C4 --> D
```

## ◈ 01 — AURIX Agent

**A local desktop assistant for bounded, workspace-focused development tasks.**

- Tkinter desktop interface with chat, activity panel, cancellation requests, and provider settings.
- OpenAI-compatible chat-completions providers, with configurable fallback providers.
- Multi-step tool-calling loop that uses actual tool results.
- Workspace-confined file listing, reading, text search, and Git status.
- File writing and Python test execution are disabled by default and require explicit opt-in.
- Path checks, size limits, subprocess timeouts, and tool-call limits.

### Agent workflow

```mermaid
flowchart LR
    U["👤 User task"] --> G["AURIX desktop GUI"]
    G --> P["Configured AI provider"]
    P --> T["Bounded workspace tools"]
    T --> R["Tool results"]
    R --> P
    P --> O["Proposed result"]
    O --> H["👤 User reviews changes"]
```

**Run AURIX Agent (Windows PowerShell):**

```powershell
cd AURIX-Agent
py -3.11 run_aurix.py
```

See the [AURIX Agent guide](AURIX-Agent/README.md) for provider setup, permissions, troubleshooting, and tests.

## ◈ 02 — AURIX OMEGA

**An evidence-first, local-first cyber investigation and reverse-engineering workbench.**

- SHA-256 fingerprints, file-format hints, bounded printable strings, and basic PE metadata.
- Conservative static-review heuristics, clearly labelled as low-confidence signals.
- JSON and JSONL event ingestion, timestamp normalization, and cautious timeline associations.
- File/build comparison using hashes, sizes, format hints, and printable strings.
- Structured JSON and self-contained HTML reports.
- Local browser dashboard bound to `127.0.0.1`.
- Automated tests and GitHub Actions CI.

### OMEGA analysis pipeline

```mermaid
flowchart TD
    A["📁 Authorized evidence"] --> B{"Choose analysis"}
    B --> C["Artifact inspection"]
    B --> D["Event-log analysis"]
    B --> E["Build comparison"]
    C --> F["Evidence model"]
    D --> F
    E --> F
    F --> G["JSON report"]
    F --> H["HTML report"]
    G --> I["Human interpretation"]
    H --> I
```

**Install and run OMEGA (from repository root):**

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
omega --help
```

Example commands:

```powershell
omega inspect path\to\sample.bin --output reports\inspection.json
omega events examples\sample_events.jsonl --output reports\timeline.json
omega diff old-build.exe new-build.exe --output reports\diff.json
omega serve
```

Open `http://127.0.0.1:8765` after starting the local dashboard. See [Architecture](docs/ARCHITECTURE.md) and the [Threat Model](docs/THREAT_MODEL.md).

## ◈ Repository architecture

```text
AURIX-AGENT/
├── AURIX-Agent/          # Desktop AI agent
│   ├── aurix_agent/      # GUI, agent core, tools, configuration
│   ├── tests/
│   └── run_aurix.py
├── src/aurix_omega/      # OMEGA analysis engine, CLI, dashboard
├── tests/                # OMEGA tests
├── examples/             # Synthetic event data
├── docs/                 # Architecture and threat model
├── .github/workflows/    # Automated CI workflows
├── README.md
├── SECURITY.md
├── CONTRIBUTING.md
└── LICENSE
```

## ◈ Security & responsible use

- Use these tools only with workspaces, files, and logs you own or are authorized to inspect.
- Review AI-generated plans and file changes before relying on them.
- Do not select workspaces containing secrets you do not want to share with your configured AI provider.
- OMEGA treats inspected artifacts as data; it does not execute samples.
- OMEGA is not an antivirus, a complete malware sandbox, or a guarantee that a device is clean.
- Findings and timeline associations are evidence signals, not proof of compromise or causation.

Read the [Security Policy](SECURITY.md) and [Threat Model](docs/THREAT_MODEL.md) before use.

## ◈ Development & quality

**OMEGA tests:**
```powershell
python -m pytest
```

**AURIX Agent tests:**
```powershell
cd AURIX-Agent
py -m unittest discover -s tests -v
```

Continuous integration workflows are maintained in [GitHub Actions](.github/workflows/).

## ◈ Roadmap

- [x] Desktop AI agent with bounded workspace tools
- [x] Explicit opt-in controls for file writes and test execution
- [x] Static artifact inspection and event-log analysis
- [x] Build comparison and JSON/HTML reporting
- [x] Local OMEGA dashboard and automated tests
- [ ] Expanded investigation visualization
- [ ] Additional platform-specific telemetry integrations
- [ ] More provider and workflow compatibility testing

*Roadmap items are planned work and are not represented as current features.*

## ◈ Documentation

| Resource | Description |
|---|---|
| [AURIX Agent README](AURIX-Agent/README.md) | Setup and use of the desktop AI agent |
| [OMEGA Architecture](docs/ARCHITECTURE.md) | Internal design and evidence model |
| [Threat Model](docs/THREAT_MODEL.md) | Security assumptions and limitations |
| [Security Policy](SECURITY.md) | Responsible security reporting |
| [Contributing](CONTRIBUTING.md) | How to contribute |
| [Changelog](CHANGELOG.md) | Project changes |

---

<div align="center">

**AURIX — Build intelligently. Investigate responsibly.**

Made with Python by **Kamlesh Suthar**

</div>
