This architecture should pull data from the OANDA API in the format required for my trading strategy, and then place trades per the strategy's outputs.

Data input will be in the following format, either CSV or Pandas DataFrame:
Entry time frame: ["Date", "O", "H", "L", "C",]
Entry time frame +1: ["Date", "O", "H", "L", "C",]

We need 200 rows of entry time frame data for each run of the strategy, and a corresponding number of rows of higher time frame data. So, for example, if we pull 200 candles of M5 data, we will need 67 rows of M15 data. For my merge functions, it may end up being easier to pull extra rows of data so that the timeframes are divisible by each other. For example: in the above scenario, we pull 201 candles of M5 data so that all 67 rows of M15 data can merge correctly. 

The architecture should be able to work with different timeframes of data, so we should be able to specify whether or not we are trading M15 with H1 candles, or M5 with M15 candles, or H1 with H4 candles, for example. My strategy is completely flexible and is timeframe agnostic.


My trading strategy outputs the following: 
It then outputs:
'Stop Loss',
'Entry Price',
'Target Price 1',
'Target Price 2',
'Type of Trade',
'Pct of Portfolio',
'TP1 vs TP2 Split'

As a Python dictionary.





Your architecture should:
1) Pull an appropriate number of rows of forex data from the OANDA v20 API
2) Call my strategy functions to create the trade setup (I can provide a placeholder strategy function for testing purposes) 
4) Place the trade (check first that it isn't the exact same trade you just made, if it's the exact same trade, wait)

And loop through this all day, checking every X number of minutes for new candles (where X is the number of minutes specified in the Entry Time Frame above.

5) There should be some logging of whether a trade was successful or not.


Additional details:
- The bot should be able to trade as a Demo Account or as a Live Account. 
- The bot needs only an 'On' switch and an 'Off' switch. 
- Someday, the bot should have a Flask interface so I can run it on a server and watch the data viz live via my Bokeh scripts! Not part of this initial milestone though :)
- I should be able to deploy this bot locally, or on PythonAnywhere
