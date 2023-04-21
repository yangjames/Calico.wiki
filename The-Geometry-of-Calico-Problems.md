![calico_geometry_convention](https://user-images.githubusercontent.com/4121640/229203159-41c9136f-d50c-4777-b2c9-80deb6586c45.png)


# Introduction

**Before reading further, be sure to familiarize yourself with our [Kinematics Notation](https://github.com/yangjames/Calico/wiki/Kinematics-Notation).**

The Calico library abstracts away the following elements in an ego-motion estimation problem:
1. A `Sensor` with intrinsic and extrinsic properties.
    1. Intrinsics: camera projection model parameters, IMU gain and bias, etc
    2. Extrinsics: sensor location relative to the origin of a "sensor rig".
2. A `Trajectory` in the form of a 6-DOF B-Spline representing the time-parameterized pose of the "sensor rig" with respect to a "world frame".
3. A `WorldModel` consisting of exteroceptive features such as:
    1. `Landmark`'s - individual points such as arbitrary corner features in a scene
    2. `RigidBody`'s - Clusters of points rigidly attached to a common frame. For example, the corner locations on a visual fiducial, or learned features on a semantically parsed object, like cars, stop signs, etc.
    3. An inertial reference frame plus gravity.

Sensor outputs are constructed by kinematically chaining the rigid bodies, landmarks, and gravity through the sensor rig motion up through sensor extrinsics. **This gives us sensor models as a function of sensor rig motion, rigid body/landmark poses, and gravity, allowing us to construct optimization problems.**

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

where $\mathbf{P}$ is some arbitrary projection function. See [Sensor Models](https://github.com/yangjames/Calico/wiki/Sensor-Models) for more information on the types of projection functions available.

## Gyroscope
A gyroscope senses the angular rate of the sensor frame relative to an inertial frame.

The angular rate of the sensor rig resolved in the world frame is given by

$$\left[\boldsymbol{\omega}^r_{wr}\right]_\times = -\mathbf{\dot{R}}^r_w\mathbf{R}^w_r$$

Thus, the gyroscope experiences the angular rate:

$$\boldsymbol{\omega}^s_{ws} = {\mathbf{R}^r_s}^T\boldsymbol{\omega}^r_{wr}$$

The motion transduces a signal in the gyroscope. The transduction typically results in a scaling and bias of the signal. The gyroscope output is thus:

$$\mathbf{f} = \mathbf{F}\left(\boldsymbol{\omega}^s_{ws}\right)$$

where $\mathbf{F}$ is some transduction model. See [Sensor Models](https://github.com/yangjames/Calico/wiki/Sensor-Models) for more information on the types of gyroscope models available.

## Accelerometer
An accelerometer senses the specific force at a point with respect to an inertial frame. It's location on a sensor rig is

$$\mathbf{t}^w_{ws} = \mathbf{t}^w_{wr} + \mathbf{R}^w_r\mathbf{t}^r_{rs}$$

The second time derivative of the sensor's position is

```math
\mathbf{\ddot{t}}^w_{ws} = \mathbf{\ddot{t}}^w_{wr} + \mathbf{R}^w_r\left({\left[\boldsymbol{\omega}^r_{wr}\right]_\times}^2+ \left[\boldsymbol{\dot{\omega}}^r_{wr}\right]_\times\right)\mathbf{t}^r_{rs}
```

When we including gravity $\mathbf{g}^w$, the specific force observed by the accelerometer is
```math
\mathbf{p}^w_{ws} = \left(\mathbf{\ddot{t}}^w_{wr} - \mathbf{g}^w\right) + 
    \mathbf{R}^w_r\left({\left[\boldsymbol{\omega}^r_{wr}\right]_\times}^2+ 
    \left[\boldsymbol{\dot{\omega}}^r_{wr}\right]_\times\right)\mathbf{t}^r_{rs}
```

Resolved in the sensor's reference frame, we get
```math
\mathbf{p}^s_{ws} = {\mathbf{R}^r_s}^T\left({\mathbf{R}^w_r}^T\left(\mathbf{\ddot{t}}^w_{wr} - \mathbf{g}^w\right) + \left({\left[\boldsymbol{\omega}^r_{wr}\right]_\times}^2+ \left[\boldsymbol{\dot{\omega}}^r_{wr}\right]_\times\right)\mathbf{t}^r_{rs}\right)
```

The motion transduces a signal in the accelerometer. The transduction typically results in a scaling and bias of the signal. The accelerometer output is thus:

$$\mathbf{f} = \mathbf{F}\left(\mathbf{p}^s_{ws}\right)$$

where $\mathbf{F}$ is some transduction model. See [Sensor Models](https://github.com/yangjames/Calico/wiki/Sensor-Models) for more information on the types of accelerometer models available.

## Sensor Rig Trajectory

<TODO>