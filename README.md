# PyGMT Mapping

![Project banner](assets/banner.svg)

Contour mapping with PyGMT. Requires GMT binaries.

**Project status:** PARTIAL

## How to run

```bash
# from this repository root
jupyter notebook
```

## Special dependencies

`pygmt` plus GMT binaries (optional). Map cells are skipped automatically when unavailable.

## Data

| File | Status |
|---|---|
| - | No external data required |

See `DATA_MANIFEST.md` for original paths and next actions.

## Notebooks

| Notebook | Status | Notes |
|---|---|---|
| `pygmt_basemap_setup.ipynb` | OPTIONAL LIBRARY | Needs library `pygmt` |
| `pygmt_contour_map.ipynb` | OPTIONAL LIBRARY | Needs library `pygmt` |
| `pygmt_figure_example.ipynb` | OPTIONAL LIBRARY | Needs library `pygmt` |

## Notes

- Notebook outputs were cleared to keep the repository small; rerun a notebook to regenerate plots.
