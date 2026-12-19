# ITGDet

**Leveraging Inter-Target Geometry for RGB–Thermal UAV Detection with Missing Visible Cues**

> **Release status**  
> We plan to release the code and data here once the paper is accepted. This repository currently contains the project overview.

## Overview

How can a detector place a bounding box in an RGB image when a UAV is visible only in the thermal image?

ITGDet uses other UAVs visible in both views as geometric references. Their correspondences help project thermal detections into RGB coordinates, even when the target itself has no visible counterpart.

## Method

- **Disparity-Guided Infrared Compensation (DGIC)** estimates a shared transformation from predicted correspondences. It then uses relative target sizes and projection residuals to adjust individual box centers.
- **Multi-Level Box Refinement (MLBR)** combines RGB features at two resolutions to refine the four sides of each box retained after joint non-maximum suppression.

## Data

The **Parallax-Aware Virtual Stereo Scene Generator (PAVS-Gen)** estimates imaging geometry from real RGB–thermal pairs. We use it to construct controlled multi-UAV scenes from Anti-UAV, UAV-CB and MMFW-UAV.

Each thermal image contains five UAVs. One or two are omitted from the RGB image, while all five reference boxes are retained in RGB coordinates. This setup lets us evaluate how well the detector localizes UAVs with missing visible cues.

Data access instructions will accompany the release. The original datasets remain subject to their respective terms of use.
