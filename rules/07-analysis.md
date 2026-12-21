# Analysis (optional): strength and flow

Open only if the user asks for analysis or wrote it in `requirements.md`.

- **ANA-01** — Analysis is the user's choice. Never run it by default and
  never for every change. Record the choice in `requirements.md` → Loads →
  Analysis: none, hand check (AI-03), FEA or CFD.
- **ANA-02** — Hand check first: one load case, formula, inputs, stress,
  deflection, safety factor (MAT-06). Go to FEA only if the shape is too
  complex for a formula or the user wants it.
- **ANA-03** — FEA: linear static is enough for most parts. Use the user's
  tool (table below). Never install anything without the user's yes (CAD-03).
- **ANA-04** — Check every FEA result: units (mm, N, MPa), supports and
  load faces as in the real part, mesh refined once (result changes
  < 10 %), within ~30 % of the hand check. A stress peak at a sharp corner
  or a fixed point is usually not real; read it a few elements away.
- **ANA-05** — FDM parts are not isotropic: across the layers, use about
  half the datasheet strength (DFM-12). Treat FEA on prints as a rough guide.
- **ANA-06** — CFD (air, water, heat flow) only when flow is a requirement
  (fan, duct, drone, cooling). It is expert work: state the limits and ask
  the user before starting.
- **ANA-07** — Write the result in `review.md`: method, load case, max
  stress, deflection, safety factor, tool. Analysis does not replace the
  prototype test or the release review.

Tools. MCP servers are community projects, young and **not tested by this
repo**; check the project before installing it.

| Need | In the CAD program | Free / code | MCP (community) |
| :--- | :--- | :--- | :--- |
| FEA | Fusion Simulation, SolidWorks Simulation, Inventor Stress Analysis, Onshape Simulation | FreeCAD FEM (CalculiX, built in); Python: [pyccx](https://github.com/drlukeparry/pyccx) (Gmsh + CalculiX) | [matthew018987/free-cad-mcp](https://github.com/matthew018987/free-cad-mcp) (FreeCAD FEM), [carlomontec/calculix-mcp-rs](https://github.com/carlomontec/calculix-mcp-rs) (CalculiX models) |
| CFD | Autodesk CFD, SolidWorks Flow Simulation | FreeCAD [CfdOF](https://github.com/jaheyns/CfdOF) (OpenFOAM) | OpenFOAM MCP servers exist but are early; prefer CfdOF |
