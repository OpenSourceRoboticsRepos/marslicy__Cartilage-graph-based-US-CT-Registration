# CLAUDE.md

## What this is

Code for "Thoracic Cartilage Ultrasound-CT Registration Using Dense Skeleton Graph" (Jiang, Li, Li,
Navab, IROS 2023). It registers a CT surface point cloud of the sternum and costal cartilages to an
ultrasound (US) bone-surface point cloud of the same region, so that scanning waypoints planned in
CT (intercostal spaces) can be transferred to the patient. Pure Python (NumPy, scikit-learn,
scikit-image, networkx, Open3D only for reading `.ply`). No neural networks: the "SOM training" is a
self-organizing map fitted to each point cloud at run time.

## Layout

- `segmentation.py`: coarse registration helpers. PCA to a plane, pixelization, rotated-rectangle
  template matching for the sternum (`create_squares`, `square_match`, `average_features_3D`,
  `local_maxima_3D`), sternum bounds and KMeans + flood-fill cartilage segmentation
  (`segment_pixels`), ordering of the 2nd..5th cartilages by midline curvature (`classification`),
  mapping pixel labels back to points (`segment_3D`).
- `registration.py`: fine registration. `build_graph` makes the fixed 18x21 skeleton graph template
  (sternum + 4 cartilage pairs) scaled to the CT sternum; `GraphSom` fits it to a point cloud
  (geodesic neighbourhood on the graph); `collect_pos`/`nodes_Rt` compute per-node rigid transforms
  between the CT and US graphs; `tramsform_pcd` warps the CT cloud; `transform_points` moves the
  waypoints with a local rigid fit (radius 20 mm).
- `pipeline.py`: high-level steps `initialization` (coarse), `cal_ct_graph`, `cal_us_graph`,
  `compute_Rt`.
- `utils.py`: plotting helpers (`plt.show`) and `cal_hausdorff_distance` (random 1600-point subsets).
- `example.ipynb`: end-to-end example; needs `./data/us_pcd.ply`, `./data/us_pointset.npy`,
  `./data/2/surface.ply`, `./data/2/ct_pointset.npy`, which are not in the repository.
- `conda-env.yaml`: Python 3.8 environment (versions pinned in the Dockerfile).

Units are millimetres; `initialization(pcd, 30, 90)` uses a 30 x 90 mm sternum template.
`segment_3D` casts pixel indices to `int8`, so a cloud must span less than ~254 mm in its plane.

## Docker (replication)

- `Dockerfile`: `python:3.8-slim-bookworm` + pinned pip packages; runs as non-root user `demo`.
- `docker/run_demo.py`: headless version of `example.ipynb`. Prints segmentation label counts,
  Hausdorff distance and path transferring error, then `[demo] RESULT: PASS|FAIL`.
- `docker/phantom.py`: synthetic CT/US phantom used because the authors' data is not public
  (sternum 30 x 105 mm, 2nd..5th cartilages on both sides with increasing curvature, known non-rigid
  warp + rigid pose change + noise for the US copy, 20 intercostal waypoints with ground truth).

```
docker build -t cartilage-reg .
docker run --rm cartilage-reg                          # full demo, ~1-2 min on 3 CPUs
docker run --rm -e DEMO_FAST=1 cartilage-reg           # SOMs with 1/10 epochs
docker run --rm -e DEMO_SEED=2 cartilage-reg           # another phantom/pose
docker run --rm -v /path/data:/data:ro -e DEMO_DATA=/data cartilage-reg   # notebook data layout
```

Environment: `DEMO_DATA`, `DEMO_CT_CASE` (default `2`), `DEMO_SEED`, `DEMO_FAST`, `DEMO_OUT`
(figures `coarse.png`, `fine.png` and `result.npz`; default a temporary directory).
