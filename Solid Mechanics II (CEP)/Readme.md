# Beam Bending Analysis (SM-II OEL)

Analysis, SolidWorks simulation and experimental verification of a simply supported rectangular beam under an off-centre point load.

**Department of Mechanical Engineering, NED University of Engineering and Technology** (Batch 2023–2027)

## Objectives
- Choose beam cross-section dimensions to improve flexural rigidity
- Measure deflection at two off-centre load positions using a dial gauge
- Simulate both load cases in SolidWorks
- Compare experimental and theoretical Young's modulus

## Setup
| Parameter | Value |
|---|---|
| Beam length / span | 500 mm / 400 mm |
| Width × thickness | 26.1 mm × 6.1 mm |
| Second moment of area | 493.68 mm⁴ |
| Loads | 10 to 60 N |
| Load position from left support | 180 mm (left case), 220 mm (right case) |

## Theory
Deflection at the load point: `δ = P a² b² / (3 E I L)`

## Results
| Load position | Average experimental E | Error from 200 GPa |
|---|---|---|
| Left (a = 180 mm) | 175.18 GPa | 12.41% |
| Right (a = 220 mm) | 193.23 GPa | 3.39% |

## Tools
SolidWorks (simulation), MATLAB (load vs. deflection plots), MDSolids (shear force and bending moment diagrams)

## Files
- `SM-II_OEL.pdf`: full report

## Team
| Name | Roll No. |
|---|---|
| Ammad Ali | ME-23061 |
| Wajih Raza Zaidi | ME-23058 |
| Saqib Adnan | ME-23060 |
| Muhammad Yasin | ME-23157 |

**Project advisor:** Sir Imran Sikandar
