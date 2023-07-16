# Datasets

Its purpose is holding the datasets that we plan on using later
- `Nasdaq.csv` and `S&P500.csv` just has other values such as each company's sector
- `stockcsv.py` main use is for `nn_csv()`. This takes a stock ticker and two values, the number of days to consider and the number of days to look ahead. It then makes a csv file containing every value of consecutive prices and the average of the number of days to look ahead, taking into account the values passed into it.
- There is a bug in `stockcsv.py` where it cannot make multiple files within itself. To bypass this `run_stockcsv.py` runs it multiple times and generates the desired amounts of csv files. `combine_csvs.py` then combines all of the csvs generated into one file.


# ML_Prediction

This was mostly written by Jude, so it's difficult for me to go into depth on how each of the folders works. 
It holds the various models that we've used and tested.
- `Univariate_Time_Series_LSTM/` uses the data of every consecutive daily price generated in a csv by `Datasets/stockcsv.py` in order to predict the exact price of the next day
- `Single_Dataset_LSTM/` is for testing the `Univariate_Time_Series_LSTM/` with MSFT (Microsoft) and AAPL (Apple).
- `Sentiment/` Holds a simple Bidirectional LSTM Model which was trained on a multitude of datasets but has a ~96% accuracy on the IMDB dataset
- `Multivariate_Time_Series_LSTM/` is our most advanced model as of 2023/07/15 it uses news data passed in from a Sentiment Analysis model as well as stock prices in order to classify the future prices as either "up" or "down"
- `variable/` holds model weights for (I think) the `Multivariate_Time_Series_LSTM/`

# Web_Scraping
This is where all of the news data collection occurs. This portion can go into a lot more depth, so look at it's page for more details.
- `APIs.py` defines a bunch of functions like `get_nyt()`, `get_guardian()` which are used to help use their respective APIs to get news Headlines and Lead Paragraphs.
- `Formating_the_APIs.py` uses the functions defined in `APIs.py` to call the news organization's APIs which are then formatted into a dictionary that uses dates as its key and a list of all of the article data as the value. This is saved as a JSON file.
- `Statistics.py` defines many statistics functions. This was originally designed as a way to incorporate transfer learning in our model to pass data from our Sentiment Analysis model to the `Multivariate_Time_Series_LSTM/`. This will likely be removed in the future as transfer learning seems to be less effective.
- `dataToCSV.py` uses the JSON file made by `Formating_the_APIs.py`, combines it with each date's respective stock prices (there are multiple for Open, Close, High, Low, etc given by the library we're using to get the price data), and then passes it through the Sentiment Analysis model in order to make the dataset for `Multivariate_Time_Series_LSTM/` currently named `IDIDIT.csv`