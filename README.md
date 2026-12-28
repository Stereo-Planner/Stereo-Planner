# Stereo-Planner: Learning Stereo-to-Trajectory Planning for Zero-Shot Sim-to-Real Quadrotor Navigation
<p align="center">
<a href="https://stereo-planner.github.io/"><img src="https://img.shields.io/badge/Website-stereo--planner.github.io-blue.svg?style=flat-square" alt="Website" /></a>
<a href="https://arxiv.org/abs/2610.15560"><img src="https://img.shields.io/badge/ArXiv-2610.15560-b31b1b.svg?style=flat-square" alt="Arxiv" /></a>
<a href="https://youtu.be/sgBRB45IetU"><img src="https://badges.aleen42.com/src/youtube.svg" alt="YouTube" /></a>
<a href="https://www.bilibili.com/video/BV1nAsr6UEo7"><img src="https://img.shields.io/badge/哔哩哔哩-Bilibili-fb7299" alt="Bilibili" /></a>
<a href="hardware/"><img src="https://img.shields.io/badge/Hardware-Open_Source-brightgreen.svg?style=flat-square" alt="Open-source hardware" /></a>
</p>

## News
- **[2026-12-28]** The Stereo-MAV [hardware](hardware/) is now open source: CAD models, fabrication files and bill of materials.
- **[2026-10-14]** The [preprint](https://arxiv.org/abs/2610.15560) is available on arXiv.

## Overview
Stereo-Planner is an end-to-end vision-to-action framework that directly generates agile, collision-free trajectories from onboard stereo RGB observations and enables zero-shot sim-to-real transfer without explicit depth reconstruction or dedicated depth sensors.

![Network Architecture](doc/NetworkArchitecture.jpg)

Training exclusively on simulation data enables agile flight in real-world environments.

<div align="center">
  <img src="doc/RealFlightTraj.gif" alt="Real-world flight trajectory" width="99%" /><br />
  <em>Zero-Shot Flight in the Real World at Over 7 m/s</em>
</div>

<p align="center">
  <img src="doc/RealFlightTPV.gif" alt="Third-person view of real-world flight" width="49%" />
  <img src="doc/RealFlightFPV.gif" alt="First-person view of real-world flight" width="49%" /><br />
  <em>Third-Person View (left) · First-Person View (right)</em>
</p>

Our simulator, built on the Unity game engine, enables plug-and-play scene construction using assets from the [Unity Asset Store](https://assetstore.unity.com/) and will be released as open source.

<p align="center">
  <img src="doc/Forest10mpsTest.gif" alt="Forest simulation flight test at 10 m/s" width="49%" />
  <img src="doc/Industy10mpsTest.gif" alt="Industrial simulation flight test at 10 m/s" width="49%" /><br />
  <em>Forest Flight at 10 m/s (left) · Industrial Flight at 10 m/s (right)</em>
</p>

Our drone, Stereo-MAV, is now open source. The SOLIDWORKS CAD files, STEP model, 3D-printing and laser-cutting files, and bill of materials are available in [hardware/](hardware/).

<div align="center">
  <img src="doc/Platform.jpg" alt="Drone hardware platform" width="99%" />
</div>

## Acknowledgments
This project builds on [Depth Anything V3](https://github.com/ByteDance-Seed/depth-anything-3). We thank the authors for their excellent work!

## Additional Information
The [website](https://stereo-planner.github.io/) and [preprint](https://arxiv.org/abs/2610.15560) are available. If you find this work useful, please consider giving this repository a star ⭐. 

```bibtex
@article{shen2026stereoplanner,
  title   = {Stereo-Planner: Learning Stereo-to-Trajectory Planning for Zero-Shot Sim-to-Real Quadrotor Navigation},
  author  = {Shen, Hongming and Lu, Junjie and Chen, Xun and Wang, Wei and Xu, Xinhang and Tian, Bailing and Xie, Lihua},
  journal = {arXiv preprint arXiv:2610.15560},
  year    = {2026},
  doi     = {10.48550/arXiv.2610.15560},
  url     = {https://arxiv.org/abs/2610.15560}
}
```
