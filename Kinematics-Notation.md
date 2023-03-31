# Reference frame names and symbols
* **S**ensor frame ($s$)
* Sensor **r**ig frame ($r$)
* **W**orld frame ($w$)
* Rigid **b**ody frame ($b$)

The world frame is an inertial frame which serves as the common frame for all sensors, sensor rigs, and rigid bodies. By default, we consider its z-axis aligned with gravity such that gravity is a negative quantity in the z-direction.

# Rotations
Throughout this codebase, we use the kinematics notation by J. Farrell as presented in his book Aided Navigation[1].

Rotations in this codebase are represented in three forms:
- A 3x3 direction cosine matrix $\mathbf{R}$ (also known as a rotation matrix)
- A 4-dimensional quaternion vector $\mathbf{q}$
- A 3-dimensional encoded axis-angle vector $\boldsymbol{\Phi}$.

All rotations have a superscript and a subscript where the superscript indicates the target frame and a subscript indicates the source frame.

$$\begin{array}{ccc}\mathbf{R}^w_r & \mathbf{q}^w_r & \boldsymbol{\Phi}^w_r\end{array}$$

Rotations can be chained together by matching their inner (sub/super)scripts.

$$\mathbf{R}^w_s = \mathbf{R}^w_r\mathbf{R}^r_s$$

When rotations are inverted, the superscript and subscript swap.

$$\left(\mathbf{R}^w_r\right)^T=\mathbf{R}^r_w$$

In code, we denote a rotation's variable name as its respective form followed by an underscore, full superscript frame name, a second underscore, and the full subscript frame name. Example:
* $\mathbf{q}^w_r$ = `q_world_sensorrig`
* $\mathbf{R}^s_b$ = `R_sensor_rigidbody`
* $\boldsymbol{\Phi}^b_s$ = `phi_rigidbody_sensor`

# Citations
[1]: J. A. Farrell, Aided Navigation Systems: GPS and High Rate Sensors, New York, NY, McGraw-Hill, 552 pages, 2008.