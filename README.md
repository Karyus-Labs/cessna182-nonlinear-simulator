# Cessna 182 longitudinal flight simulator (nonlinear, 3-DOF)

A nonlinear simulator of the longitudinal motion of a Cessna 182 in cruise, built in MATLAB and Simulink. It was a group project for the Flight Dynamics course (SAA0184) at EESC-USP, May to June 2025.

The goal was to compare the nonlinear model with the linear state-space model studied in the course, for the same elevator input.

![Simulink model](Simulink.png)

## Model

The equations of motion are written in body axes. The states are the velocities $u$ and $w$, the pitch rate $q$, the pitch angle $\theta$ and the position $x_e$, $z_e$.

$$
\begin{aligned}
\dot{u} &= \frac{X}{m} - g \sin\theta - q w \\
\dot{w} &= \frac{Z}{m} + g \cos\theta + q u \\
\dot{q} &= \frac{M}{I_{yy}} \\
\dot{\theta} &= q \\
\dot{x}_e &= u \cos\theta + w \sin\theta \\
\dot{z}_e &= -u \sin\theta + w \cos\theta
\end{aligned}
$$

$X$, $Z$ and $M$ include thrust, lift, drag and pitching moment. Weight appears separately in the first two equations. Lift and pitching moment depend on $\alpha$, $\dot{\alpha}$, $q$ and $\delta_e$, and drag follows a parabolic polar. In the MATLAB version, $\dot{\alpha}$ is found by fixed-point iteration at each time step.

Geometry, mass and aerodynamic derivatives come from Roskam, Appendix B (cruise at 5000 ft, 220.1 ft/s).

## Trim

The trim angle of attack and elevator deflection come from a 2x2 linear system (lift equals weight, zero pitching moment). Thrust is then set to balance drag.

| Quantity | Trim value |
|---|---|
| Airspeed | 67.1 m/s |
| Angle of attack | -0.21° |
| Elevator | 2.16° |
| Thrust | 1195 N |

## Result

![Linear and nonlinear response to a 1 degree elevator step](Comparation_Models.png)

Response to a 1° elevator step from trim. Blue: linear model. Dashed red: nonlinear model ("Não Linear").

Both models are stable and stay close during the first seconds. Later, the slow oscillation (phugoid) drifts apart: its period is about 49 s in the nonlinear model and 44 s in the linear one. The final pitch angle also differs, at about -0.10 rad against -0.13 rad.

The scripts for the linear model were part of the group report and are not in this repository, so the figure cannot be fully reproduced from these files alone.

## How to run

You need MATLAB and Simulink. The model was last saved in R2025b.

1. Run `parameters.m`. It creates `params` in the workspace and saves `aircraft.mat`.
2. Run `MainSimulator.m`. It prints the trim values and the initial conditions `u0`, `w0` and `theta0`.
3. Open `Simulator.slx`, check the initial conditions in the **Motion** block, and run it. The scopes show the six states.

| File | Content |
|---|---|
| `parameters.m` | Aircraft data and flight condition |
| `MainSimulator.m` | Trim and time integration with `ode45` (elevator at zero) |
| `LongSimulator.m` | Aerodynamic coefficients, forces, moments and equations of motion |
| `Simulator.slx` | Simulink version, with the elevator step |

## Team

Group "Zona de Turbulência": Beatriz Figueirêdo, Gabriel Nobuaki, Helena Aoki, Lívia Máris, Renato de Carvalho Martins Filho and Rodrigo Amancio.

Supervisor: Prof. Ricardo Afonso Angélico (EESC-USP), who provided the initial analytical framework.

This repository contains my part of the project, the MATLAB/Simulink modelling. The static stability and linear analyses are in the group report.

## License

MIT, see [LICENSE](LICENSE).
