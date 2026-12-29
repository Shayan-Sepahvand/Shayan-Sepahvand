# Robotics and control projects

[Shayan Sepahvand](./README.md) · [Publications and talks](./PUBLICATIONS.md)

[Aerial manipulation](#aerial-manipulation) · [Flight and perception](#flight-and-perception) · [Computer vision](#computer-vision) · [Embedded control](#embedded-and-industrial-control) · [Forks](#contributions-to-forks)

## Aerial manipulation

### Dual-arm valve turning

To turn a valve, the two arms have to move together while maintaining a grip. Each arm bends under load, and its motion changes the forces on the aircraft. We modelled the arms with Cosserat rod theory and used constrained inverse dynamics to coordinate the two tips. Admittance control adjusts their positions as the grip force changes.

[![Illustration of two flexible arms extending from a multirotor to opposite sides of a valve](https://raw.githubusercontent.com/Shayan-Sepahvand/DACM_Valve/main/assets/banner.png)](https://github.com/Shayan-Sepahvand/DACM_Valve)

- **Hardware trial.** We commanded a 45° rotation of a 10 cm cylindrical valve surrogate, with a target normal force of 1.5 N per arm. We estimated contact forces from calibrated motor currents.
- **Model benchmark.** Across 100 test states, median computation time was 0.558 ms for the strain-based model and 8.580 ms for the constant-curvature model. These timings cover the dynamics calculation alone.
- **Simulation.** The proposed controller reduced force-tracking error in all four comparisons. The baseline had lower position error in three of them.

[Paper](https://doi.org/10.1016/j.mechmachtheory.2026.106706) · [Results and figures](https://github.com/Shayan-Sepahvand/DACM_Valve) · [BibTeX](https://github.com/Shayan-Sepahvand/DACM_Valve/blob/main/CITATION.bib)

### Vision and force control

A camera mounted near the tool sees how the arm is aligned with a surface. A force sensor measures how hard the tip presses against it. I use line features in the image to guide the tool and regulate the force perpendicular to the surface. The challenge is to maintain contact as the aircraft moves and the arm bends.

[Hybrid control preprint](https://arxiv.org/abs/2604.18961) · [Interaction control talk](https://www.torontomu.ca/content/dam/rmal/TMU_INRIA_Collaborative_Workshop.pdf)

### When does coupling between the aircraft and arm matter?

We compared models that retain or omit the dynamic coupling between the aircraft and the arm. In open-loop simulations, the predicted motions diverged under some inputs. With visual feedback, the simpler model achieved comparable tracking accuracy at lower computational cost in the cases we tested.

[ICUAS 2026 paper](https://doi.org/10.1109/ICUAS69441.2026.11598604) · [Open manuscript](https://arxiv.org/abs/2602.18684) · [Earlier work on adaptive control](https://publications.gc.ca/collections/collection_2023/cnrc-nrc/NR16-424-2023-eng.pdf#page=28)

## Flight and perception

### Tracking a moving vehicle

In the [flight demonstration](./output2.gif), the onboard camera sees four markers on a moving vehicle. The controller uses their arrangement in the image to adjust the quadrotor’s position and yaw. We studied how a self-organizing neural network could compensate for uncertainties during tracking, then evaluated the approach in Gazebo and in flight.

The [ROS-IBVS repository](https://github.com/Shayan-Sepahvand/ROS-IBVS) contains [point-based simulation code](https://github.com/Shayan-Sepahvand/ROS-IBVS/blob/main/src/mibvs/src/ibvs_point_sim.py) and an [experimental neural controller](https://github.com/Shayan-Sepahvand/ROS-IBVS/blob/main/src/mibvs/src/sonn_ibvs_exp.py). The latter uses placeholder position values. The README describes a point-based launch sequence. See the [journal article](https://doi.org/10.1007/s12555-024-0367-5) for the evaluated method.

### Tracking without markers

In a second study, a convolutional neural network detected keypoints directly in monocular images. In Gazebo, the system could still track the target under partial occlusion, clutter and changes in lighting. A change of background proved more difficult.

[Demo GIF](./output3.gif) · [Video](https://www.youtube.com/watch?v=Dd2Her8Ly-E) · [ICUAS 2025 paper](https://doi.org/10.1109/ICUAS65942.2025.11007902) · [Open manuscript](https://arxiv.org/abs/2503.23171)

### Choosing a landing site

We used RGB-D images to assess the terrain and fuzzy logic to score possible landing sites. A sparse map built with visual SLAM helped assess the candidates, and visual feedback guided the descent. The [simulation study](https://doi.org/10.3390/drones8100594) and [flight experiments](https://doi.org/10.1109/DASC66011.2025.11257215) document the two stages of this work.

The [Python archive](https://github.com/Shayan-Sepahvand/quadrotor_landing) contains selected perception and plotting scripts. The [coverage guide](https://github.com/Shayan-Sepahvand/quadrotor_landing/blob/main/docs/PAPER_CORRESPONDENCE.md) identifies the available components and the missing landing controller.

[Landing demo](./output.gif) · [Fuzzy inference](https://github.com/Shayan-Sepahvand/quadrotor_landing/blob/main/src/fuzz.py) · [Sensor processing](https://github.com/Shayan-Sepahvand/quadrotor_landing/blob/main/src/rgbImageSubscriber.py)

## Computer vision

### Estimating a continuum arm’s joint angle

In [CCR-IK](https://github.com/Shayan-Sepahvand/CCR-IK), a fixed camera observes a tendon-driven arm. We adapted VGG-16 to estimate the joint angle directly from an image, then tested how image noise affected the estimate. The repository pairs **999 images** with joint labels.

<p align="center">
  <a href="https://github.com/Shayan-Sepahvand/CCR-IK/tree/main/dataset">
    <img src="https://raw.githubusercontent.com/Shayan-Sepahvand/CCR-IK/main/results/dataset_images.png" width="585" alt="Six camera images showing the arm bending to different labelled joint angles in radians">
  </a>
</p>

[Arm demo](./CCR_Demo_Short.gif) · [Images and labels](https://github.com/Shayan-Sepahvand/CCR-IK/tree/main/dataset) · [Training notebook](https://github.com/Shayan-Sepahvand/CCR-IK/blob/main/scripts/Training_CNN.ipynb) · [Noise tests](https://github.com/Shayan-Sepahvand/CCR-IK/blob/main/scripts/Test_CNN_for_noise.ipynb) · [CRV paper](https://doi.org/10.21428/d82e957c.d8706a7c)

### BinTracker

[BinTracker](https://github.com/Shayan-Sepahvand/BinTracker) reconstructs the path of an industrial waste bin from monocular video. I fine-tuned YOLOv10 to locate the bin, used its known dimensions and camera calibration to estimate depth, then transformed the positions into world coordinates. An optional Kalman filter smooths the trajectory.

To trace a detection through the pipeline, follow the same `frame_id` across the three result files. Each contains **833 observations**.

| Output | What to inspect |
| --- | --- |
| [Image detections](https://github.com/Shayan-Sepahvand/BinTracker/blob/master/results/1a.csv) | The two pixel corners of the bounding box |
| [Camera coordinates](https://github.com/Shayan-Sepahvand/BinTracker/blob/master/results/2b.csv) | Estimated 3D position relative to the camera and detection confidence |
| [World coordinates](https://github.com/Shayan-Sepahvand/BinTracker/blob/master/results/2c.csv) | The same position in the camera and world frames |

[Training](https://github.com/Shayan-Sepahvand/BinTracker/blob/master/train.py) · [Tracking code](https://github.com/Shayan-Sepahvand/BinTracker/blob/master/track_bin.py) · [Top-down path](https://github.com/Shayan-Sepahvand/BinTracker/blob/master/results/trajectory.png) · [Raw and filtered positions](https://github.com/Shayan-Sepahvand/BinTracker/blob/master/results/trajectory_kf_vs_raw.png)

## Embedded and industrial control

- **Motor drives.** I programmed single- and dual-motor current control in C on TI C2000 microcontrollers and tuned the current loops for stable torque.
- **Robot hardware.** I assembled tendon-driven arms, integrated cameras and force sensors, and connected flight controllers to Jetson computers through ROS and MAVROS.
- **Nonlinear control.** My master’s research at Shahid Beheshti University focused on neural and fuzzy controllers for trajectory tracking. Related studies cover [multivariable control and robot locomotion](./PUBLICATIONS.md#journal-articles) as well as [synchronization and system identification](./PUBLICATIONS.md#conference-papers).
- **Process control.** For my undergraduate project, I designed a fractional-order PID controller to regulate liquid level in a process tank.

## Contributions to forks

These are changes I made in my own copies of existing open-source projects.

| Fork | My changes | Original project |
| --- | --- | --- |
| [line_matching](https://github.com/Shayan-Sepahvand/line_matching) | Updated the OpenCV build and the [test program’s command-line handling](https://github.com/Shayan-Sepahvand/line_matching/commit/bcfe74ded95954de1e4de9626285d8225cc8f017). | [HanjieLuo](https://github.com/HanjieLuo/line_matching) |
| [LBD_Descriptor](https://github.com/Shayan-Sepahvand/LBD_Descriptor) | Revised [line descriptor calculations](https://github.com/Shayan-Sepahvand/LBD_Descriptor/commit/4a0b3046c23e2ff1ee6add9ba607ee22246547df) and documented the two-image test. | [mtamburrano](https://github.com/mtamburrano/LBD_Descriptor) |
| [bebop_simulator](https://github.com/Shayan-Sepahvand/bebop_simulator) | Adjusted the [Gazebo launch settings](https://github.com/Shayan-Sepahvand/bebop_simulator/commit/9515e3f4f9a36b0c3fdbf8276a35afb8062e7f87) and the robot model’s visual and collision geometry. | [gstavrinos](https://github.com/gstavrinos/bebop_simulator) |

[Back to profile](./README.md) · [Publications and talks](./PUBLICATIONS.md)
