![calico_geometry_convention](https://user-images.githubusercontent.com/4121640/229203159-41c9136f-d50c-4777-b2c9-80deb6586c45.png)


# Introduction

**Before reading further, be sure to familiarize yourself with our [Kinematics Notation](https://github.com/yangjames/Calico/wiki/Kinematics-Notation).**

The Calico library makes abstractions in the context of an ego-motion estimation problem with the following elements:
1. A `Sensor` with intrinsic and extrinsic properties.
    1. Intrinsics: camera projection model parameters, IMU gain and bias, etc
    2. Extrinsics: sensor location relative to the origin of a "sensor rig".
2. A `Trajectory` in the form of a 6-DOF B-Spline representing the time-parameterized pose of the "sensor rig" with respect to a "world frame".
3. A `WorldModel` consisting of exteroceptive features such as:
    1. `Landmark`'s - individual points such as arbitrary corner features in a scene
    2. `RigidBody`'s - Clusters of points rigidly attached to a common frame. For example, the corner locations on a visual fiducial, or learned features on a semantically parsed object, like cars, stop signs, etc.
    3. An inertial reference frame plus gravity.

Sensor outputs are constructed by kinematically chaining the rigid bodies and landmarks through the sensor rig motion up through sensor extrinsics. This gives us sensor models as a function of sensor rig motion and rigid body/landmark poses.

# Kinematic Chain

For each of the models below, we define the following:

- Pose of a rigid body w.r.t the world frame.
    - $\mathbf{R}^w_{b}$ = World-from-rigid body rotation.
    - $\mathbf{t}^w_{wb}$ = Location of rigid body w.r.t world origin resolved in world frame.
- Points defined on the rigid body
    - $\mathbf{t}^{b}_{bx_i}$ = the i'th point on a rigid body w.r.t. the rigid body origin resolved in the rigid body frame.
- Pose of the sensor rig w.r.t the world frame.
    - $\mathbf{R}^w_r$ = World-from-sensor rig rotation.
    - $\mathbf{t}^w_{wr}$ = Location of sensor rig w.r.t world origin resolved in world frame.
- Sensor extrinsics
    - $\mathbf{R}^r_s$ = Sensor rig-from-sensor rotation.
    - $\mathbf{t}^r_{rs}$ = Location of sensor w.r.t. sensor rig origin resolved in sensor rig frame.

## Camera
Camera measurements are projections of `RigidBody` features through the kinematic chain and the camera intrinsics model.

The location of the i'th point on a rigidbody relative to the camera resolved in the camera frame is defined as follows:

```math
\mathbf{t}^s_{sx_i} = \left[\begin{array}{c}t_x\\t_y\\t_z\end{array}\right] = {\mathbf{R}^r_s}^T\left({\mathbf{R}^w_r}^T\left(\mathbf{R}^w_b\mathbf{t}^b_{bx} + \mathbf{t}^w_{wb} - \mathbf{t}^w_{wr}\right) - \mathbf{t}^r_{rs}\right) 
```

The camera projection model is thus

$$\mathbf{p}_i = \mathbf{P}\left(\mathbf{t}^s_{sx_i}\right)$$

where $\mathbf{P}$ is some arbitrary projection function.

For example, in the case of the 5-parameter OpenCV model, $\mathbf{P}$ is defined as follows:

Let the pinhole parameters be $f_x, f_y, s, c_x, c_y$, and the distortion parameters be $k_1, k_2, k_3, k_4$. Then we have

```math
\mathbf{P}\left(\mathbf{t}^s_{sx_i}\right) = \left[\begin{matrix}f_x & s \\ 0 & f_y \end{matrix}\right]\mathbf{p}_d + \left[\begin{array}{c}c_x\\c_y\end{array}\right]
```
```math
\mathbf{p}_d = s\mathbf{p}_m + \left(2\mathbf{p}_m\mathbf{p}_m^T + r^2\mathbf{I}\right)\left[\begin{array}{c}p_2\\p_1\end{array}\right]
```
```math
s = 1 + k_1r^2 + k_2r^4 + k_3r^6
```
```math
r^2 = \mathbf{p}_m^T\mathbf{p}_m
```
```math
\mathbf{p}_m = \left[\begin{array}{c}t_x / t_z\\ t_y / t_z\end{array}\right]
```