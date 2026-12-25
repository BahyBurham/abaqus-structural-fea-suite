# Structural Finite Element Analysis (FEA) Suite — `SIMULIA Abaqus`

![CAE](https://img.shields.io/badge/CAE-SIMULIA_Abaqus_%2B_Python_Scripting-1E3A8A?style=flat-square&logo=dassaultsystemes)
![Analysis](https://img.shields.io/badge/Analysis-Multi--Body_Coupled_3D_%7C_C3D10_%7C_Beam_%7C_Axisymmetric-0284C7?style=flat-square)
![Validation](https://img.shields.io/badge/Validation-Analytical_Theory_%26_Safety_Factor_Verified-10B981?style=flat-square)

> **Author:** Bahy Burham — *Department of Mechatronics Engineering, Sakarya University of Applied Sciences (SUBÜ)*

---

## Overview

A comprehensive suite of **Finite Element Analysis (FEA)** structural simulations modeled, meshed, and solved in **SIMULIA Abaqus CAE** (including **automated Python Abaqus CAE scripting**), spanning **34-instance coupled multi-material robotic assemblies**, **quadratic `C3D10` machine components**, **1,068-element 3D tower cranes**, **space-frame steel trusses**, and **2D axisymmetric high-pressure vessels** cross-checked against closed-form elasticity theory.

---

## Summary of FEA Benchmarks

| Case Study | Modeling & Mesh Formulation | Materials | Loading & Boundary Conditions | Key Stress, Deflection & Safety Results |
| :--- | :--- | :--- | :--- | :--- |
| **1. 34-Instance Robotic Wrist Exoskeleton** | 34 coupled 3D parts + individual `C3D10` (`7,467–28,706` elems/part), Python-scripted | Steel ($210\text{ GPa}$), Al 6061-T6 ($S_y=276\text{ MPa}$), ABS, Neoprene | $5\text{ N}\cdot\text{m} + 50\text{ N}$ shaft torque; $200\text{ N}$ hard-stop impact; fixed `P26` feet | Full Assembly: **`11.35 MPa`** (`0.15 mm`); Shaft `SF = 8.92`; Stop Arm `SF = 6.29` |
| **2. 6-Meter Steel Truss Tower** | `Beam` (`L-Profile` $0.1\times0.1\text{ m}$), `433` elements | Structural Steel ($E=200\text{ GPa}$, $\nu=0.29$) | `10,000 N` (`1,000 kg`) across 4 nodes; pinned + roller base | $\sigma_{\text{Von Mises, max}} = 17.86\text{ MPa}$; $u_{\max} = 4.75\text{ mm}$ |
| **3. 3D Tower Crane Structure** | 3D `Beam` (`L-Profile`), `1,068` elements, `973` nodes | Structural Steel ($E=200\text{ GPa}$, $\nu=0.30$) | Four `-100 kN` hoist loads + two `+100 kN` counterweight forces | Full 3D nodal Von Mises stress & jib deflection under `400 kN` load |
| **4. `100 MPa` Spherical Vessel** | `2D Planar Deformable` — **Axisymmetric** Solid | Structural Steel ($E=200\text{ GPa}$, $\nu=0.29$) | `100 MPa` uniform internal pressure + symmetry BCs | Inner-wall Von Mises matches analytical $\sigma = \frac{Pr}{2t} = 500\text{ MPa}$ |

---

## Visual Simulation Results

### Case 1: 34-Instance Coupled Robotic Exoskeleton & `C3D10` Component FEA
| 34-Instance Coupled Assembly Von Mises (`11.35 MPa`) | Critical Load-Bearing Components (`P06`, `P07`, `P17_A/B`) |
| :---: | :---: |
| <img src="./case4_wrist_rehab_full_assembly/images/01_App_FullAssembly_VonMises.png" width="430" /> | <img src="./case4_wrist_rehab_full_assembly/images/Fig_4_3c_Secondary_FEA_Clean.png" width="430" /> |

### Case 2: 6m Steel Truss Tower (`433` Beam Elements)
| Finite Element Mesh | Von Mises Stress (`17.86 MPa`) | Displacement (`4.75 mm`) |
| :---: | :---: | :---: |
| <img src="./case1_truss_tower/images/Mesh.png" width="280" /> | <img src="./case1_truss_tower/images/visual s.png" width="280" /> | <img src="./case1_truss_tower/images/visual u.png" width="280" /> |

### Case 3: 3D Tower Crane (`1,068` Elements) & Case 4: `100 MPa` Pressure Vessel
| 3D Tower Crane Assembly & Loads | `100 MPa` Axisymmetric Pressure Vessel Mesh |
| :---: | :---: |
| <img src="./case2_tower_crane/images/Assembly.png" width="430" /> | <img src="./case3_spherical_pressure_vessel/images/mesh.png" width="430" /> |

---

## Repository Structure

```text
abaqus-structural-fea-suite/
├── case4_wrist_rehab_full_assembly/    # 34-instance coupled .cae, Python automation script & contour plots
├── case1_truss_tower/                  # 6m Steel Truss FEA report & Von Mises/displacement plots
├── case2_tower_crane/                  # 1,068-element Tower Crane .inp solver deck, report & plots
├── case3_spherical_pressure_vessel/    # 100 MPa Axisymmetric Pressure Vessel report & mesh plots
├── models_rescued_from_temp/           # Native Abaqus CAE (.cae) & solver (.inp) model archive
└── README.md
```
