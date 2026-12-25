# Improved Design of a Shell and Tube Heat Exchanger

**Heat and Mass Transfer (ME-318) Complex Engineering Problem**
Department of Mechanical Engineering, NED University of Engineering & Technology (Batch 2023-2027)

A study of a steam-to-water shell and tube heat exchanger at Artistic unit-05, which heats generator
jacket water for absorption chillers, followed by a proposed redesign with reference to TEMA standards.

## Workflow

```mermaid
flowchart LR
    A[Site data] --> B[Current effectiveness] --> C[NTU and area] --> D[Redesign: tube count and shell size] --> E[TEMA classification] --> F[Counter-flow comparison and MATLAB plot]
```

## Installed vs proposed design

| Parameter | Installed | Proposed |
|---|---|---|
| Effectiveness | 65 % | 82 % |
| Number of tubes | 8 | 16 |
| Heat transfer area | 0.875 m² | 1.75 m² |
| NTU | 1.25 | 2.59 |
| Capacity ratio | 0.25 | 0.254 |
| Cold water in / out | 71 / 85 °C | 65 / 85 °C |
| Steam in / out | 155 / 100 °C | 165 / 100 °C |

## Proposed geometry
- TEMA type **BEU**, class **C**
- 2 tube passes, triangular pitch (pitch/diameter = 1.25)
- Tube outer diameter 19.05 mm, tube length 1.83 m
- Bundle diameter 125 mm, shell inside diameter 137 mm

## Methods
Effectiveness-NTU, LMTD with correction factor, tube bundle correlation, and a MATLAB temperature
distribution plot.

## Limitations and open issues
The results above are as stated in the report and need revision before design use:
- A water flow of 193 m³/h is about 53.5 kg/s, but the calculations use 6.5 to 6.7 kg/s.
- The proposed-design temperatures do not satisfy the energy balance between steam and water.
- The tube count formula gives about 16.6 tubes, so 16 is slightly short.
- The counter-flow LMTD and length calculation, and the plot inputs, need rechecking.
- The overall heat transfer coefficient is assumed unchanged.

## Repository contents
- `HMT_CEP_Report_updated.pdf`: full report

## Team
| Member | Contribution |
|---|---|
| Muhammad Yasin | Heat transfer calculations and report compilation |
| Inam Ullah | Site visit coordination and literature review |
| Muhammad Wasif | Verification of calculations |
| Muhammad Taha | Counter-flow model and MATLAB scripts |

**Instructor:** Prof. Dr.-Ing. Usman Allauddin
