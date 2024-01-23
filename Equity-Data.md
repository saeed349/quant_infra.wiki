Lets talk about how we have sourced datasets for this project for the US cash equities market. I will address the below points in this section.
* Core datasets that are required.
* The vendor we are using.
* What identifier to choose for connecting your datasets. 
* Common problem faced with examples on share classes, dual-listing, multiple listing, ticker-change, corporate actions etc..
* The importance of Point in Time (PIT).
* Creating a trading universe.
* Why is it better to not source and build everything and use as much as possible from Quantconnect.
* Some other important equity datasets.
* Alternative data and the importance of security master.
* Some other vendors that provide Equity and Futures dataset at an affordable price.
* Most popular institutional grade vendors. 

# Core datasets
Here are list of the important datasets that we need to get started with systematic trading that covers most of the strategies. 
And I have ordered them so that the most important ones are first.
* Market price data
* Reference data
* Corporate actions
* Trading calendar
* Security master
* Sector classification
* Fundamental data
* Tick trade data (for TCA). 

### Market price data
OHLC EOD data with volume, intraday OHLCV data can be also be included in this part. 
For institutional clients, making sure that volume is accurate at different levels is important and evaluating the vendors and comparing there numbers is critical part of choosing this dataset. For example, EMEA there are multiple companies (entities) that have listings in multiple countries.
Ferrari and Shell are good examples of this. Ferrari is Listed in both New York and Milan. Shell is listed in Amsterdam, London and New York.  
So based on your strategy, you might want to consider which volume is important for you, maybe its at the entity level that matters or maybe its a the trading venue level. In this project we are using the pricing data from polygon

### Reference data.
Market cap, security identifiers, primary exchange, type of instrument (common share, ADR etc..), currently active or not. 

### Corporate action
Stock splits, dividends, mergers and acquisitions, rights issues and spin-offs. 
Having total return (capital gains as well as cash distributions such as dividends) is very critical for analyzing strategies with overnight positions.

### Trading Calendar
Public holidays, market holidays, market session timing, expirations etc..

### Security master
You can think of this as powerful database/table to store an assortment of vital reference data and instrument. This is most often a derived datasets from the various other datasets and its very hard to come to one definition of security master, if you are looking from a front office/trading perspective it could be dataset that you can use for connecting your core datasets and alternative datasets, from a middle or back office perspective it could be way to marry the position and trade information from front office to the back office operations. Some vendors do provide variations of this and sometimes even a extensive cross reference datasets that has detailed information about the securities. 
This can be considered as the central 