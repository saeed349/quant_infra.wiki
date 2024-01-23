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
For institutional clients, making sure that volume is accurate at different levels is important and evaluating the vendors and comparing their numbers is critical part of choosing this dataset. For example, in multiple EMEA domiciled companies (entities) that have listings in multiple countries.
Ferrari and Shell are good examples of this. Ferrari is Listed in both New York and Milan. Shell is listed in Amsterdam, London and New York.  
So based on your strategy, you might want to consider which volume is important for you, maybe its at the entity level that matters or maybe its a the trading venue level. In this project we are using the pricing data from [polygon](https://polygon.io/).

### Reference data.
Market cap, security identifiers, primary exchange, type of instrument (common share, ADR etc..), currently active or not. 
Its important that dataset is point in time so that we know things like which identifier was valid at each point, whether a stock is delisted or not. I have more examples in the below section that shows the importance of this. We are using [polygon](https://polygon.io/) for this dataset, but we are heavily relying on Quantconnects [security master](https://www.quantconnect.com/data/quantconnect-us-equity-security-master) for operations.

### Corporate action
Stock splits, dividends, mergers and acquisitions, rights issues and spin-offs. 
Having total return (capital gains as well as cash distributions such as dividends) is very critical for analyzing strategies with overnight positions. Here I am going with what Quantconnect provides as well. 

### Trading Calendar
Public holidays, market holidays, market session timing, expirations etc..

### Security master
You can think of this as powerful database/table to store an assortment of vital reference data and instrument. This is most often a derived datasets from the various other datasets and its very hard to come to one definition of security master, if you are looking from a front office/trading perspective it could be dataset that you can use for connecting your core datasets and alternative datasets, from a middle or back office perspective it could be way to marry the position and trade information from front office to the back office operations. Some vendors do provide variations of this and sometimes even a extensive cross reference datasets that has detailed information about the securities. 
Here I am going with what Quantconnect provides as well. 

### Sector classification
As the name suggests, this dataset contains information about the sector and industry in which the company falls into. Like the identifiers, there are standards to this datasets and all of them are owned by different organizations (govt and private). 
A few popular ones are
* SIC - Occupational Safety and Health Administration (US)
* NAICS - US Census Bureau (US)
* ANZSIC - Australian Bureau of Statistics.
* NACE - EU
* ICB - London Stock Exchange
* GICS - Owned by S&P global and MSCI.

Polygon provides SIC and Quantconnect has it from MorningStar. Now this dataset has application at different parts of the process starting from using this for diversification/risk in the strategy building to the back office processes. But where I have seen it been used the most is in standardized reporting and for connecting other datasets. For example, if you are risk manager in the credit risk team of a sell-side bank and if you are hedge fund counterparties are reporting their exposures using different standards, its very hard to do an apple to apple comparison. And the same goes with choosing alternative datasets as well, some vendors choose might provide industry level metrics based on a specific standard, so we would need that to connect it to our universe or portfolio. So the idea is choosing what's most popular and from my experience its GICS. 

### Fundamental data
This includes data from the balance sheet, income statement, ratios and other company reported metrics. This dataset is the very tricky dataset and most vendors out don't have any real PIT dataset for this. Restatements and errors are a common in company reported metrics, so its based on your strategy you need to decide what characteristics are important. Also a lot of effort goes from the vendors side into standardizing these metrics as well. Even though Polygon provides a version of this I decided to go along with what [Quantconnect](https://www.quantconnect.com/docs/v2/writing-algorithms/datasets/morningstar/us-fundamental-data) provides which is from MorningStar.
[Here's](https://www.spglobal.com/marketintelligence/en/news-insights/research/point-in-time-vs-lagged-fundamentals) a great report from S&P global about the difference between PIT and Lagged PIT data. Also S&P is one of the few vendors that I have seen that provides some good quality PIT global fundamental [datasets](https://www.spglobal.com/marketintelligence/en/solutions/fundamental-data). 

### Tick data 
There are multiple use for this data, you could use this for alpha research but I have seen it been used most at the execution side and for post trade analysis like transactional cost analysis and calculating VWAP. Polygon provide both trade and quotes (NBBO) from SIP feed. Another popular vendor that's used in this space is [Tickdata](https://www.tickdata.com/) and fortunately Quantconnect provides this dataset for US cash indices (taking away the pain of integrating Tickwrite).

# Choosing the right identifier
Ticker is what most people are used to using, but this is a nomenclature that mostly defined by the exchanges and it changes from venue to venue. 
To give a recent example when Facebook changed it name to Meta the trading ticker also changed, but that doesn't mean we have to treat this as a different time series as nothing changed other than the name. So for these reasons ticker is the least effective way of identifying a security. And top of that there are multiple levels at which an entity/security could be identified at and a common flow is as follows.
![image](https://github.com/saeed349/quant_infra/assets/17119819/35b2116f-0a28-4452-880b-7ed16d1b56f4)
<p align="center">
  <img src="https://github.com/saeed349/quant_infra/assets/17119819/35b2116f-0a28-4452-880b-7ed16d1b56f4" alt="Sublime's custom image"/>
</p>

