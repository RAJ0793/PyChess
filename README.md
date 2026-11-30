# ♟ PyChess

### An Open Chess Platform for Gameplay, Engine Development & Chess AI Research

<p align="center">
  <strong>BUILT TO PLAY. DESIGNED TO THINK. ENGINEERED TO EVOLVE.</strong>
</p>

<p align="center">
  <a href="https://github.com/RAJ0793/PyChess">GitHub Repository</a> ·
  <a href="https://github.com/RAJ0793">Developer</a> ·
  <a href="https://github.com/RAJ0793/PyChess/issues">Issues</a>
</p>

---

## ♟ About PyChess

**PyChess** is an open-source chess software and engine-development project created by **RAJ0793**.

It aims to bring chess gameplay, chess-engine integration, position analysis, AI experimentation, and engine-development research into a unified environment.

PyChess is not intended to remain just another chessboard application. Its broader vision is to become an extensible platform where developers and chess enthusiasts can explore chess programming, experiment with intelligent evaluation systems, compare chess engines, and develop new approaches to computational chess.

The project combines a Python-based application foundation with plans for native performance-oriented components and research-oriented chess AI infrastructure.

### Project Philosophy

- **Open Development:** Build an extensible environment for chess software development.
- **Engine Independence:** Support integration with external chess engines.
- **Research-Oriented:** Explore evaluation, training, self-play, and intelligent decision-making.
- **Performance Awareness:** Use native components where they provide meaningful advantages.
- **Hardware Awareness:** Adapt computational workloads to available system resources.
- **Transparency:** Clearly distinguish implemented functionality from experimental and planned features.

---

## 🚀 Project Objectives

PyChess is developed around several interconnected objectives:

| Area | Objective |
|---|---|
| Chess Gameplay | Provide a desktop environment for playing chess. |
| Engine Integration | Connect and manage UCI-compatible chess engines. |
| Position Analysis | Explore position evaluation and candidate-move analysis. |
| Chess AI | Develop experimental intelligent chess systems. |
| Engine Research | Study search algorithms and evaluation methods. |
| Performance | Explore Python and native-language integration. |
| Developer Tools | Support debugging, diagnostics and customization. |
| Research Infrastructure | Develop reproducible evaluation and training workflows. |

---

## ✨ Features & Development Areas

> Feature availability depends on the current application build. Experimental and planned capabilities are identified separately.

### 1. Chess Gameplay

The gameplay layer focuses on the fundamental chess experience:

- Chessboard representation.
- Legal move handling.
- Position and game-state management.
- Move history.
- FEN-based position representation.
- PGN-oriented game records.

### 2. Chess Engine Integration

PyChess uses the Universal Chess Interface (UCI) as an important interoperability mechanism.

The engine architecture includes work on:

- External engine discovery.
- Engine registration and configuration.
- Engine process management.
- UCI communication.
- Position evaluation.
- Engine lifecycle management.
- Hardware-compatible engine selection.

**Engine ecosystem under development:**

- Stockfish
- Leela Chess Zero (Lc0)
- Berserk
- Obsidian
- RubiChess
- Clover
- Ethereal
- Fairy-Stockfish
- Fire
- Fruit

Engine availability depends on executable installation, platform compatibility, and successful UCI verification. Listing an engine does not mean its binary is bundled with PyChess.

### 3. Jarvis Chess Engine

**Jarvis** is the chess-engine development direction within PyChess.

Its objective is to develop an independent chess intelligence system rather than simply depending on external engines for every decision.

Research areas include:

- Position evaluation.
- Search algorithms.
- Strategic analysis.
- Move selection.
- Engine comparison.
- Evaluation calibration.
- Learning-oriented experiments.

### 4. Position & Strategic Evaluation

The evaluation research explores how a chess position can be represented numerically and assessed.

Areas of interest include:

- Material evaluation.
- Positional features.
- Opening, middlegame and endgame phases.
- Feature normalization.
- Centipawn-oriented evaluation.
- Evaluation comparison against reference engines.

