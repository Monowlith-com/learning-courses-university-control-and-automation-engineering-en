---
document_id: university_control_and_automation_engineering_en:_index
series_id: university_control_and_automation_engineering_en:_index
series_part: 2
document_version: 1.0.5
created: '2026-11-29'
updated: '2026-11-29'
title: Course overview – Control and Automation Engineering
author: Stephan Kühn
document_type: Overview
project_name: Learning Courses
course: Control and Automation Engineering
language: en
group: Course companion
study_level: University level
study_role: Orientation
categories:
- Education/Learning Courses
- University/Control and Automation Engineering
keywords:
- Control and Automation Engineering
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-control-and-automation-engineering-en
license: CC BY-NC-SA 4.0 International
---

# Course overview – Control and Automation Engineering {#kurseinstieg}

The course is intended for university students and independent learners with foundations in calculus, linear algebra, differential equations, physics and programming. It comprises 114 lessons in 20 modules at bachelor level with selected master-level extensions. Its aim is to derive dynamic models, analyse open-loop and feedback systems and evaluate designs through reproducible model tests. Numerical examples are teaching models, not physical commissioning parameters. The course is not an accredited degree programme.

## Modules and learning objectives {#S1}

### M1 – Foundations {#M1}

**Learning objective:** Distinguish open-loop control, feedback and performance measures; specify model boundaries.

**Prerequisites:** Calculus, physics, units

- [M1-L1 – Open-loop and closed-loop control](30-M01-L01.md)
- [M1-L2 – Signal flow and disturbances](30-M01-L02.md)
- [M1-L3 – Requirements and error measures](30-M01-L03.md)
- [M1-L4 – Units and model boundaries](30-M01-L04.md)

### M2 – Dynamic modelling {#M2}

**Learning objective:** Build balance models, linearize and assess first- and second-order responses.

**Prerequisites:** M1, differential equations

- [M2-L1 – Balance equations](30-M02-L01.md)
- [M2-L2 – First-order systems and time constant](30-M02-L02.md)
- [M2-L3 – Second-order systems and damping](30-M02-L03.md)
- [M2-L4 – Operating-point linearization](30-M02-L04.md)
- [M2-L5 – Dead time and lag](30-M02-L05.md)
- [M2-L6 – Model validation](30-M02-L06.md)

### M3 – Laplace and transfer functions {#M3}

**Learning objective:** Transform dynamics into the Laplace domain and derive responses from poles and zeros.

**Prerequisites:** M2, complex numbers

- [M3-L1 – Laplace transform](30-M03-L01.md)
- [M3-L2 – Poles and zeros](30-M03-L02.md)
- [M3-L3 – Block diagram algebra](30-M03-L03.md)
- [M3-L4 – Step response and initial value](30-M03-L04.md)
- [M3-L5 – Final value theorem and limiting cases](30-M03-L05.md)

### M4 – Stability and frequency response {#M4}

**Learning objective:** Assess stability with algebraic and frequency-domain methods.

**Prerequisites:** M3

- [M4-L1 – BIBO and internal stability](30-M04-L01.md)
- [M4-L2 – Routh–Hurwitz criterion](30-M04-L02.md)
- [M4-L3 – Bode plot](30-M04-L03.md)
- [M4-L4 – Nyquist criterion](30-M04-L04.md)
- [M4-L5 – Gain and phase margins](30-M04-L05.md)
- [M4-L6 – Root locus](30-M04-L06.md)

### M5 – Classical controller design {#M5}

**Learning objective:** Model P, PI, PID and compensation structures; compare tracking, disturbance and control effort.

**Prerequisites:** M2–M4

- [M5-L1 – Proportional controller](30-M05-L01.md)
- [M5-L2 – Integral action and PI control](30-M05-L02.md)
- [M5-L3 – PID and filtered derivative](30-M05-L03.md)
- [M5-L4 – Saturation and anti-windup](30-M05-L04.md)
- [M5-L5 – Feedforward and measured disturbance compensation](30-M05-L05.md)
- [M5-L6 – Cascade control](30-M05-L06.md)
- [M5-L7 – PI design by coefficient matching](30-M05-L07.md)
- [M5-L8 – Phase lead and frequency-domain design](30-M05-L08.md)
- [M5-L9 – Phase lag and steady-state accuracy](30-M05-L09.md)
- [M5-L10 – Two-degree-of-freedom control and setpoint weighting](30-M05-L10.md)
- [M5-L11 – Disturbance feedforward with model mismatch](30-M05-L11.md)

### M6 – Sensors and actuators {#M6}

**Learning objective:** Assess measurement chains, uncertainty, filtering and limited actuator dynamics.

