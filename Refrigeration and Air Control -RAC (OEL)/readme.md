<div align="center">

# ❄️ Cooling Tower Packing Fill from Soda Cans

**Fabrication, performance evaluation and CFD analysis**

Refrigeration & Air Conditioning · Open-Ended Lab
Department of Mechanical Engineering, NED University of Engineering & Technology

![MATLAB](https://img.shields.io/badge/MATLAB-Calculations-orange)
![SOLIDWORKS](https://img.shields.io/badge/SOLIDWORKS-CAD-red)
![ANSYS](https://img.shields.io/badge/ANSYS_Fluent-CFD-yellow)

<img src="images/setup.png" width="260" alt="Experimental cooling tower">

</div>

---

## 📌 Overview
An eco-friendly cooling tower fill was built from used soda cans, tested on a bench-top tower and studied
with CFD. The fill height is 10.5 in (half of the tower height).

## 📊 Experimental results

| Parameter | Value |
|---|---|
| Water inlet / outlet | 33.2 / 27.1 °C |
| Cooling range | 6.1 °C |
| Approach | 2.3 °C |
| Effectiveness | 72.62 % |
| Heat transfer (water side) | 1.06 kW |
| Packing pressure drop | 6.67 Pa |
| Air mass flow | 0.0189 kg/s |

## 🧮 MATLAB
MATLAB was used to process the averaged readings of three test runs. The script takes water and air
temperatures, make-up water levels, orifice pressure difference and psychrometric chart properties. It
calculates make-up water flow, air mass flow, evaporation rate, air enthalpy change, heat transfer, range,
approach, effectiveness and packing density.

## 🌀 CFD analysis (ANSYS Fluent)
The fill was modelled in SOLIDWORKS (5.5 × 4.5 × 10.5 in, cans of 2 in diameter), then prepared in
DesignModeler. A body of influence with 5 mm elements refines the mesh around the packing. The airflow run
uses the k-ω SST model with the energy equation, pressure inlet 190 Pa, pressure outlet 185 Pa, no-slip walls
and 100 iterations. Heat and mass transfer were studied with Species Transport (air and water vapour), using
a water vapour source and a negative energy source in the packing zone to represent evaporation.

| CAD model | Fluid domain | Mesh |
|:---:|:---:|:---:|
| <img src="images/cad.png" width="220"> | <img src="images/geometry.png" width="240"> | <img src="images/mesh.png" width="200"> |

### Velocity
| Away from centre | At centre |
|:---:|:---:|
| <img src="images/velocity_side.png" width="400"> | <img src="images/velocity_center.png" width="400"> |

Air accelerates in the gaps between the cans, with a peak of about 4.15 m/s.

### Pressure
| Away from centre | At centre |
|:---:|:---:|
| <img src="images/pressure_side.png" width="400"> | <img src="images/pressure_center.png" width="400"> |

### Streamlines
<div align="center"><img src="images/streamlines.png" width="560"></div>

Flow separation and wakes behind the cans increase mixing.

### Heat and mass transfer
| Air mass fraction | Temperature |
|:---:|:---:|
| <img src="images/mass_fraction.png" width="400"> | <img src="images/temperature.png" width="400"> |

The air mass fraction is lower below the packing, showing added water vapour. The temperature plot shows cooling from bottom to top.

##  Limitations
- The CFD pressure difference is an imposed boundary condition, so it is not a predicted or validated value.
- The pressure contours indicate flow from top to bottom, while the temperature discussion takes air in at the bottom.
  The boundary conditions need to be checked.
- The air-side heat gain (about 0.26 kW) does not match the water-side value (1.06 kW).
- The packing density (77 m⁻¹) appears to use 2 in as the can radius instead of the diameter.

## 📁 Contents
- `RAC-OEL(Cooling_Tower_Report_updated).pdf`: full report
- `images/`: figures used in this README

## 👥 Group A2 (Batch 2023-2027)
Muhammad Yasin · M. Usman · Ammad Ali · Reyan Rashid

**Instructor:** Miss Amber Fishan, Assistant Professor
