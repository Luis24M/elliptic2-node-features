# Node Features Are (Almost) All You Need
### Efficient Money Laundering Subgraph Classification on Elliptic2

Luis Angel Morales Lino, Ricardo Manuel Castillo Muñoz, Carlos Enrique Castillo Diestra
— Universidad Nacional de Trujillo, Perú.

Code, trained-model protocol, and reproducible results for the paper. We ask the
question left open by the Elliptic2 benchmark — *how much discriminative signal
lives in the node features its baseline discarded?* — and answer it: in the
isolated-subgraph regime, **node features carry essentially all of it.**

## Headline results (suspicious class, natural 2.3% distribution, 3 seeds)

| Method | F1 | Precision | Recall | PR-AUC | ROC-AUC | Compute |
|---|---|---|---|---|---|---|
| GLASS (structure + background) | 0.377 | 0.243 | 0.842 | 0.208 | 0.889 | 160 CPU / 1.2 TB / days |
| RevClassify (sender/receiver) | 0.845 | – | – | 0.854 | n/r | 1 GPU / minutes |
| **GIN + 46 features (ours)** | **0.467** ±.007 | **0.587** ±.009 | 0.388 ±.007 | **0.425** ±.012 | **0.926** ±.002 | **1 consumer GPU / <1 h** |

We **double GLASS's PR-AUC using ~0.1% of its compute.** An ablation replacing
node features with isolated structure (log-degree) collapses to chance
(PR-AUC 0.026 ≈ the 0.023 base rate), confirming where the signal lives.

> Note on metrics: an earlier internal number, F1 = 0.7288, was **macro-averaged**
> F1 (inflated by the trivial licit class). The honest per-class (suspicious) F1
> of the same model is **0.467**. All tables here report per-class metrics.

## Repository layout

```
paper/      main.tex, refs.bib, Makefile (local LaTeX build), old Overleaf PDF
code/       elliptic2_pipeline.py / .ipynb — model, training, eval, ablation
results/    executed JSON outputs (3 seeds): baseline, ablation, data-quality
figures/    (figures for the paper)
```

## Reproducing

1. Dataset: Elliptic2 (Bellei et al., 2024), public for research.
2. Open `code/elliptic2_pipeline.ipynb` in Google Colab (single consumer GPU).
3. Run the baseline (46 features), the multi-seed loop, and the ablation cells.
   Each full run is < 1 h; the 3-seed sweeps take ~2–3 h.
4. Outputs land in `results/` as JSON (mean ± std over seeds 0,1,2).

The exact numbers in the paper are committed under `results/`:
`baseline46_multiseed.json`, `ablation_structure_only_multiseed.json`,
`data_quality_checks.json` (split balance, zero cross-split duplicate subgraphs,
raw-feature statistics).

## Building the paper locally

```bash
cd paper
make            # tectonic: resolves bibliography automatically -> main.pdf
# or, with a TeXLive install:
make pdflatex
```

## Architecture (ImprovedGIN)

3-layer GIN, hidden dim 128. Input projection (46→128); each layer is a 2-layer
MLP with `train_eps`, BatchNorm, ReLU, Dropout(0.5) and an **additive residual
connection**; readout concatenates **sum + mean + max** pooling (384-d); a
3-layer MLP head (384→256→128→2) produces the logits. ~241K parameters.

## Citation

```bibtex
@misc{morales2026nodefeatures,
  title  = {Node Features Are (Almost) All You Need: Efficient Money Laundering
            Subgraph Classification on Elliptic2},
  author = {Morales Lino, Luis Angel and Castillo Mu\~noz, Ricardo Manuel and
            Castillo Diestra, Carlos Enrique},
  year   = {2026},
  note   = {Universidad Nacional de Trujillo. Preprint.}
}
```

## License

Code released under the MIT License (see `LICENSE`). The Elliptic2 dataset is
governed by its own license from its providers.
