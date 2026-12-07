# Jump position and rotation calls

Are rotation calls more frequent for non-first 3T jumps in combinations than for
solo 3T jumps?

3T is the main comparison. The 3S comparison provides context, and the difference
between the two gaps is exploratory. The analysis uses individual jumps from
senior singles programs. It counts technical-panel `<` and `<<` calls.

## Files

- [skating_supplement.ipynb](skating-jump-analysis/skating_supplement.ipynb): the concise analysis with
  saved results and the full Matplotlib code in a folded cell.
- [skating_supplement.pdf](skating-jump-analysis/skating_supplement.pdf): the two-page version.
- [skating_analysis.ipynb](skating-jump-analysis/skating_analysis.ipynb): the full working analysis,
  including count checks, bootstrap diagnostics, regression models and selection
  checks.
- [requirements.txt](skating-jump-analysis/requirements.txt): the Python packages needed to run the analysis.

The bootstrap samples skaters with replacement, keeping each skater's jumps
together. It uses 2,000 draws and seed 42. Two linear probability models check the
3T result, including a model with program type and skater fixed effects.

## Run

Use Python 3. From the repository root, run:

```bash
cd skating-jump-analysis
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyterlab
jupyter lab
```

Open a notebook, select this environment as its kernel and run the cells from top
to bottom. Both notebooks read the required CSV files directly from GitHub, so
internet access is needed. The full working notebook saves figures in a `figures/` folder beside the
notebooks.

## Data source

The data come from [BuzzFeed News figure-skating-scores](https://github.com/BuzzFeedNews/figure-skating-scores)
and cover 17 ISU competitions from October 2016 to December 2017. The dataset is
released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
The notebooks include links to the skating rules and original competition protocols.
