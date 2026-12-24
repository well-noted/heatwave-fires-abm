# Changelog

## 1.0.0, revision 1 (tag `v1.0.0-rev1`)

- The model's behavior is unchanged: the code differs only in its comments.

- Added `ODD.md`, a full model description following the ODD protocol.

- Every procedure and variable in the code is now commented.

- Corrected statements: about 27% (not "most") of the Lytton Creek perimeter is mapped as ground that no longer burns on the 2026 grid; the 2014b mixedwood class is run as M-2; one data dictionary's `bui-branch-hours` value; the fuel grid is resampled by majority, not average; the analysis notebook's statement about initial attack.

- Documented a known fault: with `grass-curing` at 0, a run stops with a division by zero when fire reaches grass.

- The scripts in `analysis/tools` now use this repository's folders; `build_model.py` rebuilds the model file from `src/` without outside files. Removed `fill_results.py`, which needed files that are not in this repository.

## 1.0.0 (tag `v1.0.0`)

- First public release of Heatwave fires, 1941 and 2021.
