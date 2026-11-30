# Neuron Neighborhood Atlas
A reusable Python tool to measure the cellular neighborhood around user-selected cell types in brain tissue. This program uses spatial transcriptomics data, which identifies the position and molecular identities of every cell in a given brain section.

## Problem Addressed
Parkinson's disease (PD) kills dopamine neurons in the substantia nigra pars compacta (SNc) early in the disease, while dopamine in the nearby ventral tegmental area (VTA) are relatively spread. Why one group is more vulnerable is an unanswered question. A common belief is that surrounding cells (glia, immune cells, blood vessels, other neurons) may shape vulnerabilites.

Spatial transciptomics records the location and identities of millions of individual cells, but the Allen Brain Cell Atlas viewer only lets users look at cells. It does not allow users to measure neighorhoods or statistically test regions of interest. By treating the brain like you would a map (cells = points, brain regions = polygons, & GIS methods measure who lives near whom), this program aims to provide a tool for the statistical analysis of regional cell interactions selected by user input.

** Demo Question: ** Do SNc doapmin neurons live in different cellular environments than VTA dopamine neurons?


## Advantages of Using Python for Program
In QGIS or ArcGIS Pro, each individual brain section requires import as XY points, selection and buffering of target cells, spatially joining neighbors, and results summarized manually. It would not measure neighborhoods or even test them statistically. This tool is purposed to automate that.


## Required Packages
Python 3.11, with:
- `geopandas` (1.0+)
- `shapely` (2.0+)
- `pandas`
- `numpy`
- `scipy` (1.11+)
- `matplotlib`
- `pyarrow` (for Parquet files)
- `ipykernel` (to run notebook in Jupyter)


```bash
python -m pip install geopandas shapely pandas numpy scipy matplotlib pyarrow ipykernel
```


## How it works
1. Loads each cell as a GeoPandas point (coorindates are in μm)
2. Buffers every target cell by a chosen radius and spatially joins the surrounding cells.
3. Comparisons between neighbor compositions are assessed with a permutation test.
4. Region outlines are drawn by dissolving buffered cells, exporting maps, tables, and GeoPackage.


## Instructions for Running Code
Requires pandas, geopandas, pyarrow, scipy, and matplotlib
python prepare_data.py runs program
python neighborhood.py runs program

User options: `--regions`, `--target-column`, `--target-value`, `--neighbor-level`, `--radius`, `--sections`, `--permutations`, `--outdir`.
Run `python neighborhood.py -h` for details.


## Data
Allen Brain Cell Atlas, MERFISH-C57BL6J-638850 (Yao et al., 2023), CC BY-NC 4.0.
Healthy adult mouse tissues for describing cellular environments of the brain.

| File | Description |
| --- | --- |
| `data/midbrain_cells.parquet` | **Included (8 MB).** All 281,852 midbrain cells from the Allen MERFISH dataset, with section coordinates, cell types, neurotransmitter labels, and brain region labels. Ready to use. |

