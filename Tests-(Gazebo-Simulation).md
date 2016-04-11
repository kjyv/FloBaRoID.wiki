Gazebo does not measure joint torques properly (more or less only the applied forces, see https://bitbucket.org/osrf/gazebo/issues/1321/proper-joint-torque-feedback), we get nonlinear relationships and therefore the estimation with the identified parameters is still quite off.

Target values: ![](https://i.imgsafe.org/ef46961.png)
Measured torques (from gazebo): ![Measured Torques from Gazebo](http://i.imgsafe.org/4c2ac24.png)
Estimated torques (standard parameters from CAD, numeric regressor from iDynTree): ![](http://i.imgsafe.org/f09b03f.png)
Estimated torques (identified base parameters, iDynTree): ![](http://i.imgsafe.org/4b6ffd7.png)
Estimated torques (identified standard parameters. iDynTree): ![](http://i.imgsafe.org/fdf1274.png)
Estimated torques (identified base parameters, symbolic regressor from Robotran): ![](http://i.imgsafe.org/712b23c.png)