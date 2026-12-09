# AM-SLAM

**A High-Precision Pose Measurement and Environmental Reconstruction System via Ambiguity-Free Marker-Based Visual Metrology**

Kang An, Yuan Rao, Junyu Dong, Sheng Chen, and Hao Fan

## Overview

AM-SLAM is an ambiguity-free marker-based visual metrology framework designed for high-precision pose measurement and environmental reconstruction in industrial environments.

Built upon UcoSLAM, AM-SLAM exploits the inherent structural information of planar markers to resolve marker pose ambiguity and enhance geometric consistency through hybrid-feature joint optimization.

## Key Contributions

- **Motion-Aware Marker Pose Ambiguity Resolution:** Resolves planar marker pose ambiguity through motion-aware weighted plane fitting of reconstructed structural lines, suppressing ambiguity-induced systematic measurement errors.

- **Hybrid-Feature Joint Optimization:** Jointly optimizes points, lines, and markers through homogeneous and heterogeneous geometric constraints to improve pose measurement accuracy and geometric reconstruction fidelity.

- **Efficient Structural Feature Processing:** Optimizes marker structural-line extraction and keyframe-based processing to maintain competitive computational efficiency.

- **Environmental Adaptability:** Achieves improved measurement performance in marker-deployed environments while maintaining competitive pose estimation accuracy in complex environments without artificial markers.

## Experimental Evaluation

AM-SLAM is extensively evaluated on three datasets:

- **SPM Dataset:** Pose measurement accuracy, marker pose ambiguity resolution, geometric reconstruction, and computational efficiency.
- **Self-Collected Dataset:** Distance-dependent marker pose ambiguity and reconstruction reliability.
- **EuRoC Dataset:** Pose estimation performance in complex environments with abundant natural features.

Additional ablation studies, sensitivity analyses, and Monte Carlo simulations are conducted to characterize the effectiveness, robustness, and measurement uncertainty of the proposed framework.

## Release Status

This repository is currently being prepared for public release.

The source code, self-collected dataset, and related reproducibility resources are planned for public release upon acceptance of the associated manuscript.

## Citation

Citation information will be updated upon publication of the paper.

## Acknowledgments

AM-SLAM builds upon the [UcoSLAM](https://github.com/ucoslam/ucoslam) framework. We gratefully acknowledge the authors of UcoSLAM and the researchers who have made their datasets and implementations publicly available.
