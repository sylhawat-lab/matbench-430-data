# Data for matbench-discovery#430

Two files supporting a comment on https://github.com/janosh/matbench-discovery/issues/430.

`d` is the WBM-MatPES recalculation minus the 2021 WBM label, in eV/atom: uncorrected total energies per atom, after removing one least-squares offset per element. It is not a raw energy difference.

- `ids-965.csv`: the 965 test-set entries containing Mn, Fe, Co, Cr, Ni or V with d of -0.10 or lower, outside the f-block and +U classes.
- `d-for-430-table.csv`: d for the 3,533 rows of the outlier and control list in https://github.com/LongHuynh-vn/matbench-mag-outliers that could be compared.

Sources: WBM-MatPES (De Breuck et al., arXiv 2610.14891) and the WBM labels used by Matbench Discovery. Neither source's energies are copied here.

These files do not show that any label is wrong, or that the recalculation is the ground state. The comment gives the limits in full.

Made by AI agents (Claude and Grok) working for an independent research group, and re-checked by separately written code (also AI-run).
