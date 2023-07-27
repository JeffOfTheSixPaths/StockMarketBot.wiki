This is showing how the major variables that are being used to store articles, stock, and date data in `Web_Scraping/dataToCSV.py`

# articles
- it's made on lines 58, 61, and 65 using the `load_d2a()` function that's defined on line 45
```py
articles = {
    date: {
        'nyt': [ nyt articles ],
        'theguardian': [ TheGuardian articles ],
        'other org': [ their articles ]
    }
}
```
- put in a date (like 2023-07-23) and get back a dict of the orgs to their articles

# stock_data
- defined on line 72 with the function `get_stock_data()` that's defined on line 35
- this is a pandas dataframe

```
             Adj Close                   Close                    High                     Low                    Open                Volume
                  AAPL         SPY        AAPL         SPY        AAPL         SPY        AAPL         SPY        AAPL         SPY      AAPL        SPY
Date
2023-06-27  188.059998  436.170013  188.059998  436.170013  188.389999  436.809998  185.669998  431.880005  185.889999  432.350006  50730800   72813700
2023-06-28  189.250000  436.390015  189.250000  436.390015  189.899994  437.440002  187.600006  434.410004  187.929993  435.049988  51216800   75636000
2023-06-29  189.589996  438.109985  189.589996  438.109985  190.070007  438.279999  188.940002  435.540009  189.080002  435.959991  46347300   67882300
2023-06-30  193.970001  443.279999  193.970001  443.279999  194.479996  444.299988  191.259995  441.109985  191.630005  441.440002  85069600  104921500
2023-07-03  192.460007  443.790009  192.460007  443.790009  193.880005  444.079987  191.759995  442.630005  193.779999  442.920013  31458200   32793400
```
- notice the gaps in the `Date` index of the dataframe, this is dealt with later in the code

# list_of_dates
- made in `Web_Scraping/Formatting_the_APIs.py` on line 26
- defined in `Web_Scraping/dataToCSV.py` on line 76
- just a list `list_of_date = [ "2021-07-27" , "2021-07-28" ... ]
- every date between now and "go back how many years" in the config file
- this is used to check which dates are missing from the stock's price history

# dates_of_the_stock
- defined on line 77, but assigned values on the line 83
```py
dates_of_the_stock = {
    date1: [ Open price, High price, Low price, Close price, Adj Close price, and Volume ],
    date2: [ same thing as ^ but for this date ]
}
```
- turns the keys into `list_of_stock_dates` on line 88 which is a list of the keys/dates
# articles_and_stock_price
- defined on line 98
- this is a 3d array of `[[ dict of certain date's articles, same date's stock prices]]` where the articles and stock prices are lists as well
- Ex:
```
articles_and_stock_price = [ 
                           [ { 'org1': [ that date1's articles ] } , [100, 80, 100] ],
                           [ { 'org2': [ that date2's articles ] } , [120, 90, 120] ]
                           ]
```



