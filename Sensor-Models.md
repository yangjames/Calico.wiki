# Quick links
- [Camera](https://github.com/yangjames/Calico/wiki/Sensor-Models#camera)
    - [5-parameter OpenCV](https://github.com/yangjames/Calico/wiki/Sensor-Models#5-parameter-opencv-model)
    - [Kannala-Brandt](https://github.com/yangjames/Calico/wiki/Sensor-Models#kannala-brandt-model)
    - [Double-Sphere](https://github.com/yangjames/Calico/wiki/Sensor-Models#double-sphere-model)
    - [Field of View](https://github.com/yangjames/Calico/wiki/Sensor-Models#field-of-view-model)
- [Gyroscope](https://github.com/yangjames/Calico/wiki/Sensor-Models#gyroscope)
    - [Isotropic scale](https://github.com/yangjames/Calico/wiki/Sensor-Models#isotropic-scale)
    - [Isotropic scale and bias](https://github.com/yangjames/Calico/wiki/Sensor-Models#isotropic-scale-and-bias)
    - [VectorNav](https://github.com/yangjames/Calico/wiki/Sensor-Models#vectornav)
- [Accelerometer](https://github.com/yangjames/Calico/wiki/Sensor-Models#accelerometer)
    - [Isotropic scale](https://github.com/yangjames/Calico/wiki/Sensor-Models#isotropic-scale-1)
    - [Isotropic scale and bias](https://github.com/yangjames/Calico/wiki/Sensor-Models#isotropic-scale-and-bias-1)
    - [VectorNav](https://github.com/yangjames/Calico/wiki/Sensor-Models#vectornav-1)

# Camera

Cameras project a point in space resolved in the camera frame into the image space as a pixel with a set of parameters:

$\mathbf{t}^s_{sx}$ is the world point resolved in the camera frame.

$\mathbf{p}$ is pixel location of that point as observed by the camera.

$\boldsymbol{\beta}$ is a vector of intrinsics parameters.

$\mathbf{P}$ is the projection function.

```math
\mathbf{p} = \mathbf{P}\left(\mathbf{t}^s_{sx}, \boldsymbol{\beta}\right)
```
```math
\mathbf{t}^s_{sx} = \left[\begin{matrix}t_x\\t_y\\t_z\end{matrix}\right]
```

For the derivation of $\mathbf{t}^s_{sx}$, see [here](https://github.com/yangjames/Calico/wiki/The-Geometry-of-Calico-Problems#camera).

## 5-parameter OpenCv Model

[Original paper (Brown)](http://close-range.com/docs/Decentering_Distortion_of_Lenses_Brown_1966_may_444-462.pdf)

[Original paper (Conrady)](https://watermark.silverchair.com/mnras79-0384.pdf?token=AQECAHi208BE49Ooan9kkhW_Ercy7Dm3ZL_9Cf3qfKAc485ysgAAAsowggLGBgkqhkiG9w0BBwagggK3MIICswIBADCCAqwGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMRAv6CC4BtTKsdgA_AgEQgIICfS9QiUqY6e7S16lLongokzxluTXQavgH0XxtrCNPkSQCneQDfgvSVEJIJq_-VhtGtw9LjPMUATVUImDi25bbvJFSu26hVDgPhB0QX5eX_dZ1oOBBwI-w7-B0NvpLWYI1ydC6xqC591ZZsXIHeM9UfP7NtvzztmQ9K3gOMSgU6N3Vythq4cXdduCqJAEfCQnMNdSPBZtNLG86Ekr8eKbm8Nws6sYs42dUC-eDA9XfBpsUSI2UZHPJPQi3V1UDGH128Oj4dJlzuJDtS33qPJfFyR9FoeBqHaQF1oE9X5rUFYNJUstYuk1nduxtAHDMjbqHjFwowKE6I7wSsd9ZypYZso2L1jnRbw_78czIBbFnCFIS15cCoT4A3EIoz4wJDvA8ZUqEoHaMGC3g0NKIokGJPk44LpiwtOgdYT9B7J5d7sXkMwa_1p2AFH0369VLuyyNaO77kZzJAJeLuL0q30ewZomUlUUpxNbzmYlpEWpnYg6Ue6-OTFv2GQiWkror6nTvQ5urpSsjEZhy0_PVxg0bBx7gsfTlpZC5ngd8hCpLtGjduEyZ6Zu1es6wGCQo1mw7AgzKPghEHZSB9jOqeQgLSVYfoTZ4uiD0Q3I0mLseYBWCBBHfaNeJLgs2b_g4LcuP8RCWOs-IiRHfr07_RyulcLxyHOBgauFWxLva5os9RD1QPVEiP8k9rrEJhuux0Fu7bMEcH6nHov-k2ZoEoi9dqT-b-dXzKEnfdkUgE1A4-BuXRnjnGEJj2hBHM4CekYWrZXvSkfGYZBfZGKay6XE40Hf78-A49vD1RKgchVBjg4mM0UolMBsE_ueT8906JwEhV-wzKcGLIAuyruhj9qs)

[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1OpenCv5Model.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}f&,&c_x&,&c_y&,&k_1&,&k_2&,&p_1&,&p_2&,&k_3\end{matrix}\right]
```
$f$ = focal length

$c_x, c_y$ = image center

$k_1, k_2, k_3$ = Radial distortion parameters

$p_1, p_2$ = Tangential distortion parameters



```math
\mathbf{P}\left(\mathbf{t}^s_{sx_i}, \boldsymbol{\beta}\right) = \left[\begin{matrix}f & 0 \\ 0 & f \end{matrix}\right]\mathbf{p}_d + \left[\begin{array}{c}c_x\\c_y\end{array}\right]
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

## Kannala-Brandt Model

[Orignal paper](http://michel.thoby.free.fr/Blur_Panorama/Nikkor10-5mm_or_Sigma8mm/Patents_and_descriptive_documents/Kannala_Brandt_ICPR2004.pdf)

[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1KannalaBrandtModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}f&,&c_x&,&c_y&,&k_1&,&k_2&,&k_3&,&k_4\end{matrix}\right]
```
$f$ = focal length

$c_x, c_y$ = image center

$k_1, k_2, k_3, k_4$ = Radial distortion parameters

```math
\mathbf{P}\left(\mathbf{t}^s_{sx_i}, \boldsymbol{\beta}\right) = \left[\begin{matrix}f&0\\0&f\end{matrix}\right]\mathbf{p}_d +
  \left[\begin{matrix}c_x\\c_y\end{matrix}\right]
```
```math
\mathbf{p}_d = \frac{\theta_d}{r}\mathbf{p}_m
```
```math
 \theta_d = \theta + k_1\theta^3 + k_2\theta^5 + k_3\theta^7 + k_4\theta^9
```
```math
 \theta = \arctan\left(r\right)
```
```math
 r^2 = {\mathbf{p}_m}^T\mathbf{p}_m
```
```math
 \mathbf{p}_m = \left[\begin{matrix}t_x / t_z\\t_y/t_z\end{matrix}\right]
```

## Double Sphere Model

[Original paper](https://arxiv.org/pdf/1807.08957.pdf)

[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1DoubleSphereModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}f&,&c_x&,&c_y&,&\xi&,&\alpha\end{matrix}\right]
```
$f$ = focal length

$c_x, c_y$ = image center

$\xi, \alpha$ = distortion parameters

```math
\mathbf{P}\left(\mathbf{t}^s_{sx_i}, \boldsymbol{\beta}\right) = \left[\begin{matrix}f&0\\0&f\end{matrix}\right]\mathbf{p}_d +
  \left[\begin{matrix}c_x\\c_y\end{matrix}\right]
```
```math
\mathbf{p}_d = \left(\alpha d +
          \left(1-\alpha\right)
          \left(\xi r+t_z\right)\right)^{-1}
          \left[\begin{matrix}t_x\\t_y\end{matrix}\right]\\
```
```math
d = \sqrt{r^2\left(1 + \xi^2\right) + 2\xi r t_z}
```
```math
r^2 = {\mathbf{t}^s_{sx}}^T\mathbf{t}^s_{sx}
```
## Field of View Model

[Original paper](https://hal.inria.fr/inria-00267247/document)

[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1FieldOfViewModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}f&,&c_x&,&c_y&,&w\end{matrix}\right]
```
$f$ = focal length

$c_x, c_y$ = image center

$w$ = distortion parameter

```math
\mathbf{P}\left(\mathbf{t}^s_{sx_i}, \boldsymbol{\beta}\right) = \left[\begin{matrix}f&0\\0&f\end{matrix}\right]\mathbf{p}_d +
  \left[\begin{matrix}c_x\\c_y\end{matrix}\right]
```
```math
\mathbf{p}_d = \frac{r_d}{r_u}\mathbf{p}_m
```
```math
r_d = \frac{\tan^{-1}\left(2r_u\tan(w/2)\right)}{w}
```
```math
r_u = {\mathbf{p}_m}^T\mathbf{p}_m
```
```math
\mathbf{p}_m = \left[\begin{matrix}t_x/t_z\\t_y/t_z\end{matrix}\right]
```
# Gyroscope

Gyroscopes transduce angular velocity motion to a 3-D measurement vector:

$\boldsymbol{\omega}^s_{ws}$ is the gyroscope's angular velocity w.r.t. the world resolved in the gyroscope frame.

$\mathbf{f}$ is measurement vector produced by the gyroscope.

$\boldsymbol{\beta}$ is a vector of intrinsics parameters.

$\mathbf{F}$ is the transduction function.

```math
\mathbf{f} = \mathbf{F}\left(\boldsymbol{\omega}^s_{ws}, \boldsymbol{\beta}\right)
```

For the derivation of $\boldsymbol{\omega}^s_{ws}$, see [here](https://github.com/yangjames/Calico/wiki/The-Geometry-of-Calico-Problems#gyroscope).

## Isotropic Scale
[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1GyroscopeScaleOnlyModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}s\end{matrix}\right]
```
$s$ = scale

```math
\mathbf{F}\left(\boldsymbol{\omega}^s_{ws}, \boldsymbol{\beta}\right) = s\boldsymbol{\omega}^s_{ws} 
```

## Isotropic Scale and Bias
[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1GyroscopeScaleAndBiasModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}s&,&b_x&,&b_y&,&b_z\end{matrix}\right]
```
$s$ = scale

```math
\mathbf{F}\left(\boldsymbol{\omega}^s_{ws}, \boldsymbol{\beta}\right) = s\boldsymbol{\omega}^s_{ws} + \left[\begin{matrix}b_x\\b_y\\b_z\end{matrix}\right]
```

## VectorNav

[Equation source](https://www.vectornav.com/resources/inertial-navigation-primer/specifications--and--error-budgets/specs-imucal)

[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1GyroscopeVectorNavModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}s_x&,&s_y&,&s_z&,&a_1&,&a_2&,&a_3&,&a_4&,&a_5&,&a_6&,&b_x&,&b_y&,&b_z\end{matrix}\right]
```

$s_x, s_y, s_z$ = scale

$a_1, ..., a_6$ = misalignment

$b_x, b_y, b_z$ = bias

```math
\mathbf{F}\left(\boldsymbol{\omega}^s_{ws}, \boldsymbol{\beta}\right) = 
  \left[\begin{matrix}
      s_x & 0 & 0\\
      0 & s_y & 0\\
      0 & 0 & s_z
  \end{matrix}\right]
  \left[\begin{matrix}
      1 & a_1 & a_2\\
      a_3 & 1 & a_4\\
      a_5 & a_6 & 1
  \end{matrix}\right]
  \boldsymbol{\omega}^s_{ws} + \left[\begin{matrix}b_x\\b_y\\b_z\end{matrix}\right]
```

# Accelerometer
Accelerometers transduce the specific force at the sensor's location referenced to an inertial frame into a 3-D measurement vector:

$\mathbf{p}^s_{ws}$ is the specific force observed by the accelerometer w.r.t. the world resolved in the accelerometer's frame.

$\mathbf{f}$ is measurement vector produced by the gyroscope.

$\boldsymbol{\beta}$ is a vector of intrinsics parameters.

$\mathbf{F}$ is the transduction function.

```math
\mathbf{f} = \mathbf{F}\left(\mathbf{p}^s_{ws}, \boldsymbol{\beta}\right)
```

For the derivation of $\mathbf{p}^s_{ws}$, see [here](https://github.com/yangjames/Calico/wiki/The-Geometry-of-Calico-Problems#accelerometer).

## Isotropic Scale
[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1GyroscopeScaleOnlyModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}s\end{matrix}\right]
```
$s$ = scale

```math
\mathbf{F}\left(\mathbf{p}^s_{ws}, \boldsymbol{\beta}\right) = s\mathbf{p}^s_{ws} 
```

## Isotropic Scale and Bias
[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1GyroscopeScaleAndBiasModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}s&,&b_x&,&b_y&,&b_z\end{matrix}\right]
```
$s$ = scale

```math
\mathbf{F}\left(\mathbf{p}^s_{ws}, \boldsymbol{\beta}\right) = s\mathbf{p}^s_{ws} + \left[\begin{matrix}b_x\\b_y\\b_z\end{matrix}\right]
```

## VectorNav

[Equation source](https://www.vectornav.com/resources/inertial-navigation-primer/specifications--and--error-budgets/specs-imucal)

[Link to API](https://yangjames.github.io/Calico/doc/html/classcalico_1_1sensors_1_1AccelerometerVectorNavModel.html)

```math
\boldsymbol{\beta} = \left[\begin{matrix}s_x&,&s_y&,&s_z&,&a_1&,&a_2&,&a_3&,&a_4&,&a_5&,&a_6&,&b_x&,&b_y&,&b_z\end{matrix}\right]
```

$s_x, s_y, s_z$ = scale

$a_1, ..., a_6$ = misalignment

$b_x, b_y, b_z$ = bias

```math
\mathbf{F}\left(\mathbf{p}^s_{ws}, \boldsymbol{\beta}\right) = 
  \left[\begin{matrix}
      s_x & 0 & 0\\
      0 & s_y & 0\\
      0 & 0 & s_z
  \end{matrix}\right]
  \left[\begin{matrix}
      1 & a_1 & a_2\\
      a_3 & 1 & a_4\\
      a_5 & a_6 & 1
  \end{matrix}\right]
  \mathbf{p}^s_{ws} + \left[\begin{matrix}b_x\\b_y\\b_z\end{matrix}\right]
```