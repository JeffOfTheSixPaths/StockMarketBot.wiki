# Datasets
- purpose: It's holding the datasets that we plan on using later
- `Nasdaq.csv` and `S&P500.csv` just has other values such as each company's sector
- `stockcsv.py` main use is for `nn_csv()`. This takes a stock ticker and two values, the number of days to consider and the number of days to look ahead. It then makes a csv file containing every value of consecutive prices and the average of the number of days to look ahead, taking into account the values passed into it.
- There is a bug in `stockcsv.py` where it cannot make multiple files within itself. To bypass this `run_stockcsv.py` runs it multiple times and generates the desired amounts of csv files. `combine_csvs.py` then combines all of the csvs generated into one file.