### 5. PCP — PyChess Communication Protocol / Bridge

PCP is part of the project's engine-integration and research infrastructure.

Its intended role is to provide a structured bridge between PyChess components and external reference engines.

The broader research direction includes:

- Reference-engine integration.
- Engine communication.
- Position evaluation collection.
- Teacher-engine workflows.
- Dataset generation.
- Evaluation comparison.

### 6. Chess AI Research

PyChess explores multiple approaches to computational chess.

Research directions include:

- Neural-network-based position evaluation.
- Machine-learning experiments.
- Self-play.
- Dataset generation.
- Teacher-engine supervision.
- Strategic evaluation.
- Model inference optimization.

These are development and research areas, not claims that every listed AI technique is already implemented.

---

## 🧠 Technical Architecture

PyChess follows a layered development approach.

### Application Layer

Responsible for the user-facing chess experience and application workflows.

### Chess Core

Responsible for chess positions, move handling, game-state operations, and chess-related data.

### Engine Layer

Responsible for engine discovery, UCI communication, process management, and analysis integration.

### Intelligence Layer

Responsible for experimental evaluation systems, AI models, and research workflows.

### Native Performance Layer

The project explores native C++ and Rust components for performance-sensitive operations, with Python providing application-level integration.

### Data Layer

The architecture uses chess-related data formats and persistent application storage.

Relevant formats and technologies include:

- FEN
- PGN
- JSON
- SQLite
- Safetensors
- ONNX

The use of each format depends on the corresponding subsystem.

### Conceptual Architecture

```text
                  PyChess
                     |
          +----------+----------+
          |                     |
     Application UI         Developer Tools
          |                     |
          +----------+----------+
                     |
                 Chess Core
                     |
          +----------+----------+
          |                     |
      Engine Layer         Data Layer
          |                     |
     UCI / PCP Bridge       PGN / FEN
          |
     Intelligence Layer
          |
    +----+---------+
    |              |
  Jarvis       Teacher Engines
    |
    +----+---------+
         |
   Evaluation / Research
         |
   Native Performance Layer
         |
      C++ / Rust
```

This is a conceptual architecture diagram, not a guarantee that every component is already connected in the current public build.

---

## 🛠 Technology Stack

| Technology | Intended / documented role |
|---|---|
| Python | Primary application and development language |
| PySide6 | Desktop GUI |
| python-chess | Chess logic and UCI integration |
| Pygame | Audio and graphical subsystem support |
| NumPy | Numerical computation |
| Numba | CPU-oriented optimization experiments |
| PyTorch | Machine-learning experimentation |
| ONNX Runtime | Model inference experimentation |
| Safetensors | Model-weight storage |
| SQLite | Persistent structured storage |
| C++ | Native performance components |
| Rust | Additional native systems development |
| HTML / CSS / JavaScript | Project documentation website |

Not every dependency is required for every subsystem.

---

## 💻 Development Environment

The development environment has been tested with Python 3.12.10.

The project also uses a Windows-oriented development and packaging workflow.

### Developer Prerequisites

- Python 3.12 or a compatible project-supported version.
- Git.
- A code editor such as Visual Studio Code.
- C++ build tools for native development.
- Rust toolchain for Rust development.
- Platform-compatible chess engine binaries when required.

### Local Development

Clone the repository:

```bash
git clone https://github.com/RAJ0793/PyChess.git
```

Enter the project directory:

```bash
cd PyChess
```

Create a virtual environment:

```bash
python -m venv chessenv
```

Activate it on Windows:

```powershell
.\chessenv\Scripts\Activate.ps1
```

**Important:** The exact application dependency manifest and supported launch command should be published alongside the complete application source before documenting a universal installation procedure.

---

## 🖥 Platform & Hardware Direction

PyChess aims to support different hardware configurations.

Development considerations include:

- CPU capability detection.
- Hardware-aware engine selection.
- Memory-conscious execution.
- Native component compatibility.
- Optional machine-learning dependencies.
- Graceful fallback when optional acceleration is unavailable.

