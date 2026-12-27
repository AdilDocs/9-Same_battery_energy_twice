# PEAR: Protected Energy And Reserve

This is the code behind the paper "Selling the same battery energy twice: Reliability of distribution feeders when reserve is called during local renewable shortfalls".

## Where the data come from

You do not have to download anything to run the code. The prepared input file is already here: `data/german_hourly.csv`. If you want to build it yourself, these are the three sources.

- **Wind, solar, load and day-ahead prices** come from Open Power System Data, version 2020-10-06.
  - Page: https://data.open-power-system-data.org/time_series/2020-10-06/
  - On that page, download the file `time_series_60min_singleindex.csv` (about 124 MB).
- **Activated balancing reserve (aFRR)** comes from the German transmission system operators.
  - Page: https://www.netztransparenz.de/en/Balancing-Capacity/Balancing-Capacity-data/Activated-Balancing-Capacity
  - Go to "Activated aFRR quality-assured", choose 1 January 2018 to 31 December 2020, time zone UTC, all operators and "Deutschland", then download the CSV.
- **Reserve prices and tendered volumes** come from regelleistung.net.
  - Page: https://www.regelleistung.net/apps/datacenter/tenders/
  - You do not need to click through the page. The script downloads the daily files from 12 July 2018 to 30 September 2020 for you.

To rebuild the input file:

- Make a folder called `raw`.
- Save the Open Power System Data file as `raw/time_series_60min_singleindex.csv`.
- Save the reserve file as `raw/activated_afrr.csv`.
- Run `python prepare_data.py`. The result is written to `data/german_hourly.csv`.

## Getting started

- Use a recent version of Python 3. We used Python 3.13.
- Install the packages with `pip install -r requirements.txt`.
- PyTorch is only needed for the folder `learning`. You can remove that line if you do not use it.
- Run all commands from this folder.

## Only want the figures and tables?

- `python plot_figures.py` draws Figs. 3 to 15 from the saved results. It takes less than a minute.
- `python plot_figures.py eens cost` draws only the figures you name.
- `python make_tables.py` writes the LaTeX code of Tables 3 to 6.
- Figs. 1 and 2 are drawings made in LaTeX, so they are not part of this code.

## Want to repeat the whole study?

Run these in the same order:

- `python run_rules.py need tune limit_need`
- `python run_optimization.py` (one to two hours)
- `python run_optimization.py actual_price` (about half an hour)
- `python run_rules.py main parts forecasts sensitivity limit samples event example coincidence shifts checks` (about 15 minutes on four cores)
- `python make_tables.py`
- `python plot_figures.py`

A few things that help:

- The random numbers are fixed, so you should get the same results as we did.
- The code uses four processor cores. To change this on Linux or macOS, write for example `CORES=8 python run_rules.py main`.

## Learning-based methods

- Go into the folder with `cd learning`. The energy need in `results/need.npy` has to be there, and it is already included.
- `python evaluate_learning.py` tests the trained networks saved in `learning/runs`. It takes about five minutes.
- `bash train_all.sh` trains them again with three seeds. It takes about an hour and needs Linux, macOS or WSL.
- A new training run can end slightly differently on another computer.

## What is in each file

- `prepare_data.py` turns the downloaded files into one hourly input file.
- `feeder.py` holds the feeder, the batteries and the component failures.
- `forecast.py` makes the weather scenarios and calculates the energy need.
- `simulate.py` runs the Monte Carlo simulation and contains the PEAR rule and the simple rules.
- `optimize.py` contains the stochastic optimization and the perfect foresight schedule.
- `run_rules.py` and `run_optimization.py` run the cases of the paper.
- `plot_figures.py` and `make_tables.py` make the figures and tables.
- `learning` holds the four learning-based methods.
- `results`, `figures` and `tables` hold the output used in the paper.

## Good to know

- In the code and result files, PEAR is called `proposed`.
- `wind` and `solar` are shares of the installed capacity, and `load` is a share of the peak load.
- `price` is the energy price estimated from load, wind and solar. `price_actual` is the real day-ahead price, which this source has only from October 2018.
- `data/forecast_alternatives.npz` holds the energy need from the seven other forecast models in Table 5. Those models were run beforehand, and their code is not included.
- If you use the data, please cite the original sources above.
- The code was written with the help of Claude (Anthropic).
