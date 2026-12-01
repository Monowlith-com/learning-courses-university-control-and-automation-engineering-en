---
document_id: university_control_and_automation_engineering_en:introduction
series_id: university_control_and_automation_engineering_en:_index
series_part: 1
document_version: 1.0.4
created: '2026-11-29'
updated: '2026-11-29'
title: Introduction – Control and Automation Engineering
author: Stephan Kühn
document_type: Introduction
project_name: Learning Courses
course: Control and Automation Engineering
language: en
group: Course companion
study_level: University level
study_role: Introduction
categories:
- Education/Learning Courses
- University/Control and Automation Engineering
keywords:
- Control and Automation Engineering
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-control-and-automation-engineering-en
license: CC BY-NC-SA 4.0 International
---

# Introduction – Control and Automation Engineering {#einleitung}

Control engineering studies how deliberate inputs can influence the behaviour of engineered systems over time. Feedback control compares a measured or estimated output with a desired behaviour and determines the control action from that difference. Open-loop control specifies actions without feeding the controlled output back through a closed loop. Automation engineering combines both approaches with measurement, computational information processing and the organisation of sequences.

## Subject boundaries and limitations {#S1}

The field ranges from a single feedback loop to the coordination of many engineered subsystems. Temperature control, for instance, addresses how a process follows its reference despite changing heat losses. Sequential control instead determines the logical conditions under which one process step ends and another begins. Combining these levels requires defined interfaces and a clear distinction between normal operating functions and independent protective functions. Models and teaching simulations do not constitute approval for a physical plant.

## Significance and relevance {#S2}

Engineered processes do not respond instantaneously or always predictably. Material properties, external influences and measurement errors may differ from design assumptions. The field provides methods for investigating these deviations and achieving desired behaviour under explicitly stated conditions. Relevant objectives include accuracy, response speed, control effort, energy demand and reliable information processing. These objectives can conflict: a very aggressive controller, for example, may produce larger actuator movements and greater sensitivity to measurement noise.

## Central questions {#S3}

How can we determine whether a dynamic system returns to a desired state after a disturbance? Which properties of the plant can actually be inferred from measurements? How can actions be computed when measurements arrive late and actuation is limited? Automated sequences add the question of whether permissible states and transitions are fully specified and undesirable deadlocks avoided. The answers depend on model assumptions; one successful example is not a general proof.

## Foundations and subfields {#S4}

The starting point is a dynamic system with inputs, outputs and internal states. Differential equations describe continuous changes, while difference equations describe discrete-time processes. Transfer functions and frequency responses support the analysis of linear systems; state-space models also incorporate internal variables. Feedback modifies overall system behaviour, whereas feedforward uses a model to account for known influences. Stability, controllability and observability are distinct properties. Optimal, robust and predictive control extend these concepts to performance criteria, uncertainty and constraints. In discrete-event systems, logical states and transitions are central rather than continuous trajectories.

## Methods and ways of thinking {#S5}

Design starts by defining a system boundary and testable requirements. Physical balance equations or measurements provide a model whose domain of validity is explicitly stated. The next steps are to analyse system dynamics, design an open-loop or feedback structure and investigate its consequences mathematically. Simulations reveal behaviour in selected scenarios; independent validation data help identify model errors. Boundary-case and disturbance tests are needed because one good reference response, for example, says little about all internal states. Results are evaluated against the original requirements and documented.

## Applications {#S6}

Process engineering uses controllers to influence variables such as temperature, pressure, flow rate and liquid level. Electric drives involve speed and torque, while building services involve thermal processes. Production facilities combine continuous control of individual units with event-driven sequences. Autonomous engineered systems also use state models and feedback. In every case, the measured variable, manipulated variable and process limits must suit the problem; a solution that works in one model cannot be transferred to another without evaluation.

## Relationships to neighbouring disciplines {#S7}

Mathematics provides tools for dynamics, stability and optimisation. Physics and engineering disciplines supply models of energy, material and motion processes. Electrical engineering and embedded systems address topics such as measurement circuits, microcontrollers and drives; computer science contributes software design, communication and formal state descriptions. Robotics uses control engineering but also covers kinematics, perception and motion planning, for instance. The focus here is the analysis and design of dynamic systems and automated sequences, not the complete design of these neighbouring disciplines.

## Networked and model-based systems {#S8}

Distributed sensors, controllers and computing components make communication delays, data quality and coordination between subsystems relevant. Model predictive methods examine possible future trajectories subject to constraints; they depend on model accuracy and available computation time. Networked operating environments also require a separate consideration of operational technology security. A sound control strategy alone replaces neither communication protection nor functional safety assessment.

## Outlook {#S9}

Control and automation engineering therefore connects process description, decisions about interventions and assessment of their consequences. A defensible result emerges from the interaction of modelling, feedback, information processing and evidence of model limitations. The [course overview](20-Overview.md) organises the necessary foundations and advanced topics into a learning path.

## Sources {#S10}

- [BTU Cottbus-Senftenberg – Modul 36203: Grundzüge der Regelungs- und Automatisierungstechnik](https://www.b-tu.de/modul/36203) · Learning outcomes/content; curricular context, not independent verification of derivation · Last accessed: 2026-11-29
- [TH Bingen – Automation and Control Engineering](https://www.th-bingen.de/studium/bachelor/automation-and-control-engineering) · Programme details; curricular context · Last accessed: 2026-11-29
- [TU Dresden – Mechatronics](https://tu-dresden.de/ing/elektrotechnik/rst/studium/studiengaenge-neu/mechatronik) · MT-12 13 01, MT-M04-G; curricular context · Last accessed: 2026-11-29
- [KIT – DPE Lehrangebote](https://www.mvm.kit.edu/7130.php) · Bachelor and master studies; curricular context · Last accessed: 2026-11-29
- [Lucia / Fiedler – Basics of model predictive control](https://www.do-mpc.com/en/latest/theory_mpc.html) · Basics of model predictive control; horizon, constraints and repeated optimization · Last accessed: 2026-11-29
- [NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final) · Final, 2023-09-28; revision 4 only draft as of access date; overview, no compliance approval · Last accessed: 2026-11-29
