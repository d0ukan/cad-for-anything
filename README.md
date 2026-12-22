<p align="center">
  <img src="assets/banner.svg" alt="CAD for Anything: design mechanical parts with any AI and any CAD program" width="100%">
</p>

<p align="center">
  <b>English</b> · <a href="README.tr.md">Türkçe</a>
</p>

<p align="center">
  <a href="https://github.com/d0ukan/cad-for-anything/actions/workflows/ci.yml"><img src="https://github.com/d0ukan/cad-for-anything/actions/workflows/ci.yml/badge.svg" alt="ci"></a>
  <img src="https://img.shields.io/badge/version-v0.6.5-1d4f7a" alt="version v0.6.5">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555" alt="Windows, macOS, Linux">
</p>

<p align="center">
  <b>Design a mechanical part step by step with any AI and any CAD program.</b><br>
  3D printing · CNC · sheet metal. No install, no account.
</p>

<p align="center">
  <img src="assets/demo.gif" alt="Demo: requirements, sketch, 3D model, stress analysis and release of a wall bracket" width="100%">
  <br><sub>Example: the wall bracket from <a href="examples/MB001-wall-bracket/README.md">examples/MB001</a>. Analysis is optional.</sub>
</p>

## 🚀 Quick start

1. Click **Use this template** or download the ZIP (Git is not required).
2. Give the folder or the repo link to any AI chat and say:
   *"I want to design a part with this."*
3. Answer a few short questions. The AI guides you; you approve every step.

## ✨ What you get

- 💬 **Short questions, in order.** The AI writes them into `project/requirements.md`.
- 🖨️ **Optional 3D-print prototype first** (`P01`, `P02` …), then the real part (`R01`).
- 🔍 **Two independent reviews:** does it work, and can it be made?
- 🚦 **You approve three gates:** requirements → design → release files.
- 🧮 **Optional analysis:** hand check, FEA (strength) or CFD (flow), only if you want it.
- 🔒 **Locked release files** with names, revisions and a parts list.
- 💸 **Low token use:** the AI reads three short files at start and opens the rest only when needed.

## 🗺️ How it works

```mermaid
flowchart LR
    A([💬 Questions]) --> G0{{G0 ✔}}
    G0 --> D[📐 Design]
    D --> R[🔍 Reviews]
    R -- fix --> D
    R --> G1{{G1 ✔}}
    G1 --> E[📦 Export]
    E --> REL{{RELEASE ✔}}
    REL -- prototype failed --> D
    classDef gate fill:#ffcc4d,stroke:#b38600,color:#000
    class G0,G1,REL gate
```

Everything happens in **one chat**. The AI never opens new chats and never
commits unless you ask. Details: [AGENTS.md](AGENTS.md) · [ROLES.md](ROLES.md).

## 🔌 Works with your CAD

| CAD program | How the AI helps |
| :--- | :--- |
| Fusion · Inventor · SolidWorks · CATIA · Onshape · FreeCAD | 🔌 Models directly through an MCP server if you have one, otherwise 📝 step-by-step instructions |
| [CadQuery](https://github.com/CadQuery/cadquery) · [build123d](https://github.com/gumyr/build123d) · [OpenSCAD](https://openscad.org) · [JSCAD](https://github.com/jscad/OpenJSCAD.org) | 🐍 Writes and runs the model as code (see the [example](examples/MB001-wall-bracket/README.md)) |
| Anything else | 📝 Step-by-step instructions; you send screenshots or files back |

More: [CAD access](rules/06-cad-access.md) · [analysis tools](rules/07-analysis.md).

## 🛠️ Helper tool (optional)

Python 3.10+, no dependencies.

```
python scripts/cadctl.py next     # what to do now
python scripts/cadctl.py status   # project state
python scripts/cadctl.py check    # release files OK?
python scripts/cadctl.py bom      # parts list as a tree
```

## 📁 Files

| Path | What |
| :--- | :--- |
| `AGENTS.md` | Start here (for the AI) |
| `ROLES.md` | Roles and gates |
| `rules/` | Short rules with IDs, opened only when needed |
| `project/` | Your project: requirements, parts list, models, release files |
| `examples/` | A finished example |
| `scripts/cadctl.py` | Helper tool |

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md). MIT license.
