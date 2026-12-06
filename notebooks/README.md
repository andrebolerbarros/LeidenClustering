# Leiden Clustering — worked examples

Three notebooks, meant to be read in order. All of them are **executed and their outputs are saved**,
so you can read them on GitHub/nbviewer without running anything.

| # | Notebook | Data | Runtime | What it's for |
|---|---|---|---|---|
| 01 | [`01_Leiden_Fundamentals_Graphs.ipynb`](01_Leiden_Fundamentals_Graphs.ipynb) | synthetic graphs | ~30 s | The algorithm on its own, no biology |
| 02 | [`02_Leiden_scRNAseq_PBMC3k.ipynb`](02_Leiden_scRNAseq_PBMC3k.ipynb) | PBMC 3k, 10x Genomics (auto-download, 5 MB) | ~6 min | Single-cell RNA-seq, the Scanpy path |
| 03 | [`03_Leiden_Cytometry_PhenoGraph.ipynb`](03_Leiden_Cytometry_PhenoGraph.ipynb) | simulated 20-marker CyTOF | ~3 min | Computational cytometry, PhenoGraph-style |

## What each one shows

**01 — Fundamentals.** Quality functions (modularity vs CPM), the resolution limit demonstrated on a
ring of cliques, and a deterministic demonstration of the Louvain defect: a disconnected community
that single-node moves provably cannot repair, which Leiden's refinement step fixes. Ends with a
resolution sweep and the "plateau" heuristic for choosing γ.

**02 — scRNA-seq.** The full Scanpy workflow on PBMC 3k, then quantifies how much each choice
actually moves the answer: γ, `n_neighbors`, the random seed. Includes a connectivity audit of the
real clusters, a note on why post-clustering marker p-values are not valid, and a worked example of
automated annotation getting it wrong.

**03 — Cytometry.** Where graph-based clustering actually came from. arcsinh transform, no PCA, a
from-scratch PhenoGraph Jaccard kNN graph, and — because the data are simulated — real ARI/NMI
scores against ground truth. The centrepiece is two rare populations of the same size with opposite
fates, which shows that separation rather than size decides detectability.

## Running them

From the repository root, create a virtual environment, install the pinned dependencies and register
a Jupyter kernel named **"Python (leiden)"** (the notebooks expect that name):

```bash
# macOS / Linux
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name leiden --display-name "Python (leiden)"
jupyter lab
```

```powershell
# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m ipykernel install --user --name leiden --display-name "Python (leiden)"
jupyter lab
```

Then pick the **Python (leiden)** kernel. If you keep the repository in a cloud-synced folder, put the
virtual environment elsewhere (~600 MB of packages).

Verified working on Python 3.14.4 with the versions pinned in [`../requirements.txt`](../requirements.txt) (igraph 1.0.0, leidenalg 0.12.0, scanpy 1.12.2).

> **Known issue:** setting `leidenalg.Optimiser().refine_partition = False` (an appealing way to
> "turn Leiden back into Louvain" for comparison) **segfaults** in leidenalg 0.12.0. Notebook 01
> uses igraph's own `community_multilevel` for the Louvain side instead.

## Background reading

See [`../docs/00_AI/01_Summary_LeidenClustering_Claude.md`](../docs/00_AI/01_Summary_LeidenClustering_Claude.md)
for the introduction and the full reference list.
