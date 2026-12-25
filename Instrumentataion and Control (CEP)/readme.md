# Modeling and Control of a Single-Joint Robotic Arm (P, PI, PID)

EL-305 open-ended lab project, Department of Mechanical Engineering,
NED University of Engineering & Technology (Batch 2023-2027).

A single revolute-joint arm is modeled, linearized for small angles, and controlled with
P, PI and PID controllers in MATLAB and Simulink using root locus analysis.

## Plant model

    G(s) = 1 / (0.01 s^2 + 0.1 s + 1.962)

J = 0.01 kg·m², b = 0.1 N·m·s/rad, m = 1 kg, L = 0.2 m, g = 9.81 m/s²

## Controller gains and MATLAB step response

| Controller | Kp | Ki | Kd | Rise time | Settling time (2%) | Overshoot | Steady-state error |
|---|---|---|---|---|---|---|---|
| P | 20 | - | - | 0.024 s | 0.75 s | 71.4 % | 0.089 |
| PI | 25 | 15 | - | 0.023 s | 2.27 s | 62.8 % | 0 |
| PID | 30 | 20 | 2 | 0.010 s | 1.80 s * | 0.03 % | 0 |

\* MATLAB `stepinfo` in the report returns NaN. This value is from a separate 10 s simulation of the same transfer function.

## Robustness
With the mass raised to 1.5 kg, PI and PID still reach zero steady-state error. The P controller error rises to 0.128.

For a 0.5 N·m torque disturbance applied at the plant input, a separate check of the PID loop
(m = 1.5 kg) gives a peak deviation of about 0.014 rad, which then decays toward zero.

## Known issues
- The disturbance script in the report adds the disturbance to the reference input, so its plot settles at 1.5 rad.
- The Simulink PID response shows about 34 % overshoot, unlike the ideal MATLAB PID model. The derivative filter is a likely cause.

## Repository contents
- `Robotic_Arm_Report_(OEL)`: full report with MATLAB code screenshots, root locus, step and Bode plots.

## Team
- Muhammad Usman
- Muhammad Yasin
