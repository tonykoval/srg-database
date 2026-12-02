# Constructed SRG catalogs (graph6)

Strongly regular graphs constructed by cascading Godsil–McKay switching (see [`../paper/`](../paper/)),
bundled in **`srg_constructed_catalogs.tar.gz`** (one graph per line, **graph6** format).

```bash
tar xzf srg_constructed_catalogs.tar.gz
```

| File (inside the archive) | Parameter | Graphs in archive | Total constructed |
|---|---|---|---|
| `new_srg_50_21_8_9.g6` | SRG(50,21,8,9) | 16,939 (full) | 16,939 |
| `new_srg_50_28_15_16.g6` | SRG(50,28,15,16) | 16,939 (full) | 16,939 |
| `sample_srg_49_24_11_12.g6` | SRG(49,24,11,12) | 5,000 (sample) | **395,966** |
| `sample_srg_57_24_11_9.g6` | SRG(57,24,11,9) | 5,000 (sample) | **1,122,556** |
| `sample_srg_57_32_16_20.g6` | SRG(57,32,16,20) | 5,000 (sample) | **1,122,556** |

**Grand total constructed this work: 2,674,956 graphs** (all lower bounds — the cascades can be
continued). Load with nauty (`labelg`, `dreadnaut`), SageMath (`Graph(line, format="graph6")`),
networkx, etc.

Every graph was verified valid (degree, λ, μ) and asymmetric (`|Aut|` = 1, except 48 of the
SRG(50,21,8,9) graphs which have `|Aut|` = 2). The two SRG(57,·) families exceed 70 MB each
(1.12M graphs) and are shipped here as 5,000-graph samples; the full catalogues are regenerable
from the seeds and scripts in the [orbit-gen](https://github.com/tonykoval/orbit-gen) repository,
or available on request.

*(The graphs are bundled as a compressed archive because raw graph6 text — random-looking ASCII —
trips GitHub's secret-scanning false positives.)*

## Quick check (SageMath)

```python
for line in open("new_srg_50_21_8_9.g6"):
    G = Graph(line.strip(), format="graph6")
    assert G.is_strongly_regular(parameters=True) == (21, 8, 9)   # (k, λ, μ)
```

## Kovaľ–Mačaj 2015

The folder [`kovalmacaj2015/`](kovalmacaj2015/) holds the graphs of the 2015 joint work of A. Kovaľ and M. Mačaj
(strongly regular graphs with an automorphism of order 3, from orbit matrices of A. Kovaľ's master's thesis, lifts by
M. Mačaj), one gzip-compressed graph6 file per parameter set; see its README. The switching-cascade catalogues above
(Kovaľ 2026) are a separate collection: they were grown from seeds of the 2015 data in May–June 2026.
