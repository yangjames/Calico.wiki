# Reference frame names and symbols
* **S**ensor frame ($s$)
* Sensor **R**ig frame ($r$)
* **W**orld frame ($w$)
* Rigid **B**ody frame ($b$)

The world frame is an inertial frame which serves as the common frame for all sensors, sensor rigs, and rigid bodies. By default, we consider its z-axis aligned with gravity such that gravity is a negative quantity in the z-direction.

# Rotations
Throughout this repository, we use the kinematics notation by J. Farrell as presented in his book "Aided Navigation"[1].

Rotations in this repository are represented in three forms:
- A 3x3 direction cosine matrix $\mathbf{R}$ (also known as a rotation matrix)
- A 4-dimensional quaternion vector $\mathbf{q}$
- A 3-dimensional encoded axis-angle vector $\boldsymbol{\Phi}$.

All rotations have a superscript and a subscript. The superscript indicates the target frame and a subscript indicates the source frame.

$$\begin{array}{ccc}\mathbf{R}^w_r & \mathbf{q}^w_r & \boldsymbol{\Phi}^w_r\end{array}$$

Rotations can be chained together by matching their inner (sub/super)scripts.

$$\mathbf{R}^w_s = \mathbf{R}^w_r\mathbf{R}^r_s$$

When rotations are inverted, the superscript and subscript swap.

$$\left(\mathbf{R}^w_r\right)^T=\mathbf{R}^r_w$$

In code, we denote a rotation's variable name as its respective form followed by an underscore, full superscript frame name, a second underscore, and the full subscript frame name. Example:
* $\mathbf{q}^w_r$ = `q_world_sensorrig`
* $\mathbf{R}^s_b$ = `R_sensor_rigidbody`
* $\boldsymbol{\Phi}^b_s$ = `phi_rigidbody_sensor`

# Vectors
Vectors have a superscript and two subscripts. The superscript defines the frame in which the vector is represented, or resolved. The first subscript indicates the origin of the vector, and the second subscript indicates the endpoint of the vector. Examples:
* The vector $\mathbf{v}^w_{wr}$ indicates the vector pointing FROM the world origin TO the sensor rig origin RESOLVED in the world frame.
* The vector $\mathbf{v}^w_{rs}$ indicates the vector pointing FROM the sensor rig origin TO the sensor origin RESOLVED in the world frame.

Negating a vector switches the directionality of the vector, and thus swaps the subscripts.
$$-\mathbf{v}^w_{wr}=\mathbf{v}^w_{rw}$$

In code, we denote a vector's variable name as its respective form followed by an underscore, full superscript frame name, a second underscore, the full vector origin frame name, a third underscore, and full end-point frame name. Example:
* $\mathbf{t}^w\_{rs}$ = `t_world_sensorrig_sensor`
* $\mathbf{v}^s\_{br}$ = `v_sensor_rigidbody_sensorrig`

If the origin frame name is the same as the name of the resolved frame, we concatenate the two together:

* $\mathbf{t}^w\_{wb}$ = `t_world_rigidbody`
* $\mathbf{v}^b\_{br}$ = `v_rigidbody_sensorrig`

## Vector composition
Vectors can be rotated into different frames. Vectors can only be added together when the preceding vector's SECOND superscript matches the subsequent vector's FIRST subscript.

$$\mathbf{v}^w_{ws} = \mathbf{v}^w_{wr} + \mathbf{R}^w_r\mathbf{v}^r_{rs} = \mathbf{v}^w_{wr} + \mathbf{v}^w_{rs}$$

# Citations
[1] J. A. Farrell, Aided Navigation Systems: GPS and High Rate Sensors, New York, NY, McGraw-Hill, 552 pages, 2008.