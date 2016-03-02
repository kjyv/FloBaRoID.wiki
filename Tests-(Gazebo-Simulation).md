It seems that because of gazebo not measuring joint torques properly (more or less only the applied forces), we get nonlinear relationships and therefore wrong estimation. Interestingly, the estimation from robotran is much closer than iDynTree, for what reason? (might not mean much though, as it is unknown of what quality the gazebo errors are compared to real world problems).

Target values: ![](https://i.imgsafe.org/ef46961.png)
Measured values: ![](https://i.imgsafe.org/f00710e.png)
Measured torques (from gazebo): ![Measured Torques from Gazebo](https://i.imgsafe.org/ba75770.png)
Estimated torques (standard parameters from CAD, numeric regressor from iDynTree): ![](https://i.imgsafe.org/bfa21b7.png)
Estimated torques (identified base parameters, iDynTree): ![](https://i.imgsafe.org/beeaaf4.png)
Estimated torques (identified standard parameters. iDynTree): ![](https://i.imgsafe.org/c071025.png)
Estimated torques (identified base parameters, symbolic regressor from Robotran): ![](https://i.imgsafe.org/be27361.png)