<p align="center">
<img src="https://user-images.githubusercontent.com/4121640/229179345-57bafb62-6391-498c-8d01-dbe86f8d54d1.png" width=300 />
</p>

# Calico

Calico is a lightweight visual-inertial calibration library designed for rapid problem construction, debugging, and tool creation. Unlike other codebases that strictly contain standalone calibration tools made with specific hardware setups in mind, Calico is a flexible library with which you can build and change your **own tools** based on your hardware needs and limitations. As long your calibration problem is consistent with our [geometry paradigm](https://github.com/yangjames/Calico/wiki/The-Geometry-of-Calico-Problems), there is **no need** to change the formulation of the underlying optimization.

Some features of Calico include:

- Flexible auto-differentiable cost functors.
- Sensor intrinsics, extrinsics, and latency estimation.
- Addition of an arbitrary number of rigidly attached sensors.
- Measurement outlier tagging and exclusion.
- Robustifier kernels on a per-sensor basis.
- Addition of custom sensor intrinsics models.


# Getting Started
The main goal of this library is to make building and rebuilding optimization problems fast and easy. To get started, head to the [Installation page](https://github.com/yangjames/Calico/wiki/Installation) to install the library. Next, check out some example calibration workflows on our [Demos page](https://github.com/yangjames/Calico/wiki/Demos). Once you feel comfortable with the library, you can start building tools yourself.

To get a taste for how this library works, here's what an application for calibrating a stereo-camera plus IMU system might resemble:
```python
from calico import Camera, Accelerometer, Gyroscope
from calico import Trajectory, WorldModel
from calico import BatchOptimizer, SolverOptions, LossFunctionType


# Initialize all sensors and optimization objects.
trajectory, world_model = Trajectory(), WorldModel()
camera_left, camera_right, accel, gyro = Camera(), Camera(), Acceleometer(), Gyroscope(), 

...some initialization code...

# Calibrate stereo pair first.
camera_left.SetLossFunction(LossFunctionType.kCauchy, scale=1.0)  # Enable robust optimization.
camera_right.SetLossFunction(LossFunctionType.kCauchy, scale=1.0)
camera_left.EnableIntrinsicsEstimation(True)
camera_right.EnableIntrinsicsEstimation(True)
camera_right.EnableExtrinsicsEstimation(True)
camera_right.EnableLatencyEstimation(True)
optimizer = BatchOptimizer()
optimizer.AddTrajectory(trajectory)
optimizer.AddWorldModel(world_model)
optimizer.AddSensor(camera_left)
optimizer.AddSensor(camera_right)
summary = optimizer.Optimize()
print(summary.FullReport())

# Remove some outliers.
kOutlierThreshold = 25
ids_to_remove_left = list()
for measurement, residual in camera_left.GetMeasurementResidualPairs():
  if np.linalg.norm(residual) > kOutlierThreshold:
    ids_to_remove_left.append(measurement.id)
camera_left.MarkOutliersById(ids_to_remove_left)

# Refine camera intrinsics/extrinsics optimization with outliers excluded.
options = SovlerOptions()
options.minimizer_progress_to_stdout = True  # Verbose minimizer iterations
options.num_threads = 4  # multi-threaded normal equation solving
summary = optimizer.Optimize(options)

# Add IMU into the mix with camera parameters fixed.
camera_left.EnableIntrinsicsEstimation(False)
camera_right.EnableExtrinsicsEstimation(False)
camera_right.EnableIntrinsicsEstimation(False)
camera_right.EnableLatencyEstimation(False)

accel.EnableIntrinsicsEstimation(True)
accel.EnableExtrinsicsEstimation(True)
accel.EnableLatencyEstimation(True)
gyro.EnableIntrinsicsEstimation(True)
gyro.EnableExtrinsicsEstimation(True)
gyro.EnableLatencyEstimation(True)

optimizer.AddSensor(accel)
optimizer.AddSensor(gyro)
summary = optimizer.Optimize(options)
```