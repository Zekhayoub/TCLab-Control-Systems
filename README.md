
# Temperature Control Lab (TCLab): System Identification and PID/Feedforward Control

This repository contains the implementation of a closed-loop temperature control system using Python and the TCLab hardware. The project focuses on the modeling, design, and validation of a discrete PID controller combined with a Lead-Lag Feedforward strategy to reject physical thermal disturbances.

> **Methodology:** Design → Implementation → Testing → Real-world Validation

## Overview

The objective of this project is to stabilize the temperature of a physical system subject to external measured disturbances. The workflow spans from data-driven system identification to the real-time deployment of control algorithms on an Arduino-based microcontroller.


<p align="center">
  <img src="assets/hardware_setup.png" alt="TCLab Hardware Setup" width="500">
</p>


## Why This Project Matters 

* **Bridging Theory and Reality:** Unlike purely simulated control systems, this project deals with real-world physical constraints such as sensor noise, actuator saturation, and thermal dead time.

* **Proactive Disturbance Rejection:** Instead of only reacting to errors, the controller anticipates disturbances through a feedforward strategy, compensating their impact before they degrade system performance.

* **End-to-End Engineering Workflow:** The project demonstrates the full control engineering pipeline—from experimental data collection and system identification to controller design, simulation validation, and real-time deployment on physical hardware.

## Tech Stack

* **Language:** Python 3.x
* **Control & Math:** `NumPy`, `SciPy`, `python-control`
* **Visualization:** `Matplotlib`
* **Hardware Interface:** `PySerial`
* **Development Environment:** Jupyter Notebooks, VS Code
* **Hardware Platform:** TCLab (Arduino-based thermal control system)

## Key Features
* **System Identification:** Extracted parameters for Manipulated (MV) and Disturbance (DV) variables utilizing FOPDT/SOPDT models.

* **Discrete PID Controller:** Custom Euler Backward Difference implementation featuring dynamic anti-windup and seamless auto/manual transitions.

* **Feedforward Disturbance Rejection:** Lead-Lag compensator designed to anticipate and neutralize load disturbances before they impact the process.

* **Hardware Validation:** Real-time deployment on the physical Arduino TCLab, utilizing IMC tuning for optimal margin stability.




## Repository Structure

* `tclab.py` / `labtime.py`: Hardware interface for the TCLab module via PySerial.

* `package_lab.py` / `package_dbr.py`: Core algorithms (discrete PID, Lead-Lag filters, IMC tuning).

* `identification_clean_data.ipynb`: Data analysis and system modeling workflows.

* `simulation_clp_pid_ff.ipynb`: Closed-loop simulation environments.

* `tclab_rt_test.ipynb`: Real-time execution scripts for hardware validation.

## Methodology & Results


### 1. Control Architecture & Feedforward Design
* **Combined Architecture:** Integrates a **discrete PID feedback loop** with a **feedforward path** to anticipate and reject unmeasured load disturbances.

* **Disturbance Measurement:** The feedforward path actively measures the disturbance $D(s)$ to preemptively adjust the **manipulated variable** $M(s)$.
* **Compensator Derivation:** The ideal feedforward compensator is mathematically derived from the process and disturbance dynamics:
  $$G_{FF}(s) = -\frac{D(s)}{P(s)}$$

* **Filter Implementation:** The compensator was implemented via **discrete Lead-Lag filters** to approximate the required dynamics and neutralize thermal deviations.


<p align="center">
  <img src="assets/control_architecture.png" alt="Control Architecture" width="500">
</p>

### 2. System Identification
* **Dynamic Modeling:** Extracted thermal dynamic parameters using **step response analysis** to fit a **First-Order Plus Dead Time (FOPDT)** model:
  $$P(s) = \frac{K_p e^{-\theta s}}{\tau s + 1}$$
* **Method Evaluation:** Compared standard graphical approaches (**Broida, Strejc**) against **numerical optimization**.

* **Optimization Selection:** Selected numerical optimization for the final controller design due to its superior accuracy in modeling the **transient phase**, which is crucial for precise **IMC tuning**.

<p align="center">
  <img src="assets/system_identification.png" alt="System Identification" width="500">
</p>

### 3. Discrete Controller Implementation
* **Custom Control Algorithm:** Built the `PID_RT` controller entirely from scratch to handle real-time physical constraints.

* **Mathematical Discretization:** Discretized the continuous PID equation utilizing the **Euler Backward Difference** numerical method. For example, the **integral action** is computed at each time step as:
  $$MV_I[k] = MV_I[k-1] + \frac{K_c T_s}{T_i} E[k]$$
* **Actuator Constraints:** Integrated dynamic **anti-windup logic** to recalculate the integral term whenever the hardware actuator hits its **physical saturation limits** (0% or 100%).

<p align="center">
  <img src="assets/pid_internals.png" alt="PID Simulation" width="500">
</p>

### 4. Robustness Testing and Scenario Analysis

Before deploying the controller on the physical TCLab platform, the control architecture was rigorously evaluated through a series of simulation scenarios designed to stress-test stability, robustness, and disturbance rejection.

Each scenario was first analyzed in simulation and then replicated on the physical hardware.

Key scenarios included:

* **Baseline Comparison:** Open-loop responses were compared against closed-loop control to quantify the performance gains introduced by the PID controller and the Feedforward compensator.

* **Feedforward Impact:** The system was evaluated both with and without Feedforward compensation to isolate its contribution to disturbance rejection.

* **Controller Stability Limits:** The PID was intentionally mistuned (excessively high proportional gain $K_c$) to analyze oscillatory behavior, overshoot, and stability margins.

* **Extreme Disturbances:** Large disturbance inputs (+20% DV step) were introduced to stress-test recovery dynamics and validate the anti-windup protection.

* **Dynamic Setpoint Tracking:** Ramp setpoints were used instead of simple step inputs to verify continuous tracking performance.

* **Mode Switching:** The system was tested when switching between automatic PID control and manual operation to ensure stable integration of the Feedforward path.


This systematic approach ensured that the controller was thoroughly validated in simulation before being deployed on the physical thermal system.

### 5. Hardware Validation
* **Physical Deployment:** Transitioned control algorithms from simulation to real-time execution on the physical **TCLab Arduino hardware**.

* **Active Disturbance Rejection:** Demonstrated that the **Feedforward compensator** actively neutralizes an **unmeasured 10% load disturbance** significantly faster than a standard feedback loop.

* **Model Validation:** Confirmed high fidelity between theoretical design and physical reality, with **experimental results** closely matching the **simulation predictions**.

<p align="center">
  <img src="assets/final_results.png" alt="Final Hardware Results" width="700">
</p>

## Reproducibility

To run the simulations locally without the hardware:

1. Clone the repository:
   ```bash
   git clone [https://github.com/YourUsername/TCLab-Control-Systems.git](https://github.com/YourUsername/TCLab-Control-Systems.git)
