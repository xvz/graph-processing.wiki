All results-related scripts are in `*/results/plots/`. `*/results/<system>/<num-slaves>` is where log files for particular systems and number of machines go (see [here](benchmarking-on-ec2#grabbing-results)).

## Basic Structure
| File                | Description |
|:--------------------|:------------|
| `all-plots.pdf`     | PDF of all plots from [our experiments](data-and-paper) |
| `all-plots.tex`     | LaTeX file that generates the above PDF |
| `constants.py`      | Contains constants included by the `*.py` scripts |
| `data_*.py`         | Raw data parsed from our experiments |
| `gen-all.sh`        | Wrapper for `gen-data.py`, produces all `data_*.py` |
| `gen-data.py`       | Parses log files for a particular statistic (see `--help`) |
| `plot-all.sh`       | Wrapper for `plot*.py`, plots and saves *all* experimental data as `.eps` files to `*/results/plots/figs/` (needed for `all-plots.tex`) |
| `plot-paper.sh`     | Wrapper for `plot*.py`, plots and saves a subset of the experimental data as `.eps` (used for [our paper]#data-and-paper)) |
| `plot-with-cuts.py` | Plots specific data with y-axis cuts |
| `plot.py`           | Plots specific data (time, memory, network; master, premizan; etc.) |