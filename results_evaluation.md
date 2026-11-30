# Results and Evaluation

**Demo Question:** Do dopamine neurons in the substantia nigra pars compacta (SNc), which die early in Parkinson's disease (PD), live in a different cellular environment than the relatively spared dopamine neurons of the ventral tegmental area (VTA)?

**Short Answer:** Yes. Within 50 µm, SNc dopamine neurons have significantly more immune cells, astrocytes, and GABA neurons around them, and fewer oligodendrocytes, than VTA dopamine neurons. The immune-cell and oligodendrocyte differences appear in every brain section that contains both regions.

All results use the default settings: dopamine neurons in SNc and VTA, neighbors labeled by cell class, a 50 µm radius, 999 permutations, and seed 592.

## 1. Outputs

### Map: where the cells are

![Example section map](outputs/example_section_map.png)

Section 31 contains the most target cells. Solid outlines mark the SNc and dashed outlines mark the VTA, with separate outlines for each hemisphere. Colored dots are the cells inside those regions, black circles are dopamine neurons, and thin rings show their 50 µm neighborhoods. Gray dots are surrounding midbrain cells. Maps of all six sections are in [`outputs/section_maps.pdf`](outputs/section_maps.pdf).

### Figure: Who Lives Near Dopamine Neurons?

![Neighbor composition](outputs/neighbor_composition.png)

### Table: Neighbor Composition and Permutation Test

230 SNc and 644 VTA dopamine neurons, across 6 brain sections. Values are the mean share of each neuron's neighbors within 50 µm.

| Neighbor type | SNc | VTA | Difference | p-value | FDR q-value |
| --- | --- | --- | --- | --- | --- |
| Immune (mostly microglia) | 0.014 | 0.005 | +0.009 (≈2.7×) | 0.001 | 0.003 |
| Oligodendrocytes (OPC-Oligo) | 0.184 | 0.261 | −0.077 | 0.001 | 0.003 |
| Midbrain GABA neurons | 0.085 | 0.060 | +0.025 | 0.001 | 0.003 |
| Astrocytes (Astro-Epen) | 0.154 | 0.125 | +0.029 | 0.015 | 0.024 |
| Total neighbors (count) | 11.2 | 11.7 | −0.6 | 0.010 | 0.020 |
| Vascular cells | 0.088 | 0.083 | +0.004 | 0.467 | 0.623 |
| Midbrain glutamate neurons | 0.006 | 0.008 | −0.002 | 0.661 | 0.755 |
| Other dopamine neurons | 0.467 | 0.450 | +0.017 | 0.968 | 0.968 |

Full results are in [`outputs/permutation_results.csv`](outputs/permutation_results.csv). Per-neuron counts are in [`outputs/neighbor_counts_per_target.csv`](outputs/neighbor_counts_per_target.csv), and the GeoPackage [`outputs/neighborhoods.gpkg`](outputs/neighborhoods.gpkg) opens in QGIS.

## 2. Findings

- **Immune cells:** SNc dopamine neurons have about 2.7 times as many immune cells nearby as VTA dopamine neurons. In the brain, these are mostly microglia. Neuroinflammation driven by microglia is a major line of Parkinson's research ([Tansey et al., 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC8895080)). This tool shows that the vulnerable neurons already sit closer to these cells in healthy tissue.
- **Oligodendrocytes:** VTA dopamine neurons are surrounded by more oligodendrocytes, the cells that make myelin.
- **Astrocytes and GABA neurons:** SNc dopamine neurons have more astrocytes and more inhibitory GABA neurons nearby.

- **No difference in dopamine clustering:** in both regions, about 45–47% of a dopamine neuron's neighbors are other dopamine neurons. The differences above come from the *non-dopamine* cells around them, not from how tightly the dopamine neurons cluster.

### How this addresses the problem:
The project asked whether vulnerable and more tougher neurons differ in their surroundings. The tool answers yes, with statistical support, and points to specific cell types (microglia, astrocytes, oligodendrocytes) that could be followed up as factors in selective vulnerability ([Surmeier et al., 2017](https://pubmed.ncbi.nlm.nih.gov/28104909/)). Because every setting can be changed, the same tool can test other regions, cell types, or radii without new code.

## 3. Checking Results

All checks can be found near the end of [atlas_demo.ipynb].

### Independent recount of neighbors

For accuracy, I recounted every target neuron's neighbors with a separate method: an exact-distance search using SciPy's KD-tree, which doesn't use GeoPandas at all. **856 of 874 counts matched.** The other 18 were each off by one cell, and in every case that cell sat within 0.05 µm of the 50 µm edge. The cause is likely that GeoPandas buffers are polygons which approximate a circle (99.84% of the true area), so a cell exactly on the boundary can fall just outside. This affects about 0.2% of neighbor counts and does not change any result.

### Negative control

I ran the same permutation test on a comparison that SHOULD find nothing: VTA dopamine neurons randomly split into two halves. **No neighbor type was significant** (smallest p = 0.157 before correction)! So the test does not produce false positives just from the data's structure.

### Consistency across brain sections

A result driven by one section would be weak. **Mean share of immune neighbors per section**:

| Section | SNc neurons | VTA neurons | Immune share, SNc | Immune share, VTA |
| --- | --- | --- | --- | --- |
| 29 | 26 | 4 | 0.007 | 0.000 |
| 30 | 49 | 169 | 0.019 | 0.004 |
| 31 | 17 | 332 | 0.018 | 0.006 |
| 32 | 74 | 124 | 0.015 | 0.006 |
| 33 | 58 | 15 | 0.011 | 0.000 |

Section 28 has only SNc neurons, so it isn't shown. The immune difference and the oligodendrocyte difference is similar in all 5 sections that contain both regions. The astrocyte difference holds in 4 of 5 sections. The GABA difference comes mostly from sections 30 and 31, so it is the least consistent finding.

### Sensitivity to radius

The direction of every main finding is the same at all three radii. At 25 µm, neighborhoods average only about 3 cells, so there is less statistical power. At 100 µm, SNc dopamine neurons have a smaller share of other dopamine neurons nearby, fitting the SNc's thin and stretched shape relative to the more compact VTA (apparent on map).

### Reproducibility

Rerunning with a different random seed (1 instead of 592) produced the same significant results, with p-values within ±0.007.

## 4. Limitations

- **Healthy mouse tissue:** the data comes from one healthy adult mouse, not from Parkinson's patients. The results show that vulnerable neurons sit in a different environment, not that this environment causes their death. Mouse and human midbrains also differ.
- **One animal:** all sections come from a single healthy adult mouse brain, so the results can't capture differences between individuals.
- **Unbalanced samples:** there are 230 SNc neurons and 644 VTA neurons, and section 31 alone has 332 VTA neurons. Shuffling labels within each section controls for this, but SNc estimates are less precise!
- **2D sections:** each section is a thin 2D slice, so neighbors just above or below the slice are missed. Absolute counts are therefore underestimates, although the comparison between regions is still fair.
- **Region borders:** region labels come from aligning the tissue to the Allen Common Coordinate Framework. Cells near the SNc–VTA border may be mislabeled, which would make the regions look more similar than they are.
- **Cell-type labels:** labels come from Allen's gene-expression clustering. The "Immune" class is mainly microglia but also includes macrophages and other immune cells. Very rare types (fewer than 20 neighbor cells in total) are excluded from testing because just a few stray cells can look significant by chance.
- **Choice of radius:** results depend on the radius. 50 µm is a common choice for cell–cell interactions, and the main findings hold from 50 to 100 µm, but small radii have little statistical power.