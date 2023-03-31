<p align="center">
<img src="https://user-images.githubusercontent.com/4121640/229179345-57bafb62-6391-498c-8d01-dbe86f8d54d1.png" width=300 />
</p>

# Calico

Calico is a lightweight visual-inertial calibration library designed for rapid problem construction, debugging, and tool creation. Unlike other codebases that strictly contain standalone calibration tools made with specific hardware setups in mind, Calico is a flexible library with which you can build and change your **own tools** based on your hardware needs and limitations. As long as you follow our [geoemtry convention](https://github.com/yangjames/Calico/wiki/Geometry-Convention), there is **no need** to change the formulation of the underlying optimization for most applications.

Some features of Calico include:
1. Sensor intrinsics, extrinsics, and latency estimation.
2. Addition of an arbitrary number of rigidly attached sensors.
3. Measurement outlier tagging and exclusion.
4. Robustifier kernels on a per-sensor basis.
5. Addition of custom sensor intrinsics models.


# Example
Here's what a sample workflow for calibrating a stereo-camera plus IMU system might look something like the following:
```
from calico import Camera, Accelerometer, Gyroscope
from calico import Trajectory, WorldModel
from calico import BatchOptimizer, LossFunctionType

# Initialize all sensors and optimization objects.
trajectory, world_model = Trajectory(), WorldModel()
camera_left, camera_right, accel, gyro = Camera(), Camera(), Acceleometer(), Gyroscope(), 

...some initialization code...

# Calibrate stereo pair first.
camera_left.SetLossFunction(LossFunctionType.kCauchy, scale=1.0)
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

# Remove outliers

```