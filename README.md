# Critical Transport Intersections in Times of Crisis

Code for the Master thesis **"Critical Transport Intersections in Times of Crisis: An OpenStreetMap-Based Analysis of Salzburg and Innsbruck"** (Williams Ayivi, WU Vienna, Department of Information Systems and Operations Management, Institute for Digital Ecosystems; supervisor: Dr. Amin Anjomshoaa; December 2026).

The analysis extracts road, rail, and waterway networks from OpenStreetMap, detects five types of multimodal junctions, ranks them with a composite vulnerability index, and assesses the network consequences of their failure for Salzburg and Innsbruck, Austria.

## Repository contents

| Notebook | Purpose |
|---|---|
| `notebooks/01_thesis_analysis_v2.ipynb` | **The code that produced all results reported in the thesis.** Saved with its outputs. |
| `notebooks/02_revised_analysis_v3.ipynb` | A revised version prepared after the analysis, implementing several improvements listed under Future Work (Section 5.6). **It was not used for the thesis results.** |

### What the thesis notebook (v2) does

1. Downloads the road (`network_type="drive"`), rail (`railway~rail|tram`), and waterway (`waterway~river|stream`) networks for both study areas with OSMnx.
2. Detects five junction types: level crossings (XNG), transfer hubs (TRF), bridges (BRG), parallel road-rail corridors (CRD), and waterway interfaces (WAT).
3. Computes length-weighted betweenness and closeness centrality with bootstrap confidence intervals.
4. Computes the composite vulnerability index V = 0.5 C + 0.3 P + 0.2 M and assigns quartile-based tiers.
5. Removes the nearest road node of each junction and computes the Systemic Impact (SI) score, impact-zone overlaps, urgency (V x SI), and multi-failure scenarios.
6. Runs robustness (targeted and random removal), detour, Ripley's L, and kernel density analyses.
7. Compares the results with ten documented incidents (2020-2025).

### What changed in the revised notebook (v3)

- Distances computed in EPSG:31287 (MGI / Austria Lambert) instead of EPSG:3857
- Duplicate detections removed per junction type and road node
- Bearing filter for parallel corridors; type-specific waterway buffers; rail bridges with a road-rail coupling rule
- Failure simulation that removes all road nodes within the impact radius
- Weight sensitivity analysis and impact-radius sensitivity analysis
- Revised validation (High tier only, Clopper-Pearson intervals)

## Known limitations of the thesis results (v2)

These are discussed in Section 5.5 of the thesis:

- Distances are computed in Web Mercator (EPSG:3857), which overstates them by a factor of about 1.48 at 47.5° N. The nominal thresholds of 50, 100, and 500 m therefore correspond to about 34, 68, and 340 m on the ground. OSM edge lengths, and therefore detours and centrality, are not affected.
- Junction counts include repeated detections at the same road node.
- Each failure is modelled by removing the single nearest road node.
- The incident coordinates were entered manually and are approximate. For incidents that originated outside the cities, they do not correspond to the incident sites.

## Installation

Python 3.10 or later is recommended.

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
pip install -r requirements.txt
jupyter notebook
```

The thesis results were produced with OSMnx 2.0.7. The v2 notebook also imports PyTorch, which is used only to report the available device and does not affect any results.

## Data

All data are downloaded from OpenStreetMap via the Overpass API when the notebooks are run, and cached locally. OpenStreetMap data are (c) OpenStreetMap contributors and available under the Open Database License (ODbL). Because OpenStreetMap changes continuously, a new download may differ slightly from the snapshot used in the thesis.

## Reproducibility

All random components use a fixed seed (42). Intermediate results and figures are written to the `outputs/` folder.

## Citation

If you use this code, please cite the thesis:

> Ayivi, W. (2026). *Critical Transport Intersections in Times of Crisis: An OpenStreetMap-Based Analysis of Salzburg and Innsbruck*. Master thesis, WU Vienna University of Economics and Business.

## License

The code is released under the MIT License (see `LICENSE`).
