# Kovaľ–Mačaj 2015: strongly regular graphs with an automorphism of order 3

Graphs of the 2015 joint work of **A. Kovaľ and M. Mačaj** (FMFI UK, Bratislava): orbit matrices for an
automorphism of order 3 from A. Kovaľ's master's thesis *Konštruktívna enumerácia grafov* (2015, supervised by
M. Mačaj), lifted to adjacency matrices by M. Mačaj. The order-3 counts were printed in the thesis (Tables 6.4 and 6.6)
and in A. Kovaľ, *O malých silne regulárnych grafoch s automorfizmom rádu 3*, Študentská vedecká konferencia FMFI UK,
Bratislava, 2015, pp. 16–23, Table 2, ISBN 978-1518759055
(<https://compbio.fmph.uniba.sk/svk2015/svk2015-zbornik.pdf>).

Every file is gzip-compressed graph6, one graph per line, one line per isomorphism class (canonical form of nauty
`labelg`, sorted). The stored 2015 matrices were recounted on 2 Dec 2026: every matrix was checked exactly
(symmetric 0/1, zero diagonal, A² = kI + λA + μ(J − I − A)), canonicalised with nauty `labelg`, and the class counts
and automorphism-group histograms agree with the 2015 tables. Checksums: `SHA256SUMS`; counts and sizes: `FILES.tsv`.

| File | Graphs | What |
|---|---:|---|
| `srg_37_18_8_9_KovalMacaj2015.g6.gz` | 37 | all graphs with an automorphism of order 3 (6 outside Spence's 6,760) |
| `srg_41_20_9_10_KovalMacaj2015.g6.gz` | 264 | all graphs with an automorphism of order 3 |
| `srg_45_22_10_11_KovalMacaj2015.g6.gz` | 11,536 | all graphs with an automorphism of order 3 |
| `srg_49_18_7_6_KovalMacaj2015.g6.gz` | 243 | all graphs with an automorphism of order 3 |
| `srg_49_24_11_12_KovalMacaj2015.g6.gz` | 5,097 | union of the next two files |
| `srg_49_24_11_12_KovalMacaj2015_Z3.g6.gz` | 4,295 | all graphs with an automorphism of order 3 |
| `srg_49_24_11_12_KovalMacaj2015_repsa.g6.gz` | 802 | further graphs (all with trivial group) from a list of lifts by M. Mačaj dated January 2015 |
| `srg_50_21_8_9_KovalMacaj2015.g6.gz` | 4,353 | all graphs with an automorphism of order 3 |
| `srg_53_26_12_13_KovalMacaj2015.g6.gz` | 4,438 | all graphs with an automorphism of order 3 |
| `srg_57_24_11_9_KovalMacaj2015.g6.gz` | 672 | graphs with an automorphism of order 3 fixing 6 or 9 vertices, from A. Kovaľ's master's thesis (FMFI UK 2015, §6.4; f = 6 and 9 only, not complete for order 3) |
| `srg_49_24_11_12_KovalMacaj2015_twograph_completion.g6.gz` | 64,209 | all descendants of the 2,177 regular two-graphs on 50 points spanned by the 2015 graphs (lists completed in Oct. 2026) |
| `srg_50_21_8_9_KovalMacaj2015_twograph_completion.g6.gz` | 14,760 | all srg(50,21,8,9) in the switching classes of those two-graphs (Oct. 2026) |
| `srg_50_28_15_16_KovalMacaj2015_twograph_completion.g6.gz` | 13,838 | all srg(50,28,15,16) in the switching classes of those two-graphs (Oct. 2026) |

The order-3 classifications are classifications of the graphs *with an automorphism of order 3* only; none of the rows
above is completely classified. Counts from different collections are not added in the Library, since their overlap is
generally not known.

The same 2015 work also obtained larger sets by switching from the order-3 graphs; those graphs were not kept, and only
their numbers survive (K15 Table 2 and thesis Table 6.6): 6,802 (37,18,8,9), 5,214 (41,20,9,10), 51,104 (45,22,10,11),
1,471 (49,18,7,6), 702,395 (49,24,11,12), 87,408 (50,21,8,9) and 15,122 (53,26,12,13). The Library lists them as
published lower bounds citing K15.
