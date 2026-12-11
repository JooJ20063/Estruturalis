# ESTRUTURALIS | Frame3D

**Three-Dimensional Structural Analysis Engine**

## Intellectual Property Notice

Copyright © 2026 TUVOQUE.

Frame3D is an original structural analysis technology developed by TUVOQUE as an integral component of the Estruturalis engineering software.

The original Frame3D implementation is intellectual property of TUVOQUE, subject to the rights of any third-party contributors and applicable third-party licenses. The underlying mathematical methods are not subject to this claim of ownership.

The open-source distribution of Frame3D is governed by the Apache License, Version 2.0. Open-source licensing does not constitute a transfer of intellectual property ownership.

---

## Technical Overview

The `frame3d` module of Estruturalis enables the structural analysis of spatial frames, consisting of three-dimensional structural members with six degrees of freedom per node.

This document describes the general operation of `frame3d`, its conventions, generated output files, adopted assumptions, and current technical limitations.


---

## 1. Purpose of the `frame3d` module

`frame3d` was developed to enable the analysis of three-dimensional structures composed of structural members, such as:

- spatial frames;
- three-dimensional beams;
- columns;
- structures subjected to loads in different directions;
- simplified building models.

Estruturalis currently focuses on academic and preliminary analysis, with an initial emphasis on reinforced concrete structures.

---

## 2. Enabling 3D analysis

To use the three-dimensional module, the model JSON file must contain:

```json
{
    "analysis_type": "frame3d"
}
```

When `analysis_type` is not specified, Estruturalis defaults to `frame2d` analysis.

---

## 3. Degrees of freedom per node

In `frame3d` models, each node has six degrees of freedom:

```text
ux, uy, uz, rx, ry, rz
```

Where:

| Degree of freedom | Description |
|---|---|
| `ux` | displacement along the global X axis |
| `uy` | displacement along the global Y axis |
| `uz` | displacement along the global Z axis |
| `rx` | rotation about the global X axis |
| `ry` | rotation about the global Y axis |
| `rz` | rotation about the global Z axis |

Thus, a structure with `n` nodes has:

```text
6 × n degrees of freedom
```

---

## 4. Nodes

Each 3D node must have `x`, `y`, and `z` coordinates.

Example:

```json
{
    "id": 1,
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
}
```

---

## 5. Elements

`frame3d` elements are spatial members connecting two nodes.

Example:

```json
{
    "id": 1,
    "node_i": 1,
    "node_j": 2,
    "material": 1,
    "section": 1,
    "kind": "frame3d"
}
```

Each element has 12 local degrees of freedom:

```text
[u, v, w, rx, ry, rz] at node i
[u, v, w, rx, ry, rz] at node j
```

---

## 6. Member local axes

Each member has a local coordinate system.

The local `x` axis is oriented from node `i` to node `j`.

The local `y` and `z` axes are automatically defined by Estruturalis based on the spatial orientation of the member.

Internal forces and moments are reported in the member's local coordinate system.

| Internal force or moment | Description |
|---|---|
| `normal` | local axial force |
| `shear_y` | shear force along the local y axis |
| `shear_z` | shear force along the local z axis |
| `torsion` | torsional moment about the local x axis |
| `moment_y` | bending moment about the local y axis |
| `moment_z` | bending moment about the local z axis |

Note: in three-dimensional models, the sign and local axis of an internal force or moment depend on the orientation of the member.

---

## 7. Materials

The material must specify at least the modulus of elasticity `E`.

Example:

```json
{
    "id": 1,
    "name": "concreto",
    "E": 30000000.0,
    "poisson": 0.2,
    "gamma": 25.0
}
```

| Field | Description |
|---|---|
| `E` | modulus of elasticity |
| `poisson` | Poisson's ratio |
| `G` | shear modulus, if specified directly |
| `gamma` | unit weight |

If `G` is not specified but `poisson` is provided, Estruturalis calculates:

```text
G = E / [2 × (1 + poisson)]
```

---

## 8. Cross-sections

