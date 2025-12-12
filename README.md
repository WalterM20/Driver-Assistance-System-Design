# Advanced Driver Assistance Systems (ADAS) Design

## 📌 Project Overview
This project focuses on the design, tuning, and validation of longitudinal and lateral control systems for autonomous driving features, specifically Adaptive Cruise Control (ACC) and Lane Keeping Assist (LKA).

## 🚀 Features
### 1. Adaptive Cruise Control (ACC)
* **Controller:** Constant Time Gap (CTG) strategy combined with a PI controller for throttle and brake management.
* **Validation:** Tested against various lead vehicle speed profiles (step, sinusoidal, ramp).
* **Safety:** Verified compliance with **ISO 15622:2018** regarding maximum deceleration and jerk limits.
* **Platooning:** Analyzed string stability for a platoon of 7 vehicles.

### 2. Lane Keeping Assist (LKA)
* **Controllers Compared:**
    * **PID Controller:** Tuned using LQR approach.
    * **Stanley Controller:** Non-linear geometric control method.
* **Scenarios:** Validated on tracks with varying curvature radii ($125m$ to $175m$) and speeds ($40km/h$ to $60km/h$).
* **Metrics:** Analyzed Cross-Track Error, Heading Error, and Lateral Acceleration comfort levels according to **ISO 11270**.

## 💻 Tech Stack
* **Software:** MATLAB, Simulink.
* **Models:** Bicycle Model for lateral dynamics, Longitudinal vehicle dynamics model.

## 📈 Results
* The **Stanley Controller** showed superior trajectory tracking and robustness in tight curves compared to the PID approach.
* The **ACC** successfully maintained safe distances and string stability even in wet road conditions, respecting comfort constraints ($|a| < 3.5 m/s^2$).
