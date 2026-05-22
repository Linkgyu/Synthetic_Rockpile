# Physics-Informed Synthetic Rockpile

A notebook-first prototype pipeline for generating labelled 3D synthetic rock-pile point clouds for post-blast fragmentation analysis.

The current implementation generates irregular rock-like fragment meshes, arranges them into a cone-guided synthetic pile, samples labelled surface point clouds, and computes volume-weighted fragmentation metrics such as P50 and P80. The long-term direction is to replace or supplement the procedural fragments with physics-informed fragment geometries from FDEM or related fracture simulations.

![End-to-end demo](outputs/figures/demo_pile_0001_end_to_end.png)

## Motivation

Accurate post-blast fragmentation assessment is important for blast design evaluation, loading efficiency, crushing performance, and mine-to-mill optimisation. Modern 3D approaches using LiDAR and point-cloud learning are promising, but they face a practical bottleneck:

> High-quality instance-level labels for real rock-pile point clouds are expensive, slow, and difficult to obtain.

This repository explores a synthetic-data approach. Because every fragment is generated and placed programmatically, the pipeline can preserve instance IDs automatically and export labelled point-cloud datasets for future segmentation and fragmentation-analysis experiments.

## Current Pipeline

```mermaid
flowchart LR
    A["01 Fragment generation"] --> B["02 Synthetic pile generation"]
    B --> C["03 Point-cloud sampling and labels"]
    C --> D["04 Fragmentation metrics and PSD"]
    D --> E["05 End-to-end review demo"]
    F["Future FDEM fragment meshes"] -.-> B
```

## Current Run Summary

The latest generated workspace outputs are based on `pile_id = 0001`.

| Metric | Value |
| --- | ---: |
| Fragments generated | 500 |
| Fragments placed in pile | 500 |
| Labelled point-cloud points | 120,000 |
| Unique instance labels | 500 |
| Total fragment volume | 1.1143 m3 |
| P50 | 190.06 mm |
| P80 | 265.19 mm |
| Pile cone angle of repose | 38 deg |

Important modelling note: notebook `03` currently samples the full surface of each placed fragment mesh. It preserves perfect instance labels, but it does not yet simulate scanner visibility, occlusion, shadowing, or LiDAR-specific sampling patterns.

## Repository Layout

The current repository is notebook-first and stores the stage notebooks at the project root.

```text
Synthetic_Rockpile/
|-- README.md
|-- 01_fragment_generation.ipynb
|-- 02_synthetic_pile_generation.ipynb
|-- 03_pointcloud_sampling_and_labels.ipynb
|-- 04_fragmentation_metrics_psd.ipynb
|-- 05_end_to_end_demo.ipynb
|-- data/
|   `-- interim/
|       |-- fragments/
|       `-- pile_meshes/
`-- outputs/
    |-- figures/
    |-- metadata/
    |-- pointclouds/
    `-- psd/
```

## Notebook Guide

### 01_fragment_generation.ipynb

Generates irregular convex rock-like fragment meshes from random surface samples and convex hulls.

Main outputs:

- `data/interim/fragments/fragment_*.ply`
- `outputs/metadata/fragment_generation_metadata.csv`
- `outputs/psd/fragment_generation_cumulative_psd.csv`
- `outputs/figures/sample_fragments.png`
- `outputs/figures/fragment_size_distribution.png`
- `outputs/figures/cumulative_psd_curve.png`

### 02_synthetic_pile_generation.ipynb

Places generated fragments into a compact cone-guided synthetic pile using a lightweight drop-and-settle heuristic.

Main outputs:

- `data/interim/pile_meshes/pile_fragment_*.ply`
- `data/interim/pile_meshes/synthetic_pile_0001_combined.ply`
- `outputs/metadata/pile_placement_metadata.csv`
- `outputs/metadata/pile_generation_summary.csv`
- `outputs/figures/sample_pile_render.png`
- `outputs/figures/pile_top_view_centres.png`
- `outputs/figures/pile_side_view_centres.png`
- `outputs/figures/pile_radius_vs_height.png`
- `outputs/figures/pile_support_count.png`

### 03_pointcloud_sampling_and_labels.ipynb

Samples surface points from each placed fragment mesh and assigns point-level labels.

Main outputs:

- `outputs/pointclouds/pile_0001_labelled.npz`
- `outputs/pointclouds/pile_0001_instance_coloured.ply`
- `outputs/metadata/pile_0001_pointcloud_fragment_metadata.csv`
- `outputs/figures/labelled_pointcloud.png`

