# Changelog

## v0.6.5 — 2026-12-22

- READMEs rewritten: shorter and simpler, one diagram, fewer badges.
- Animated demo (`assets/demo.gif`, `assets/demo.tr.gif`, ~430 KB each):
  requirements → sketch → 3D model → stress analysis → release of the
  MB001 bracket. Start-up reading unchanged.

## v0.6.4 — 2026-12-22

- `rules/07-analysis.md` (ANA-01…07): optional strength (FEA) and flow (CFD)
  analysis, only when the user chooses it; hand check first, result checks,
  tools and community MCP servers. `requirements.md` gets an Analysis row.
- Start-up reading: one index row in `rules/README.md` (~25 tokens).

## v0.6.3 — 2026-11-30

- build123d listed as code-based CAD (`rules/06`, READMEs, `llms.txt`).
- CONTRIBUTING: a new rule line only with evidence that an AI got it wrong
  without it (issue #1). Start-up reading unchanged.

## v0.6.2 — 2026-11-26

- DFM-16: FDM screws M5 and smaller get no modelled thread; the AI asks once
  (clearance hole such as M3 → 3.2 mm, tap after print, or heat-set insert)
  and records it in `requirements.md`. Start-up reading unchanged.

## v0.6.1 — 2026-11-26

Lower token use (start-up reading about 20 % smaller):
- Sub-agents only for the reviews; Designer work stays in the main session.
- CAD access check and MCP list moved from AGENTS.md to
  `rules/06-cad-access.md` (CAD-01…06), opened only after question 6.
- ROLES.md: ASCII flow replaced by one line (diagram is in the README).

## v0.6.0 — 2026-11-26

- Example: the bracket model also in JSCAD / JavaScript
  (`cad/mb001_bracket.js`, `npm run build` writes STL).
- CI: the JSCAD model is built on Windows, macOS and Linux.
- AGENTS.md, READMEs, `llms.txt`: JSCAD listed as code-based CAD.
- `.gitignore`: example model outputs and `node_modules/`.
- Fixes: prototype `material` is the print material (AGENTS.md question 4);
  ROLES.md G0 list matches the tool; example review F-001 fix and envelope
  now match the model; CONTRIBUTING notes the example models.

## v0.5.1 — 2026-11-26

- AGENTS.md: Git is optional; the AI never commits or pushes unless the
  user asks. READMEs: ZIP download, works as a plain local folder.
- CI: macOS installs `openscad@snapshot` (Homebrew disabled the stable
  cask); `actions/checkout@v5`, `actions/setup-python@v6`.

## v0.5.0 — 2026-11-26

- Example: the bracket model also in OpenSCAD (`cad/mb001_bracket.scad`).
- AGENTS.md: OpenSCAD listed as code-based CAD (no MCP needed).
- CI: tests on Windows, macOS and Linux; the OpenSCAD model is built on all three.
- READMEs: platform badge, OpenSCAD in the CAD table.

## v0.4.1 — 2026-11-26

- ROL-09: one session per project. The AI never opens a new chat or
  session by itself; sub-agents inside the session may do Designer and
  Reviewer work. AGENTS.md, ROLES.md (ROL-06) and READMEs updated.
- README (EN + TR): banner, badges, diagrams for roles in one session,
  a sample session, revisions and the product tree; sample tool output.

## v0.4.0 — 2026-11-26

**Fixes**
- Changing a requirement field (phase, units, tolerance standard, process,
  target process, material) after G0 resets all approvals and reviews.
- Files are hashed at RELEASE; `check` and `next` report later changes,
  additions or deletions (REV-04).
- `promote` clears the prototype material, so G0 asks for the final one.

**New**
- `project/bom.csv` and `cadctl.py bom`: parts list check, product tree,
  buy-list totals, `--mermaid` diagram. `check` also validates the BOM.
- Prototype test plan in `requirements.md`; MAT-08 (prototype keeps all
  interfaces of the final part).
- Example: `bom.csv`, filled test plan, simplified CadQuery model.
- `CLAUDE.md`, `GEMINI.md` (point to AGENTS.md), `.gitattributes`;
  `llms.txt` updated.
- Interference and assembly checks: TOL-09 (static interference), TOL-10
  (motion clearance), TOL-11 (worst-case gap), DFM-05 (assembly access and
  order), DFM-06 (wrong-way assembly); ROL-08 fixes which reviewer checks
  what, and no PASS without the CAD interference result.

## v0.3.0 — 2026-11-26

- CAD access check (AGENTS.md section 5): after the user names the CAD
  program, the AI checks its own MCP tools; if none, it shows known MCP
  servers and asks before any setup. Rule AI-06.
- Known MCP servers listed for Fusion, Inventor, SolidWorks, CATIA V5,
  Onshape, FreeCAD (not tested by this repo).
- `project/cad/` for model scripts.
- README: workflow flowchart (Mermaid).

## v0.2.0 — 2026-11-25

- Two independent design reviewers: function and DFM (ROL-06).
  Production needs both PASS; prototype needs at least one; any FAIL blocks G1.
- Manager checks requirements against review reports before G1 (ROL-07).
- `review design` replaced by `review function` and `review dfm`
  (state field `reviews.design` → `reviews.function`, `reviews.dfm`).
- Python 3.10+ (3.9 is not available on the CI Ubuntu image).

## v0.1.0 — 2026-11-25

First version.

- `AGENTS.md`, `llms.txt`, `ROLES.md` (Manager / Designer / Reviewer; G0, G1, RELEASE).
- Optional FDM prototype phase (`P01`…) before production (`R01`…).
- Rules: MAT, TOL, DFM (FDM, SLA/SLS, CNC, sheet metal), DWG, REV, AI.
- `project/` template: `workflow-state.json`, `requirements.md`.
- `scripts/cadctl.py`: `status`, `next`, `check`, `set`, `approve`, `review`,
  `block`, `bump`, `promote`, `name`; tests in `tests/`.
- Example `MB001-wall-bracket`.
- CI: tests on Linux/Windows and link check.
