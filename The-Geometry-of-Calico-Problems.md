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

Sensor outputs are constructed by kinematically chaining the rigid bodies and landmarks through the sensor rig motion up through sensor extrinsics. This gives us sensor models as a function of sensor rig motion and rigid body/landmark poses.