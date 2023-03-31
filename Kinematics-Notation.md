# Introduction

Throughout this codebase, we use the kinematics notation by J. Farrell as presented in his book Aided Navigation[1].

# Reference frame names and symbols
* World frame ($w$)
    * An inertial frame which serves as the common frame for all sensors, sensor rigs, and rigid bodies. By default, we consider its z-axis aligned with gravity such that gravity is a negative quantity in the z-direction.
* Sensor rig frame is denoted as 
# Rotations
Rotations in this codebase are represented in three forms: a 3x3 direction cosine matrix (also known as a rotation matrix) $\mathbf{R}$, a 4-dimensional quaternion vector $q$, or a 3-dimensional encoded axis-angle vector $\boldsymbol{\phi}$. All rotations are described using the "from" notation, where a superscript indicates the target frame and a subscript indicates the source frame. 
$$\mathbf{R}^w_r$$



# Citations
[1]: J. A. Farrell, Aided Navigation Systems: GPS and High Rate Sensors, New York, NY, McGraw-Hill, 552 pages, 2008.