For 3D elements, the cross-section may contain:

| Field | Description |
|---|---|
| `A` | cross-sectional area |
| `Iy` | second moment of area about the local y axis |
| `Iz` | second moment of area about the local z axis |
| `J` | torsion constant |
| `I` | second moment of area used for compatibility with 2D models |

Simplified example:

```json
{
    "id": 1,
    "name": "viga_25x50",
    "A": 0.125,
    "Iy": 0.0026041667,
    "Iz": 0.0006510417,
    "J": 0.001
}
```

---

## 9. Supports

In `frame3d`, supports may restrain any of the six degrees of freedom:

```json
{
    "node": 1,
    "ux": true,
    "uy": true,
    "uz": true,
    "rx": true,
    "ry": true,
    "rz": true
}
```

A three-dimensional fixed support restrains all degrees of freedom.

---

## 10. Nodal loads

3D nodal loads may include forces and moments:

```json
{
    "node": 2,
    "fx": 0.0,
    "fy": 0.0,
    "fz": -10.0,
    "mx": 0.0,
    "my": 0.0,
    "mz": 0.0
}
```

| Field | Description |
|---|---|
| `fx` | force along the global X axis |
| `fy` | force along the global Y axis |
| `fz` | force along the global Z axis |
| `mx` | moment about the global X axis |
| `my` | moment about the global Y axis |
| `mz` | moment about the global Z axis |

---

## 11. Distributed loads

Distributed loads may be defined in either the local or global coordinate system.

### 11.1 Local distributed load

```json
{
    "element": 1,
    "qx": 0.0,
    "qy": 0.0,
    "qz": -10.0,
    "coordinate_system": "local"
}
```

In this case, `qx`, `qy`, and `qz` are interpreted along the member's local axes.

### 11.2 Global distributed load

```json
{
    "element": 1,
    "qx": 0.0,
    "qy": 0.0,
    "qz": -10.0,
    "coordinate_system": "global"
}
```

In this case, the load is specified in the global coordinate system of the structure and internally converted to the member's local coordinate system.

---

## 12. Self-weight

Self-weight may be enabled in the model JSON file.

Example:

```json
{
    "self_weight": {
        "enabled": true,
        "load_case": "PP"
    }
}
```

For `frame3d` models, self-weight is applied as a global distributed load along the negative `Z` axis:

```text
qz = -gamma × A
```

| Term | Description |
|---|---|
| `gamma` | material unit weight |
| `A` | cross-sectional area |

---

## 13. Main results

After analysis, Estruturalis generates several files in the output directory.

The main files are:

```text
resultados.json
envoltoria_3d.json
envoltoria_3d.csv
resumo_envoltoria_3d.txt
deslocamentos_3d.csv
resumo_deslocamentos_3d.txt
dimensionamento_vigas_3d.csv
resumo_dimensionamento_vigas_3d.txt
pilares_3d.csv
resumo_pilares_3d.txt
memorial_3d.txt
estrutura_3d.png
deformada_3d.png
estrutura_3d_interativa.html
resumo_grafico_3d.txt
resumo_flechas.txt
```

---

## 14. Global 3D equilibrium

Estruturalis calculates the global equilibrium of the 3D structure.

The result appears in `resultados.json` under the following field:

```json
"equilibrium": {
    "sum_forces": {
        "fx": 0.0,
        "fy": 0.0,
        "fz": 0.0
    },
    "sum_moments": {
        "mx": 0.0,
        "my": 0.0,
        "mz": 0.0
    },
    "force_norm": 0.0,
    "moment_norm": 0.0,
    "tolerance": 0.0,
    "status": "OK"
}
```

The expected status for a consistent analysis is:

```text
OK
```

---

## 15. 3D internal force and moment envelope

The 3D envelope collects the critical internal forces and moments for each element.

It considers the following groups:

```text
normal
shear_y
shear_z
torsion
moment_y
moment_z
```

For each group, the following are recorded:

```text
minimum value
maximum value
maximum absolute value
governing case
governing component
governing element
```

Generated files:

