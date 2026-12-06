# Leiden Clustering

An introduction to the Leiden community-detection algorithm, with three executed, from-scratch worked examples spanning synthetic graphs, single-cell RNA-seq, and computational cytometry.

## Structure

```
LeidenClustering/
├── requirements.txt                                # pinned Python dependencies
├── docs/
│   ├── 00_AI/
│   │   └── 01_Summary_LeidenClustering_Claude.md   # primer + annotated reference list
│   └── 01_References/
│       └── Traag_etal_2019_Louvain_to_Leiden.pdf   # source paper (CC BY 4.0)
└── notebooks/
    ├── 01_Leiden_Fundamentals_Graphs.ipynb
    ├── 02_Leiden_scRNAseq_PBMC3k.ipynb
    ├── 03_Leiden_Cytometry_PhenoGraph.ipynb
    ├── data/                                       # PBMC 3k dataset (auto-downloads on first run; see below)
    └── README.md                                   # notebook-by-notebook guide + environment setup
```

## Start here

[`docs/00_AI/01_Summary_LeidenClustering_Claude.md`](./docs/00_AI/01_Summary_LeidenClustering_Claude.md) is the primer: why graph-based clustering, modularity vs. the Constant Potts Model, the resolution limit, and a full annotated reference list.

[`notebooks/README.md`](./notebooks/README.md) covers what each notebook demonstrates and how to set up the environment to run them — though all three are already executed with saved outputs, so they're readable on GitHub without running anything.

## What's here

Three notebooks, meant to be read in order:

1. **Fundamentals** — the algorithm on synthetic graphs, no biology: modularity vs. CPM, the resolution limit, and a deterministic demonstration of the Louvain defect that Leiden's refinement step fixes.
2. **scRNA-seq (PBMC 3k)** — the full Scanpy workflow, quantifying how much resolution (γ), the neighbour count (*k*), and the random seed each move the answer.
3. **Cytometry (PhenoGraph-style)** — where graph-based clustering originated, scored against simulated ground truth.

## Data and references

- **PBMC 3k** (notebook 02): 3k peripheral blood mononuclear cells from a healthy donor, publicly released by 10x Genomics. Notebook 02 downloads it through `scanpy.datasets.pbmc3k()`; it is not stored in this repository.
- **Cytometry data** (notebook 03) are simulated; no external data are used.
- **Core reference:** Traag, V. A., Waltman, L. & van Eck, N. J. From Louvain to Leiden: guaranteeing well-connected communities. *Scientific Reports* **9**, 5233 (2019). [doi:10.1038/s41598-019-41695-z](https://doi.org/10.1038/s41598-019-41695-z)

## Environment

Python dependencies are pinned in [`requirements.txt`](./requirements.txt); setup steps are in [`notebooks/README.md`](./notebooks/README.md).

## License

MIT — see [`LICENSE`](./LICENSE) for the notebooks and documentation in this repository. `docs/01_References/Traag_etal_2019_Louvain_to_Leiden.pdf` is the original paper, licensed separately by its authors under CC BY 4.0 ([source](https://www.nature.com/articles/s41598-019-41695-z)).