The project explores Windows, Linux and macOS compatibility. Actual support depends on verified builds and platform-specific dependencies.

---

## 🧑‍💻 Developer Mode & Diagnostics

The documented Windows application architecture includes a developer mode.

Its intended development workflow includes:

1. Enable Developer Mode through application settings.
2. Restart PyChess.
3. Open the external source workspace.
4. Modify the relevant source files.
5. Restart the application or reload through the developer console.
6. Inspect runtime logs and verify the changes.

Documented diagnostic areas include:

- Developer Console.
- Runtime error logging.
- Engine communication telemetry.
- Hardware and memory telemetry.
- Recovery workflows.

The packaged application also documents process isolation between its host supervisor and editable application source.

---

## 🗺 Development Roadmap

PyChess is an evolving project.

### Core Application
- [ ] Complete public application source publication.
- [ ] Consistent application documentation.
- [ ] Reproducible installation workflow.
- [ ] Expanded automated testing.
- [ ] Cross-platform validation.

### Chess Engine
- [ ] Expand engine interoperability.
- [ ] Improve engine discovery and registration.
- [ ] Strengthen UCI integration.
- [ ] Improve analysis workflows.

### Jarvis Intelligence
- [ ] Continue independent evaluation development.
- [ ] Improve strategic position analysis.
- [ ] Develop evaluation calibration.
- [ ] Expand reference-engine comparisons.

### PCP & Research
- [ ] Improve teacher-engine integration.
- [ ] Develop reproducible dataset generation.
- [ ] Expand evaluation pipelines.
- [ ] Improve research tooling.

### Native Infrastructure
- [ ] Expand C++ integration.
- [ ] Develop Rust components.
- [ ] Improve hardware-aware execution.
- [ ] Validate performance across platforms.

---

## 🔐 Security & Quality

Reliability and security are important development priorities.

Areas requiring continued attention include:

- Secure update verification.
- Safe subprocess execution.
- Secure credential storage.
- Input validation.
- File-system path safety.
- Dependency management.
- Automated regression testing.
- Error reporting and diagnostic logging.

A historical static audit identified substantial security and maintainability issues. Those findings should be treated as remediation work until the relevant fixes have been independently verified.

**PyChess should not be considered production-ready solely because a feature is documented or present in an architectural design.**

---

## 📜 Licensing & Third-Party Engines

PyChess is intended to be developed as an open-source, non-commercial project.

Third-party chess engines, libraries, datasets, model weights, and other resources retain their respective licenses and usage conditions.

Before distributing any third-party binary or dataset, verify:

- Original license.
- Redistribution permissions.
- Attribution requirements.
- Source-code availability requirements.
- Platform-specific distribution conditions.

The repository's definitive license should be published in a dedicated `LICENSE` file.

---

## 🤝 Contributing

Contributions, bug reports, technical discussions, and development suggestions are welcome.

Before submitting a contribution:

1. Review the existing project structure.
2. Identify the relevant subsystem.
3. Keep changes focused.
4. Avoid introducing unnecessary dependencies.
5. Test the affected functionality.
6. Document new functionality and limitations.

For bugs and feature suggestions:

[Open a GitHub Issue](https://github.com/RAJ0793/PyChess/issues)

---

## 👨‍💻 Developer

**Created and maintained by RAJ0793**

- GitHub: [@RAJ0793](https://github.com/RAJ0793)
- Repository: [RAJ0793/PyChess](https://github.com/RAJ0793/PyChess)

---

## ⭐ Support the Project

If you find PyChess interesting, consider:

- Starring the repository.
- Reporting bugs.
- Suggesting improvements.
- Contributing code.
- Sharing the project with chess and programming enthusiasts.

Every contribution helps improve the project.

---

<p align="center">
  <strong>PyChess — Built to Play. Designed to Think.</strong>
</p>

<p align="center">
  An evolving journey into chess software, engine development and artificial intelligence.
</p>