NPZ keys:

- `points_xyz`: `(N, 3)` float32 point coordinates
- `instance_labels`: `(N,)` int32 fragment IDs
- `semantic_labels`: `(N,)` int16 rock labels
- `instance_rgb`: `(N, 3)` uint8 visualisation colours
- `point_noise_std_m`: scalar point-noise setting

### 04_fragmentation_metrics_psd.ipynb

Computes equivalent spherical diameters from fragment volume and builds a volume-weighted cumulative particle-size distribution.

Main outputs:

- `outputs/psd/pile_0001_psd.csv`
- `outputs/metadata/pile_0001_fragmentation_metrics.csv`
- `outputs/metadata/pile_0001_fragmentation_summary.csv`
- `outputs/figures/pile_0001_fragmentation_psd.png`

### 05_end_to_end_demo.ipynb

Reviews the real sequential outputs from notebooks `01` to `04`. It does not create a separate mini pile. It validates that fragment counts agree across the pipeline and exports a single review figure.

Main outputs:

- `outputs/figures/demo_pile_0001_end_to_end.png`
- `outputs/metadata/demo_pile_0001_summary.csv`
- `outputs/metadata/demo_pile_0001_fragments.csv`
- `outputs/pointclouds/demo_pile_0001_labelled.npz`
- `outputs/pointclouds/demo_pile_0001_instance_coloured.ply`
- `outputs/psd/demo_pile_0001_psd.csv`

## How To Run

Use an Anaconda or Jupyter-capable Python environment with:

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Trimesh
- Jupyter / ipykernel

Example setup:

```bash
conda create -n synthetic-rockpile python=3.13 numpy pandas matplotlib scipy trimesh jupyter ipykernel
conda activate synthetic-rockpile
jupyter notebook
```

Then run the notebooks in order:

```text
01_fragment_generation.ipynb
02_synthetic_pile_generation.ipynb
03_pointcloud_sampling_and_labels.ipynb
04_fragmentation_metrics_psd.ipynb
05_end_to_end_demo.ipynb
```

If you change `n_fragments` in notebook `01`, rerun every notebook after it. Notebook `05` includes count checks and will raise an error if stale outputs from different runs are mixed together.

## Example Outputs

### Labelled Point Cloud

![Labelled point cloud](outputs/figures/labelled_pointcloud.png)

### Fragmentation PSD

![Fragmentation PSD](outputs/figures/pile_0001_fragmentation_psd.png)

## Design Notes

- Fragment meshes are currently procedural convex hulls with random anisotropy and radial jitter.
- Pile generation uses a cone envelope and collision-sphere approximation; it is not a full DEM or rigid-body simulation.
- Point-cloud labels are exact because each fragment is sampled separately before concatenation.
- Current semantic labels use `1` for rock points only; no background class is generated yet.
- The current sampler does not yet model visibility, occlusion, sensor angle, range noise, or scan-line structure.

## Development Status

Completed in the current notebook prototype:

- [x] Irregular procedural fragment generation
- [x] Mesh-level fragment metadata
- [x] Cone-guided synthetic pile construction
- [x] Preserved fragment instance identity
- [x] Labelled point-cloud export
- [x] Instance-coloured PLY preview
- [x] Fragmentation metrics and volume-weighted PSD
- [x] End-to-end review figure and summary

Planned next steps:

- [ ] Add virtual scanner viewpoints and visible-surface filtering
- [ ] Add occlusion-aware point-cloud generation
- [ ] Add train/validation dataset batching across multiple synthetic piles
- [ ] Define a formal FDEM fragment-mesh import interface
- [ ] Compare procedural fragments with physics-informed fragment geometries
- [ ] Add a simple point-cloud segmentation baseline

## Future Research Questions

1. How sensitive are 3D fragmentation models to fragment-shape realism?
2. Can synthetic point-cloud datasets reduce the need for manual rock-pile annotation?
3. Does a physics-informed fragment generator improve generalisation to real LiDAR scans compared with purely procedural fragment generation?
4. How should point density, scan angle, occlusion, and noise be randomised for robust learning?
5. Can FDEM-derived fragment geometries provide a credible bridge between blast mechanics and data-driven fragmentation assessment?

## Project Scope

This repository is a research-oriented prototype, not a production simulator. It is intended to make the synthetic-data workflow inspectable, reproducible, and easy to extend before moving toward higher-fidelity physics-informed fragment sources.
