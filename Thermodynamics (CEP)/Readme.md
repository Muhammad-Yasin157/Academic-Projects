# Thermodynamic Analysis of a Jenbacher J320 GS-D25 Gas Engine

Complex Engineering Problem (Thermodynamics-II, ME-231), Department of Mechanical Engineering,
NED University of Engineering & Technology, Karachi.

The case study is the gas engine used for power generation at Afroze Textile Industries (Pvt.) Ltd., Karachi.

## Scope
- Air-standard Otto cycle model (state points, heat, work, efficiency, MEP)
- First-law and second-law (exergy) analysis
- Comparison with manufacturer data for the JGS/JMS 320 GS-B.L variant
- Waste heat recovery discussion and recommendations

## Inputs
| Parameter | Value |
|---|---|
| Intake state (T1, P1) | 35 °C, 101.325 kPa |
| Exhaust temperature, used as T4 | 520 °C |
| Compression ratio, k | 12.5, 1.4 |
| Source and sink temperature | 2200 °C (assumed), 25 °C |

## Key results
| Quantity | Ideal cycle | Actual (data sheet) |
|---|---|---|
| Thermal efficiency | 63.59 % | 42.01 % (brake) |
| Second-law efficiency | 72.31 % | 47.77 % |
| Mean effective pressure | 7.57 bar | 16.78 bar |

Heat input is 956.38 kJ/kg, net work 608.15 kJ/kg and exergy destruction 232.93 kJ/kg.

## Limitations
- "Actual" values come from a data sheet, not from on-site measurements, and the data-sheet variant differs from the observed engine.
- The recorded exhaust temperature is used as the ideal state-4 temperature.
- Constant specific heats and an assumed source temperature are used.

## Repository contents
- `Thermodynamics_CEP_updated.pdf`: full report. The MATLAB script is listed in Appendix A.

## Team (Batch 2023)
| Member | Role |
|---|---|
| Muhammad Yasin | Cycle calculations |
| Inam Ullah | Facility lead and report compilation |
| Muhammad Wasif | Engine data and specifications |
| Muhammad Taha | Project management and data collection |
