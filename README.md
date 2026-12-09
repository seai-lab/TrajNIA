# TrajNIA

Official repository of **TrajNIA: Neural Implicit Attention with Kinematic and Geometric Priors for Continuous Trajectory Imputation**.

> **Status:** the paper is currently under review at *IEEE Transactions on Knowledge and Data Engineering (TKDE)*. The code, data processing scripts, and trained models will be released in this repository after the review process.

## Overview

TrajNIA recovers a trajectory at arbitrary query timestamps from sparse and irregularly sampled observations, without using road networks. It combines a trajectory encoder, a neural implicit temporal attention (NITA) module, and knowledge-guided dual-branch decoding. The Speed Decoder predicts the average velocity from the last observation, the Offset Decoder refines a spline interpolation, and a context-aware gate fuses the two predictions. The experiments cover taxi (Beijing, San Francisco, Porto), vessel (Ushant AIS), and pedestrian and cyclist (GeoLife) trajectories.

## Citation

The citation will be added once the paper is published.
