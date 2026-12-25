
# Leather Tanning Drum Vibration Analysis

A Mechanical Vibrations Complex Engineering Problem (CEP) examining the vibration behavior of a belt-driven wooden leather tanning drum at MECWEST Safety Pakistan.

**Course:** ME-436 Mechanical Vibrations  
**Institution:** NED University of Engineering and Technology  
**Group:** C9  
**Report year:** November 2026

## Project Overview

The project combines analytical vibration analysis, finite-element simulation, and field measurements to evaluate the machine and its support structure.

The selected system is a horizontal wooden tanning drum driven by a 1440 rpm electric motor through three V-belts. The drum, bearing pedestals, and motor are supported by four steel legs mounted in a pit.

## Objectives

- Develop a 2-degree-of-freedom lumped-parameter model of the drum and motor.
- Determine natural frequencies, mode shapes, forced response, and magnification factors.
- Measure vibration displacement, velocity, and acceleration at the drum housing and motor.
- Build a SOLIDWORKS frequency and harmonic-vibration model.
- Perform mesh convergence and damping studies.
- Compare analytical, numerical, and measured results.
- Recommend engineering actions to reduce vibration risk.

## Repository Contents

- `MC CEP.pdf` - Complete project report.
- `calculation(1).pdf` - Hand calculations for the 2-DOF model and equations of motion.
- `README.md` - Project overview and summary.

## Analytical Model

The system is modeled as two vertical masses:

- $m_1 = 280$ kg: drum and process load
- $m_2 = 30$ kg: motor and pulley

The four support legs are represented by axial springs. The motor leg is divided into upper and lower segments, while three V-belts are represented by an additional equivalent stiffness.

The equations of motion are written as:

$$
[M]\{\ddot{x}\}+[K]\{x\}=\{F(t)\}
$$

The primary analytical results are:

| Quantity | Analytical Result |
|---|---:|
| Operating speed | 1440 rpm / 24 Hz |
| First vertical natural frequency | 448.1 Hz |
| Second vertical natural frequency | 1437.6 Hz |
| Drum forced amplitude at 24 Hz | $1.11 \times 10^{-7}$ m |
| Motor forced amplitude at 24 Hz | $3.18 \times 10^{-7}$ m |
| Drum magnification factor | 1.003 |
| Motor magnification factor | 1.001 |

The analytical response is quasi-static because the operating speed is far below the vertical natural frequencies.

## SOLIDWORKS Simulation

The numerical model used:

- Four SHS 100 x 100 x 6 mm steel legs
- AISI 1020 steel, $E = 200$ GPa
- Fixed leg bases
- Rigid remote masses for the drum and motor
- Solid tetrahedral elements
- A frequency study and linear dynamic harmonic study
- Modal damping ratios of 0.1% and 5%

### Mesh Convergence

| Mesh | Element Size | Vertical Mode |
|---|---:|---:|
| Coarse | 31.3-62.5 mm | 446.66 Hz |
| Default | 31.3 mm | 439.03 Hz |
| Fine | 15.6 mm | 437.61 Hz |

The fine mesh changed the result by only 0.32% from the default mesh and was used for the harmonic analysis.

### Numerical Results

- Converged vertical natural frequency: 437.61 Hz
- Difference from analytical result: 2.3%
- Lateral sway modes: approximately 65.7 Hz and 67.0 Hz
- Torsional mode: approximately 226 Hz
- Maximum stress at 24 Hz: 4.93 kPa
- Maximum stress at vertical resonance: 8.06 kPa

## Experimental Measurements

Vibration was recorded with a smartphone vibration-meter application using the phone's built-in accelerometer. The measurements covered a 1-second, 0-99.5 Hz window.

| Location | Acceleration RMS | Velocity RMS | Displacement RMS | Main FFT Peaks |
|---|---:|---:|---:|---|
| Drum housing | 0.326 m/s^2 | 2.471 mm/s | 25.85 micrometers | 24, 28, 36 Hz |
| Motor | 0.076 m/s^2 | 0.273 mm/s | 2.385 micrometers | 31, 36, 96 Hz |

The motor velocity and steady drum vibration fall within ISO 10816-3 zone A. Peaks near 28-36 Hz are likely related to support flexibility and lateral sway rather than the vertical resonances predicted by the idealized model.

## Conclusions

- The analytical and SOLIDWORKS models both predict a quasi-static vertical response at the 24 Hz operating speed.
- The analytical and converged simulation vertical frequencies agree within 2.3%.
- The 24 Hz operating condition has negligible displacement and stress.
- Damping reduces resonant response by approximately 40-50 times but has little effect at 24 Hz.
- The real support structure is more flexible than the idealized analytical model.
- Lateral sway near 28-36 Hz is the most likely dominant frame behavior in the measured data.

## Engineering Recommendations

1. Add cross-bracing or diagonal bracing between the support legs.
2. Install isolation pads beneath the leg base plates.
3. Stiffen or re-center the motor bracket.
4. Maintain motor balance, belt tension, belt alignment, and speed-reduction components.
5. Monitor bearing-pedestal and motor vibration with a rigidly mounted three-axis accelerometer.
6. Pass startup and shutdown speeds quickly if the machine approaches support resonances.

## Measurement Limitations

- Smartphone MEMS accelerometer rather than a calibrated industrial sensor
- Sensor axis and mounting rigidity were not ideal
- Frequency resolution was approximately 1 Hz
- Analysis was limited to frequencies below 100 Hz
- Only vertical vibration was recorded
- Low-frequency displacement results were affected by integration drift

## Team

- **Hasrat Inam** - Analytical model and hand calculations
- **Muhammad Yasin** - Experimental analysis and report discussion,SOLIDWORKS model,  simulations,
- **Muhammad Wasif** - Measurements, and report compilation
- **Taha Khan** - Industrial visit, machine data, and machine-description chapter

## References

1. S. S. Rao, *Mechanical Vibrations*, 6th Edition, Pearson, 2017.
2. ISO 10816-3:2009 - Mechanical vibration - Evaluation of machine vibration by measurements on non-rotating parts, Part 3.
3. ISO 21940-11:2016 - Mechanical vibration - Rotor balancing, Part 11.
4. Dassault Systemes, *SOLIDWORKS Simulation Help: Frequency and Linear Dynamic (Harmonic) Studies*, 2026.
