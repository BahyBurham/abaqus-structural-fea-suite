# Structural Finite Element Analysis (FEA) Suite — `SIMULIA Abaqus`

![CAE](https://img.shields.io/badge/CAE-SIMULIA_Abaqus-1E3A8A?style=flat-square&logo=dassaultsystemes)
![Analysis](https://img.shields.io/badge/Analysis-Static_Structural_%7C_Beam_%7C_Axisymmetric-0284C7?style=flat-square)
![Validation](https://img.shields.io/badge/Validation-Analytical_Theory_Cross--Checked-10B981?style=flat-square)

> **Author:** Bahy Burham — *Mechatronics Engineering, Sakarya University of Applied Sciences (SUBÜ)*

---

## Overview

A curated collection of **Finite Element Analysis (FEA)** structural engineering case studies modeled, meshed, and solved in **SIMULIA Abaqus CAE**, covering **space-frame steel truss structures**, **heavy 3D tower crane load-path simulations**, and **2D axisymmetric high-pressure vessel mechanics** validated against closed-form elasticity equations.

---

## Summary of FEA Case Studies

| Case Study | Element / Modeling Formulation | Material Properties | Applied Loading & BCs | Key Numerical & Analytical Results |
| :--- | :--- | :--- | :--- | :--- |
| **1. 6-Meter Steel Truss Tower** | `Beam` (`L-Profile` $0.1 \times 0.1\text{ m}$), `433` elements (`0.1 m` mesh seed) | Structural Steel ($E = 200\text{ GPa}$, $\nu = 0.29$) | `10,000 N` (`1,000 kg`) vertical load across 4 nodes; pinned + roller base supports | $\sigma_{\text{Von Mises, max}} = 17.86\text{ MPa}$ (well below yield); $u_{\max} = 4.75\text{ mm}$ |
| **2. 3D Tower Crane Structure** | 3D `Beam` (`L-Profile`), `1,068` elements, `973` nodes | Structural Steel ($E = 200\text{ GPa}$, $\nu = 0.30$) | Four `-100 kN` hoist cable loads + two `+100 kN` counterweight reaction forces | Full nodal Von Mises stress & 3D jib deflection distribution under `400 kN` hoisting load |
| **3. High-Pressure Spherical Vessel** | `2D Planar Deformable` — **Axisymmetric** Solid Homogeneous | Structural Steel ($E = 200\text{ GPa}$, $\nu = 0.29$) | `100 MPa` uniform internal pressure + symmetry axis boundary constraints | Inner-wall Von Mises peak matches theoretical thin-wall hoop stress $\sigma = \frac{Pr}{2t} = 500\text{ MPa}$ |

---

## Visual Simulation Results

### Case 1: 6m Steel Truss Tower (`433` Beam Elements)
| Finite Element Mesh | Von Mises Stress Contour (`17.86 MPa` Max) | Displacement Magnitude (`4.75 mm` Max) |
| :---: | :---: | :---: |
| <img src="./case1_truss_tower/images/Mesh.png" width="280" /> | <img src="./case1_truss_tower/images/visual s.png" width="280" /> | <img src="./case1_truss_tower/images/visual u.png" width="280" /> |

### Case 2: 3D Tower Crane (`1,068` Elements, `973` Nodes)
| 3D Crane Assembly Geometry | Applied Cable & Counterweight Loads |
| :---: | :---: |
| <img src="./case2_tower_crane/images/Assembly.png" width="430" /> | <img src="./case2_tower_crane/images/Assembly 2.png" width="430" /> |

### Case 3: `100 MPa` Spherical Pressure Vessel (Axisymmetric Validation)
| `100 MPa` Internal Pressure BC | Axisymmetric Mesh Discretization |
| :---: | :---: |
| <img src="./case3_spherical_pressure_vessel/images/load.png" width="430" /> | <img src="./case3_spherical_pressure_vessel/images/mesh.png" width="430" /> |

---

## Repository Structure

```text
abaqus-structural-fea-suite/
├── case1_truss_tower/                  # 6m Steel Truss FEA report & Von Mises/displacement plots
├── case2_tower_crane/                  # 1,068-element Tower Crane .inp solver deck, report & plots
├── case3_spherical_pressure_vessel/    # 100 MPa Axisymmetric Pressure Vessel report & mesh plots
├── models_rescued_from_temp/           # Native Abaqus CAE (.cae) & solver (.inp) model archive
└── README.md
```
