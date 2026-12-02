# NL₁₃(36): 38 strongly regular graphs srg(1296, 481, 172, 182)

**Source.** D. Plummer and A. Kovaľ, *New strongly regular graphs of negative Latin square type NL₁₃(36)*, Zenodo,
2 December 2026, doi:[10.5281/zenodo.24760712](https://doi.org/10.5281/zenodo.24760712).
Original repository: <https://github.com/dylan-plummer/nl13-36> (graphs in `deposit/family/graphs/nl13_0.g6` …
`nl13_37.g6`).

**Licence.** CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), as for the deposit. Please cite the deposit
above when you use the graphs.

**File.** `srg_1296_481_172_182_PlummerKoval2026.g6.gz`: the 38 graphs of the deposit, one per line, graph6, gzip;
line i+1 is the deposit's `nl13_i.g6` byte for byte (i = 0, …, 37). Checksum in `SHA256SUMS`.

**Complements.** The complements are srg(1296, 814, 514, 506), the complementary row; take complements of the 38 graphs
(for example `nauty-complg`).

**Checks done by the Library (2 Dec 2026).** The deposit's own `SHA256SUMS` files pass; every graph was decoded with the
Library's own graph6 reader and checked exactly (integer identity A² = 481 I + 172 A + 182 (J − I − A) on all pairs);
nauty `labelg` gives 38 distinct canonical forms, so the 38 graphs are pairwise non-isomorphic. Both rows were open
("?") in Brouwer's table when the deposit appeared.
