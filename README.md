# Network Data Analysis

Two independent case studies applying network science and spatial analysis to real-world
datasets: (1) a collaboration/interaction network of Wikidata editors, and (2) the road
network and traffic-accident patterns of Leeds, UK.

The project covers the full pipeline — data cleaning, graph construction, structural
metrics, statistical baselines, spatial statistics, and diffusion/propagation modelling —
implemented in Python (`networkx`, `pandas`, `numpy`, `geopandas`, `matplotlib`).

## Repository structure

```
.
├── part1_wikidata_editor_network.ipynb   # Part 1 — Wikidata editor network
├── part2_leeds_road_accidents.ipynb      # Part 2 — Leeds road-accident spatial analysis
├── datasets/                             # Part 1 raw data (Wikidata activity logs)
├── Part_2-data/                          # Part 2 raw data (accident records 2009–2016)
├── output_taskA/  output_taskB/  output_taskC/   # Part 1 generated tables
├── part2_outputs/                        # Part 2 generated tables & GeoJSON layers
└── figures/
    ├── part1/                            # Part 1 plots
    └── part2/                            # Part 2 maps & plots
```

## Part 1 — Wikidata editor network

Builds a network of Wikidata editors from their shared activity across noticeboards and
request pages, then studies its structure at three sizes (small / medium / large).

- **Task A — Construction:** parse activity logs, link editors who interact on the same
  page, and export node/edge tables (`output_taskA/`).
- **Task B — Structure:** degree distributions, local clustering, k-core decomposition and
  centralities, benchmarked against random (Erdős–Rényi) baselines
  (`output_taskB/`, figures in `figures/part1/`).
- **Task C — Risk propagation:** SI/SIR diffusion seeded from suspicious editors to rank
  which accounts to review next (`output_taskC/`).

## Part 2 — Leeds road-accident spatial analysis

Combines the Leeds road network with 2009–2016 accident records to locate and mitigate
high-risk areas.

- **Task A — Network & accidents:** snap accidents to the road graph and map them
  (`part2_outputs/taskA_*`).
- **Task B — Spatial statistics:** per-edge accident counts, intersection fractions,
  Ripley's K-function and a Moran's I scatter for spatial autocorrelation.
- **Task C — Hotspots & routing:** identify hotspot edges, partition the area with a
  Voronoi tessellation, and construct staged inspection routes
  (`part2_outputs/taskC_*`, maps in `figures/part2/`).

## Running

Notebooks read data via paths relative to the repository root, so run them from the repo
root (or a Jupyter server started there). Large notebook outputs and `.geojson` layers are
stored with Git LFS (see `.gitattributes`); run `git lfs install` before cloning/pulling.

```bash
git lfs install
pip install pandas numpy networkx geopandas matplotlib libpysal esda
jupyter lab
```