```text
envoltoria_3d.json
envoltoria_3d.csv
resumo_envoltoria_3d.txt
```

---

## 16. Displacements and drift

The 3D displacement report calculates:

```text
maximum ux
maximum uy
maximum uz
maximum rx
maximum ry
maximum rz
resultant horizontal displacement
resultant translational displacement
resultant rotation
approximate story drift
```

Generated files:

```text
deslocamentos_3d.csv
resumo_deslocamentos_3d.txt
```

Drift is calculated by comparing nodes with identical `x,y` coordinates at consecutive `z` levels.

---

## 17. Preliminary 3D beam design

Estruturalis includes a preliminary design routine for 3D reinforced concrete beams.

Generated files:

```text
dimensionamento_vigas_3d.csv
resumo_dimensionamento_vigas_3d.txt
```

The routine:

- identifies elements classified as beams;
- excludes elements classified as columns;
- extracts `My` and `Mz` from the 3D envelope;
- performs separate uniaxial bending design about each of the two axes;
- applies preliminary minimum reinforcement requirements;
- records warnings and limitations.

Current assumptions:

```text
Mz uses h as the primary section depth
My uses b as the secondary resisting section depth
shear design is not performed
torsion design is not performed
anchorage is not checked
reinforcement detailing is not generated
```

This routine is preliminary and intended for academic use.

---

## 18. Critical 3D column report

Estruturalis also generates a report of critical internal forces and moments in 3D columns.

Generated files:

```text
pilares_3d.csv
resumo_pilares_3d.txt
```

The routine:

- identifies predominantly vertical elements;
- classifies these elements as columns;
- extracts `N`, `Vy`, `Vz`, `T`, `My`, and `Mz` from the envelope;
- identifies critical columns;
- calculates a preliminary screening index.

The preliminary index used is:

```text
|N|/Nmax + |My|/Mymax + |Mz|/Mzmax
```

This index is not a design code compliance check. It serves only to identify which columns should receive attention first.

---

## 19. Integrated 3D calculation report

The `memorial_3d.txt` file brings together the main analysis results:

```text
general information
global equilibrium
displacements and drift
3D internal force and moment envelope
preliminary 3D beam design
critical columns
generated files
technical limitations
```

This report is the recommended first file to review after a 3D analysis.

---

## 20. 3D visualizations

Estruturalis generates static graphics:

```text
estrutura_3d.png
deformada_3d.png
```

It also generates an interactive visualization:

```text
estrutura_3d_interativa.html
```

The HTML visualization allows the structure to be inspected in 3D within a web browser.

---

## 21. Execution examples

To analyze a 3D cantilever beam:

```bash
python app/main.py examples/viga_3d_console.json -o results/viga_3d_console
```

To analyze a simple 3D frame:

```bash
python app/main.py examples/portico_3d_simples.json -o results/portico_3d_simples
```

To run the 3D validation suite:

```bash
python scripts/validate_frame3d_examples.py
```

---

## 22. Current limitations

The `frame3d` module still has important limitations:

- does not perform complete column design;
- does not check `N + My + Mz` interaction;
- does not perform shear design for 3D beams;
- does not perform torsion design;
- does not generate final reinforcement detailing;
- does not replace professional engineering software;
- does not replace verification by a qualified professional;
- remains at an academic and preliminary stage of development.

---

## 23. Recommended use

`frame3d` is currently intended for:

- learning structural analysis;
- studying spatial frames;
- educational displacement verification;
- comparison against known solutions;
- generation of academic reports;
- computational experimentation.

Practical engineering use requires additional validation, review against applicable design standards, and verification by a qualified professional.

---

## 24. Future development

Planned developments include:

- additional validation against analytical cases;
- documentation of applicable design standards;
- shear and torsion reporting for 3D beams;
- preliminary column design;
- `N + My + Mz` interaction checks;
- preliminary reinforcement detailing;
- modules for slabs, walls, and foundations;
- experimental packaging with PyInstaller;
- minimum system requirements;
- a more user-friendly interface.