**Prerequisites:** M1–M2, elementary statistics

- [M6-L1 – Measurement chains and calibration](30-M06-L01.md)
- [M6-L2 – Measurement noise and filtering](30-M06-L02.md)
- [M6-L3 – Actuator limits and slew rate](30-M06-L03.md)
- [M6-L4 – Drives as dynamic subsystems](30-M06-L04.md)
- [M6-L5 – Measurement uncertainty and uncertainty propagation](30-M06-L05.md)

### M7 – Digital control {#M7}

**Learning objective:** Derive sampled models, assess discrete poles and explain numerical limitations.

**Prerequisites:** M2–M5

- [M7-L1 – Sampling and aliasing](30-M07-L01.md)
- [M7-L2 – Discrete models with zero-order hold](30-M07-L02.md)
- [M7-L3 – z-transform and difference equations](30-M07-L03.md)
- [M7-L4 – Discretization: Euler and exact mapping](30-M07-L04.md)
- [M7-L5 – Stability in the z-plane](30-M07-L05.md)
- [M7-L6 – Computation delay and jitter](30-M07-L06.md)
- [M7-L7 – Quantization and resolution](30-M07-L07.md)

### M8 – State space {#M8}

**Learning objective:** Analyze state models and design feedback and observers.

**Prerequisites:** M2–M4, linear algebra

- [M8-L1 – State-space models](30-M08-L01.md)
- [M8-L2 – Controllability and observability](30-M08-L02.md)
- [M8-L3 – Eigenvalues and free state motion](30-M08-L03.md)
- [M8-L4 – State feedback and pole placement](30-M08-L04.md)
- [M8-L5 – State observers](30-M08-L05.md)
- [M8-L6 – Separation principle](30-M08-L06.md)

### M9 – Discrete-event control {#M9}

**Learning objective:** Represent event logic with automata and Petri nets; examine reachability.

**Prerequisites:** M1, Boolean algebra

- [M9-L1 – Finite-state machines and events](30-M09-L01.md)
- [M9-L2 – Petri nets and resources](30-M09-L02.md)
- [M9-L3 – Boolean logic and truth tables](30-M09-L03.md)
- [M9-L4 – Sequences and transition conditions](30-M09-L04.md)
- [M9-L5 – Reachability and deadlocks](30-M09-L05.md)

### M10 – PLC and industrial software {#M10}

**Learning objective:** Test virtual PLC cycles, program blocks and step sequences.

**Prerequisites:** M9, programming basics

- [M10-L1 – PLC scan and process image](30-M10-L01.md)
- [M10-L2 – Inputs, outputs and data types](30-M10-L02.md)
- [M10-L3 – Structured Text](30-M10-L03.md)
- [M10-L4 – Functions and function blocks](30-M10-L04.md)
- [M10-L5 – Sequence tests and boundary cases](30-M10-L05.md)
- [M10-L6 – SFC sequence model and step tests](30-M10-L06.md)

### M11 – Industrial communication {#M11}

**Learning objective:** Distinguish communication models, timing budgets, data quality and diagnosis.

**Prerequisites:** M6–M7, M10

- [M11-L1 – OPC UA and information models](30-M11-L01.md)
- [M11-L2 – Fieldbus and cyclic data exchange](30-M11-L02.md)
- [M11-L3 – Real-time Ethernet and timing budgets](30-M11-L03.md)
- [M11-L4 – Timestamps and data quality](30-M11-L04.md)
- [M11-L5 – Network diagnostics and segmentation](30-M11-L05.md)
- [M11-L6 – End-to-end latency and stale data](30-M11-L06.md)

### M12 – Process automation {#M12}

**Learning objective:** Assess process models, coupling, operating modes and supervisory logic in simulation.

**Prerequisites:** M2, M5–M6, M9–M11

- [M12-L1 – Process automation and operating modes](30-M12-L01.md)
- [M12-L2 – Flow diagrams and process boundaries](30-M12-L02.md)
- [M12-L3 – Process dynamics and coupled storage](30-M12-L03.md)
- [M12-L4 – Alarming and supervision](30-M12-L04.md)
- [M12-L5 – Multivariable process interactions](30-M12-L05.md)
- [M12-L6 – Supervisory logic and condition indicators](30-M12-L06.md)
- [M12-L7 – Coupling control and operating modes in a model](30-M12-L07.md)

### M13 – System identification {#M13}

**Learning objective:** Connect identifiability, parameter estimation, residuals and independent validation.

**Prerequisites:** M2, M7–M8, statistics

