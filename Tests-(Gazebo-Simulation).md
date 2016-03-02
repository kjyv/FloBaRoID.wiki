It seems that because of gazebo not measuring joint torques properly (more or less only the applied forces), we get nonlinear relationships and therefore a little wrong estimation.

Target values: ![](https://i.imgsafe.org/ef46961.png)
Measured values: ![](http://i.imgsafe.org/4c96c8a.png)
Measured torques (from gazebo): ![Measured Torques from Gazebo](https://i.imgsafe.org/ba75770.png)
Estimated torques (standard parameters from CAD, numeric regressor from iDynTree): ![](https://i.imgsafe.org/bfa21b7.png)
Estimated torques (identified base parameters, iDynTree): ![](https://i.imgsafe.org/beeaaf4.png)
Estimated torques (identified standard parameters. iDynTree): ![](https://i.imgsafe.org/c071025.png)
Estimated torques (identified base parameters, symbolic regressor from Robotran): ![](http://i.imgsafe.org/4d02640.png)