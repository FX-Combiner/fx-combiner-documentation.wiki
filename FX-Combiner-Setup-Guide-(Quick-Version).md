Quickest manner to setup the FX combiner with minimal settings – steps highlighted in green

# Section A. Setup the EA and indicators on MT4:
1. Click on File → Open Data Folder to access the folder where files need to be placed
2. Copy the ex4 file (Fxcombiner) latest version to the data folder/MQL4/Experts.
3. Copy your indicators to the data folder/ MQL4/Indicators.
4. Right click on indicators / experts in MT4 Navigator section and click refresh. You should be able to now see your indicators and FX-Combiner under the indicators and experts section.
5. Please note that only indicators with buy and sell buffers send signals for entry and exit. Therefore, only such indicators can be used in FX-Combiner.

# Section B. Steps to setup the FX-Combiner
1. Select TradeType as NormalTrade
2. Enter a LotSize
3. Enter your Take Profit (TP) and Stop Loss (SL) values using absolute values OR Average True Range (ATR)
10. IndicatorEntrySetting: Used to define how many indicators need to give you a signal in order to enter or exit a trade
11. Indicator1EntrySetting: Used to define the settings for your first indicator used to enter trades.
14. Note that if you do not wish to use an indicator for exiting trades and rely on TP / SL to exit, simple set all 5 exit indicator settings to False and set the number of confirmation signals in IndicatorEntrySetting to 1