- [M13-L1 – Least-squares parameter estimation](30-M13-L01.md)
- [M13-L2 – Experiment design and identifiability](30-M13-L02.md)
- [M13-L3 – ARX models and prediction](30-M13-L03.md)
- [M13-L4 – Residuals and independent validation](30-M13-L04.md)
- [M13-L5 – Parameter uncertainty and prediction limits](30-M13-L05.md)

### M14 – Optimal and stochastic control {#M14}

**Learning objective:** Apply quadratic optimization, Riccati equations and stochastic estimation.

**Prerequisites:** M8, linear algebra, probability

- [M14-L1 – Linear quadratic regulation (LQR)](30-M14-L01.md)
- [M14-L2 – Riccati equation and stabilizing solution](30-M14-L02.md)
- [M14-L3 – Kalman filter and measurement update](30-M14-L03.md)
- [M14-L4 – LQG and separation of design and estimation](30-M14-L04.md)
- [M14-L5 – Finite horizon and dynamic programming](30-M14-L05.md)

### M15 – Multivariable and robust control {#M15}

**Learning objective:** Assess coupling and model uncertainty using sensitivity, RGA and small gain.

**Prerequisites:** M4, M8, M14

- [M15-L1 – Multivariable systems and coupling](30-M15-L01.md)
- [M15-L2 – Sensitivity matrices and singular values](30-M15-L02.md)
- [M15-L3 – Relative gain array and pairing](30-M15-L03.md)
- [M15-L4 – Model uncertainty and small-gain criterion](30-M15-L04.md)
- [M15-L5 – H-infinity control and weighted performance](30-M15-L05.md)

### M16 – Nonlinear control {#M16}

**Learning objective:** Examine nonlinear equilibria, stability functions and phase portraits.

**Prerequisites:** M2, M4, M8

- [M16-L1 – Lyapunov stability](30-M16-L01.md)
- [M16-L2 – Equilibria and local linearization](30-M16-L02.md)
- [M16-L3 – Phase plane and trajectories](30-M16-L03.md)
- [M16-L4 – Feedback linearization in a model](30-M16-L04.md)
- [M16-L5 – Sliding mode and switching limitations](30-M16-L05.md)

### M17 – Model predictive control {#M17}

**Learning objective:** Formulate constrained MPC optimization problems and assess feasibility.

**Prerequisites:** M7–M8, M14

- [M17-L1 – Model predictive control and horizon](30-M17-L01.md)
- [M17-L2 – MPC objective and weighting](30-M17-L02.md)
- [M17-L3 – Hard and soft constraints](30-M17-L03.md)
- [M17-L4 – Receding horizon and state correction](30-M17-L04.md)
- [M17-L5 – Feasibility, terminal conditions and MPC limitations](30-M17-L05.md)

### M18 – Advanced system models {#M18}

**Learning objective:** Compare hybrid, spatial and data-driven model classes and validity limits.

**Prerequisites:** M9, M13, M16

- [M18-L1 – Hybrid models](30-M18-L01.md)
- [M18-L2 – Distributed-parameter systems and discretization](30-M18-L02.md)
- [M18-L3 – Data-driven models and extrapolation](30-M18-L03.md)
- [M18-L4 – Digital twins and model reconciliation](30-M18-L04.md)

### M19 – Verification, safety and operation {#M19}

**Learning objective:** Distinguish verification, validation, fault diagnosis and protection concepts.

**Prerequisites:** M6, M9–M12

- [M19-L1 – Verification, validation and safety boundaries](30-M19-L01.md)
- [M19-L2 – Test strategy and hardware-in-the-loop concept](30-M19-L02.md)
- [M19-L3 – Fault diagnosis and residual logic](30-M19-L03.md)
- [M19-L4 – Functional safety and change management](30-M19-L04.md)
- [M19-L5 – OT cybersecurity and defense in depth](30-M19-L05.md)

### M20 – Simulation projects {#M20}

**Learning objective:** Simulate model projects reproducibly, test against references and document results.

**Prerequisites:** M1–M19 depending on project

- [M20-L1 – Simulation project: tank model](30-M20-L01.md)
- [M20-L2 – Simulation project: thermal model](30-M20-L02.md)
- [M20-L3 – Simulation project: motor and load disturbance](30-M20-L03.md)
- [M20-L4 – Simulation project: sequence control and state checking](30-M20-L04.md)
- [M20-L5 – Simulation project: constrained MPC step](30-M20-L05.md)
- [M20-L6 – Simulation project: reporting and reproducibility](30-M20-L06.md)

## Study path and sources {#S2}

- [Study path](50-Study-Path.md)
- [Sources](60-Sources.md)
