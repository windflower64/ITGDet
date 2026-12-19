# ITGDet

**Leveraging Inter-Target Geometry for RGB–Thermal UAV Detection with Missing Visible Cues**

> **Code and data release**<br>
> We will release the ITGDet code and the PAVS-Gen data here upon acceptance of the paper. The figures below preview the method and experiments. Code and data are not yet available for download.

## Localizing a UAV visible only in thermal imagery

![Thermal and RGB views of three reference UAVs and a fourth UAV visible only in thermal imagery, with a close-up of its projected box](assets/itg_case.png)

**UAV-CB validation example · `cloud_1_000379`.** The thermal image shows **T**, but the RGB image contains only sky at its location. ITGDet uses UAVs **A, B and C** as geometric references to estimate where T belongs in RGB coordinates.

In the close-up, the shared projection (pink) places the box slightly too low. The scale-aware correction moves it **2.19 pixels upward**, increasing its IoU with the annotated box (cyan) **from 0.479 to 0.616**. The annotation is used only for evaluation. This example uses the three-fit configuration from the cumulative ablation.

## Architecture

![ITGDet with two backbones, a main detection branch, DGIC, joint NMS and MLBR](assets/itg_architecture.png)

The main branch fuses RGB and thermal features at P3. DGIC adds proposals in RGB coordinates. Joint non-maximum suppression removes duplicate detections before MLBR refines the remaining boxes.

### Disparity-Guided Infrared Compensation (DGIC)

![DGIC node matching, feature sampling, proposal generation and scale-aware center correction](assets/itg_dgic.png)

The upper path samples features from both views and predicts initial boxes and scores. The lower path pairs these boxes with main-branch detections to estimate a shared projection. **D** has no matching main-branch box, yet the other pairs provide enough information to adjust its projected center. The pair scores are illustrative.

### Multi-Level Box Refinement (MLBR)

<p align="center">
  <img src="assets/itg_mlbr.png" width="720" alt="MLBR evaluates 17 candidate positions per box edge using samples inside, on and outside the edge">
</p>

MLBR combines RGB features from P2 and P3. For each side of a box, it samples three parallel strips at each of 17 candidate positions. The scores over these positions determine how far to move that side. The figure follows the top edge of a box in UAV-CB validation image `building_1_000837`.

## Data construction

![PAVS-Gen estimates scene geometry, places a UAV and renders a paired multi-UAV scene](assets/pavs_overview.png)

**Parallax-Aware Virtual Stereo Scene Generator (PAVS-Gen)** estimates scene geometry from captured RGB–thermal pairs. In the building scene above, UAV 2 is rendered only in thermal imagery. The dashed RGB box marks its reference location. The boxes here are annotations.

![Paired RGB and thermal crops from Anti-UAV, UAV-CB and MMFW-UAV, with dashed outlines indicating omitted RGB appearances](assets/pavs_visibility.png)

**Examples from all three datasets.** Each column within a scene shows the same UAV in both views. UAV 1 comes from the captured pair. UAVs 2–5 are inserted. All five appear in thermal imagery, while one or two are omitted from RGB. Dashed outlines mark RGB crops containing only the background. Crops are resized independently for display.

## Release plan

We will publish the following materials in this repository upon acceptance.

- **Model code** — ITGDet, including DGIC and MLBR, with training and evaluation instructions.
- **Data** — PAVS-Gen data access instructions, split definitions and the annotation format for UAVs omitted from RGB.
- **Reproduction guide** — Dataset preparation, experiment configurations and commands for reproducing the reported results.

The original Anti-UAV, UAV-CB and MMFW-UAV datasets remain subject to their respective terms of use. We will link to the original providers wherever separate access is required.