**Source:** [Allen Brain Cell Atlas, MERFISH-C57BL6J-638850](https://alleninstitute.github.io/abc_atlas_access/descriptions/MERFISH-C57BL6J-638850.html) (Yao et al., 2023), released under CC BY-NC 4.0. The full cell table is about 1.6 GB and is hosted publicly on AWS with no login required.

**Data preparation (optional):** the included Parquet file was made with `prepare_data.py`, which streams the full table from AWS, keeps only midbrain cells and the needed columns, and saves the small file. It only needs to run it to rebuild the file or analyze a different brain division:


```bash
python prepare_data.py
python prepare_data.py --division HPF --out data/hippocampus_cells.parquet
```

## How To Run

1. Install all required packages above.
2. Open `atlas.ipynb` in VS Code or Jupyter and select the Python kernel where the packages are installed.
3. Adjust the settings in the **Parser Arguments** cell if desired, then choose **Restart; Run All**.


### Settings & Controls

| Setting | Default | What it Controls |
| --- | --- | --- |
| `data` | `data/midbrain_cells.parquet` | Input cell file |
| `regions` | `["SNc", "VTA"]` | Brain regions to analyze; two regions enable the comparison test |
| `target_column` | `"neurotransmitter"` | Column that defines target cells (`neurotransmitter`, `class`, or `subclass`) |
| `target_value` | `"Dopa"` | Value marking a target cell (here, dopamine neurons) |
| `neighbor_level` | `"class"` | Cell-type detail for labeling neighbors (`class` or `subclass`) |
| `radius` | `50` | Neighborhood radius in micrometers |
| `sections` | `None` | Brain sections to include; `None` uses every section with target cells |
| `permutations` | `999` | Number of permutations for the significance test |
| `seed` | `592` | Random seed for reproducibility |
| `outdir` | `"outputs"` | Folder for results |


### Workflow

1. **Load:** convert each cell to a GeoPandas point (millimeters → micrometers).
2. **Measure neighborhoods:** buffer each target cell by the radius and spatially join the surrounding cells from the same section.
3. **Compare regions:** compute the average share of each neighbor type for each region.
4. **Test against chance:** shuffle region labels within each section 999 times, then calculate p-values with false discovery rate correction.
5. **Outline regions:** buffer and dissolve region cells into polygons, split by hemisphere.
6. **Map and export:** create maps, charts, tables, and a GeoPackage.


### Outputs (saved to `outputs/`)

| File | Contents |
| --- | --- |
| `example_section_map.png` | Map of the section with the most target cells, with region outlines, cells colored by type, and targets circled with their buffers |
| `section_maps.pdf` | One map page per brain section |
| `neighbor_composition.png` | Bar chart comparing neighbor composition between regions (* = significant) |
| `permutation_results.csv` | Differences, p-values, and FDR-corrected q-values |
| `composition_by_region.csv` | Mean share of each neighbor type per region |
| `summary_by_region.csv` | Number of target cells and average neighbor count per region |
| `neighbor_counts_per_target.csv` | Neighbor counts for every target cell |
| `neighborhoods.gpkg` | GeoPackage with `target_cells`, `region_outlines`, and `region_cells` layers for use in QGIS |


## Usage example: SNc vs. VTA dopamine neurons (default settings)
Running the notebook with default settings produces:

- [Example section map](outputs/example_section_map.png)
- [Neighbor composition chart](outputs/neighbor_composition.png)
- [Permutation test results](outputs/permutation_results.csv)

![Neighbor composition](outputs/neighbor_composition.png)

### Result: 
Compared with VTA dopamine neurons (n = 644), SNc dopamine neurons (n = 230) have significantly more immune cells (about 2.7x), astrocytes, and GABA neurons within 50 µm, and fewer oligodendrocytes (all FDR q < 0.05). The immune-cell finding fits research linking microglia and neuroinflammation to Parkinson's disease.

### Limitations:
this is healthy adult mouse tissue, so the results show that vulnerable neurons sit in a different cellular environment, not that the environment causes degeneration. Region labels come from registration to the Allen Common Coordinate Framework, which notes may be imprecise at region borders.


## Literature

- Yao, Z. et al. (2023). [A high-resolution transcriptomic and spatial atlas of cell types in the whole mouse brain.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10719114/) *Nature*, 624, 317–332.
- Surmeier, D. J., Obeso, J. A., & Halliday, G. M. (2017). [Selective neuronal vulnerability in Parkinson disease.](https://pubmed.ncbi.nlm.nih.gov/28104909/) *Nature Reviews Neuroscience*, 18, 101–113.
- Tansey, M. G. et al. (2022). [Inflammation and immune dysfunction in Parkinson disease.](https://pmc.ncbi.nlm.nih.gov/articles/PMC8895080) *Nature Reviews Immunology*, 22, 657–673.


## Contributions and Acknowledgments

**Contributions:** solo project completed by Om Patel for GEOG592 final.

**Borrowed or adapted code:** the data URL and column names come from the [Allen Brain Cell Atlas data access documentation](https://alleninstitute.github.io/abc_atlas_access/intro.html). No code was copied from the Allen tutorials.

**AI assistance:** Claude (Anthropic) helped scope the project, solve errors for `prepare_data.py`, draft some measurement & analysis Python code (permutation, neighborhood analysis, composition aesthetic), and final accuracy checks.

**Data:** Allen Institute for Brain Science, Allen Brain Cell Atlas (CC BY-NC 4.0).