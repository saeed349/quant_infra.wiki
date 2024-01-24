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
Below is a compilation of crucial datasets essential for commencing systematic trading. The ordering prioritizes the most significant datasets at the top.
* Market price data
* Reference data
* Corporate actions
* Trading calendar
* Security master
* Sector classification
* Fundamental data
* Tick trade data (for TCA). 

### Market price data
Certainly, here's a refined version of the paragraph:
Include OHLC EOD data with volume and intraday OHLCV data in this section. For institutional clients, ensuring accurate volume information at different levels is crucial. Evaluating vendors and comparing their numbers is a critical part of selecting this dataset, especially when dealing with EMEA-domiciled companies listed in multiple countries. Notable examples include Ferrari and Shell, both of which are listed on various international exchanges. Ferrari, for instance, is listed in both New York and Milan, while Shell is listed in Amsterdam, London, and New York. Depending on your strategy, you may need to consider whether entity-level volume or trading venue-level volume is more important. In this project, we utilize pricing data from [Polygon](https://polygon.io/).

### Reference data.
Include market cap, security identifiers, primary exchange, and the type of instrument (common share, ADR, etc.) and other necessary details of the security in this dataset. It's crucial that the dataset is point-in-time, allowing us to track details such as which identifier was valid at each point and whether a stock is currently active or delisted. The significance of this is further illustrated in the following section. For this dataset, we utilize [Polygon](https://polygon.io/), but our operations heavily depend on Quantconnect's [security master](https://www.quantconnect.com/data/quantconnect-us-equity-security-master).

### Corporate action
Stock splits, dividends, mergers and acquisitions, rights issues and spin-offs. 
Having total return (capital gains as well as cash distributions such as dividends) is very critical for analyzing strategies with overnight positions. Here I am going with what Quantconnect provides as well. 

### Trading Calendar
Public holidays, market holidays, market session timing, expirations etc..

### Security master
Consider this as a robust database/table designed to store a variety of essential reference data and instruments. It's typically a derived dataset compiled from various other datasets, making it challenging to arrive at a single definition of a security master. From a front-office or trading standpoint, it serves as a dataset for connecting core datasets and alternative datasets. For middle office it could be essential part of execution and from a back-office perspective, it acts as a means to reconcile position and trade information between front-office and back-office operations. Some vendors offer variations of this, even an extensive cross-reference dataset with detailed information about the securities. In this context, I am aligning with what Quantconnect provides.

### Sector classification
As the name suggests, this dataset contains information about the sector and industry in which the company falls into. Like the identifiers, there are standards to this datasets and all of them are owned by different organizations (govt and private). 
A few popular ones are
* SIC - Occupational Safety and Health Administration (US)
* NAICS - US Census Bureau (US)
* ANZSIC - Australian Bureau of Statistics.
* NACE - EU
* ICB - London Stock Exchange
* GICS - Owned by S&P global and MSCI.

Polygon provides SIC and Quantconnect has it from MorningStar. Now this dataset has application at different parts of the process starting from using this for diversification/risk in the strategy building to the back office processes. But where I have seen it been used the most is in standardized reporting and for connecting other datasets. For example, if you are risk manager in the credit risk team of a sell-side bank and if your hedge fund counterparties are reporting their sector exposures using different standards, its very hard to do an apple to apple comparison. And the same goes with choosing alternative datasets as well, some vendors provide industry level metrics based on a specific standard, so we would need that standard to connect it to our universe or portfolio. So the idea is choosing what's most popular and from my experience its GICS. 

### Fundamental data
This encompasses data from the balance sheet, income statement, ratios, and other company-reported metrics. Handling this dataset can be quite tricky, as most vendors lack a genuine Point-In-Time (PIT) dataset for it. Restatements and errors are common in company-reported metrics, so depending on your strategy, you need to decide which characteristics are crucial. Vendors put considerable effort into standardizing these metrics. Despite Polygon offering a version of this dataset, I opted to align with what [Quantconnect](https://www.quantconnect.com/docs/v2/writing-algorithms/datasets/morningstar/us-fundamental-data) provides, which is sourced from MorningStar. [Here's](https://www.spglobal.com/marketintelligence/en/news-insights/research/point-in-time-vs-lagged-fundamentals) a comprehensive report from S&P Global detailing the difference between PIT and Lagged PIT data. S&P is also among the few vendors that offer high-quality PIT global fundamental [datasets](https://www.spglobal.com/marketintelligence/en/solutions/fundamental-data).

### Tick data 
There are multiple use for this data, you could use this for alpha research but I have seen it been used most at the backtesting and execution analysis like transactional cost analysis and calculating VWAP. Polygon provide both trade and quotes (NBBO) from SIP feed. Another popular vendor that's used in this space is [Tickdata](https://www.tickdata.com/) and fortunately Quantconnect provides this dataset for US cash indices (taking away the pain of integrating Tickwrite). In our situation, I do most of my backtest in the Quantconnect cloud platform leveraging the granular data on the platform. 

# Choosing the right identifier
Ticker is what most people are used to using, but this is a nomenclature that mostly defined by the exchanges and it changes from venue to venue. 
To give a recent example when Facebook changed it name to Meta the trading ticker also changed, but that doesn't mean we have to treat this as a different time series as nothing changed other than the name. So for these reasons ticker is the least effective way of identifying a security. And top of that there are multiple levels at which an entity/security could be identified at and a common flow is as follows.

![image](https://github.com/saeed349/quant_infra/assets/17119819/35b2116f-0a28-4452-880b-7ed16d1b56f4)

Here all the IDs are depicted to represent the hierarchies and they are not real identifiers. 
A entity with Entity ID could be a conglomerate that has portfolio of companies under it and we could assign Company ID for each and these could be public or private companies and so is the main entity. If the portfolio Company is traded and listed in multiple countries then we assign a Security ID for these securities and finally in each countries there could be multiple exchanges where they are being traded so we would need a Trading Item ID. From a pure execution point of view Trading Item ID is what matters, but from an analysis point of view, all the above levels are very important. For example, the fundamentals of a company could be obtained at the Company ID level where that same fundamental is applicable at multiple Security ID levels if they are traded at different countries. 

Entity relationships can get very complicated and fortunately there are some good standard identifiers that we can use for our strategies. The most popular ones are FIGI, ISIN, CUSIP, SEDOL and each major vendor have their own entity mapping ids and most of them lets you seamlessly map from their mapping to these 4 IDs or at least to one of them. The same goes for Quantconnect, in our project we have chosen FIGI as our base identifier and using FIGI we are connecting to Quantconnects identifier called the [Symbol](https://www.quantconnect.com/docs/v2/writing-algorithms/key-concepts/security-identifiers).
Now why FIGI, here are my reasons
* FIGI is co-owned by Bloomberg and its open. So you can easily look up the current [FIGIs](https://www.openfigi.com/).
* ISIN, CUSIP and SEDOL are all owned by different organizations and there's a licensing agreement. And even part of FIGI is not free. 
* If you are a Bloomberg terminal user (which most institutions are) and if you use [EMSX](https://www.bloomberg.com/professional/product/trading/execution-management-system/) which is Bloomberg Execution services which is a portal to the sell-side/prime brokers, things get much easier if you use FIGI. 
* And last but not least, Polygon provides FIGI. 

Now even if we are using FIGI, we have FIGI at different hierarchies just like other identifiers.
<p align="center">
  <img src="https://github.com/saeed349/quant_infra/assets/17119819/1709d1a7-5a88-4cb3-8eaf-ba0686533a05" alt="Sublime's custom image"/ style="width:200px;">
</p>
![image](https://github.com/saeed349/quant_infra/assets/17119819/1709d1a7-5a88-4cb3-8eaf-ba0686533a05)
What we are interested in the case of US cash equities is the composite FIGI as Quantconnect lets you traverse all these 4 identifiers to their Symbol for easy connection to their rest of their datasets and it automatically sends to the right venue based on the broker. Here composite FIGI is at the Security ID level in our above hierarchy. Below is an snippet from openFIGI that shows the composite FIGI and different Trading level FIGI for the ticker APPL and you can check it out using this [link](https://www.openfigi.com/search#!?simpleSearchString=Apple%20Inc&page=1&filters=NAME:..APPLE%20INC~SECURITY_TYP:..Common%20Stock~COMPOSITE_ID_BB_GLOBAL:..BBG000B9XRY4&sort=EXCH_CODE).
![image](https://github.com/saeed349/quant_infra/assets/17119819/2df1edae-0d14-4f11-a2dc-373c8f2292a0)

Even FIGI is not a perfect solution, FIGI as standard came around 2010 so most of the mapping prior that is not perfect. A well used identifier at the Trading level is SEDOL + Exchange symbol as it overcomes a few issues FIGI has. But unfortunately SEDOL is not free and most affordable data vendors don't provide and those who provide has licensing agreement with LSE (London Stock Exchange) or needs the end client to have an agreement. 

### Few examples showing the significance of having the right set of identifiers and knowledge of entities.
#### Dual Listings
Alphabet Inc.
2004 - IPO with ticker GOOG
2015 - Dual Listings based on class of shares, ticker GOOG becomes GOOGL.
2015 - The company changed its name from Google to Alphabet. 
During this change, not only the tickers but the 4 identifiers could also change, so its important to have an entity mapping in place. 
Since there are 2 securities from the same underlying, if we don't remove in our universe selection algorithm, we would have unwanted exposure to certain entities.

#### Multiple Listings
Certain companies have listings in multiple countries and therefore its important to understand which one is the primary listing. This is important if you are running a Global strategy. 
Ferrari and Shell are good examples of this. Ferrari is Listed in both New York and Milan. Shell is listed in Amsterdam, London and New York.  

#### Mergers, Acquisition and delisting
One example of a company that changed its ticker symbol after a merger is DowDuPont Inc. In 2017, Dow Chemical and DuPont merged to form DowDuPont. Following the completion of the merger, DowDuPont underwent a restructuring and subsequently split into three separate companies: Dow Inc., DuPont de Nemours, Inc., and Corteva Inc. Each of these new entities has its own unique ticker symbol on the stock market. This is a common occurrence in mergers and demergers, where the resulting companies often adopt new ticker symbols reflecting their changed corporate identities.

# Trading Universe
Now that we have defined all our datasets, one of the first step in trading most long short strategies is creating a defining universe of stocks in which you can run your strategies on. And the criteria is often selecting most liquid stocks with above a certain market capitalization and ideally we would have a universe defined at the beginning of each month going back to the complete history we are interested in a point in time manner. A very rudimentary selection process is
1. Everyday in the US equity market there are more than 10K symbols that are trading in the stock asset class. Out of there are common stock, ETF, ADR, Warrants, Rights and in our case we are only interested in single names, so common stock. 
2. Then we need to select the primary listings (relevant more in foreign markets) and dual listings.
3. Once we have that we can filter by market cap, eg: 100mn USD cutoff.
4. And later we filter on the average dollar volume (closing price multiplied by total volume trader) over the last n number of days to make sure we are only selecting liquid instruments, eg: 1mn USD cutoff.
Quantconnect [algorithm framework](https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/overview) has even more advanced universe definition methods and would encourage you define that in your final strategy. But you can also define the above as course universe definition in your warehouse as an upstream process before calculating custom indicators or signals on a universe of stocks. 

### Some other commonly used datasets for cash equity strategies
 * Analyst estimates (detailed and consensus).
 * Short interest and 13F datasets
 * Factor models
 * Ownership reports and other Company fillings (8K, 10Q) reports from SEC.
 * Earnings transcripts analysis.
 * News and sentiment data.
 * Options data

### Alternative data
This is where the edge (or alpha) mostly lies and having worked in multiple data strategy teams over the years one thing I have learned is that time is money and being to iterate over ideas and datasets as quickly as possible is an important KPI of a successful data strategy initiative.
And there are multiple aspects to a successful alternative data strategy process and here are few of those. 
* Data Scouting - who are your partners, how often you meet with them, How do you maintain and grow that relationship.
* Data evaluation and onboarding process - how long does it take you from identifying a potential dataset to testing it and what are the legal and compliance process involved in it and how can we expedite these processes.
* Data engineering - how long does it take to integrate the dataset. 
* Cross reference dataset - having a rich cross reference dataset makes it easier to integrate a wide range of alternative datasets.

### Other Vendors
* [Databento](https://databento.com/)
Have a very unique pricing model that's by usage and opens up a lot of institutional grade datasets to retail traders.
 * CME Futures pricing dataset
 * NASDAQ TotalView - full order book data for equities.

* [Intrinio](https://intrinio.com)
Expensive than Polygon, but have more offerings and aimed at institutional investors. Has data sharing via Snowflake as an option. 

* [Kibot](https://www.kibot.com/buy.aspx)
Really cheap futures and equities pricing dataset, both EOD and intraday.

### Institutional Vendors
For all the core datasets mentioned in the beginning of this page, here are the most popular vendors in the institutional space that offers most of these datasets. The pricing of datasets from these vendors runs in the hundreds of thousands of dollars per year and for that reason its out of question for the retail clients. 
* Bloomberg
* S&P Global
* Refinitiv
* Factset

