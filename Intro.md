My passion lies in the realms of data analysis, quantitative research, and machine learning models. However, my journey often takes me beyond these realms, involving substantial work in quant, infrastructure development, and ETL processes - a necessity to enable the data analysis and ML work that I find most fulfilling.

In 2019, my focus shifted towards testing and running fully systematic strategies for the forex spot market, leading to the creation of [MBATS](https://github.com/saeed349/Microservices-Based-Algorithmic-Trading-System). As I delved into the domain of cash equities later on, the need for scalability prompted the migration of certain architectural components to the [cloud](https://github.com/saeed349/Quant-Trading-Cloud-Infrastructure). Fast forward four years, and I've undergone a comprehensive overhaul of my research and trading infrastructure. Having recently transitioned from a full-time role, I dedicated my sabbatical to various personal data projects, seizing the opportunity to revamp my infrastructure for scalable and cost-efficient operations. This period also involved assisting an old colleague in setting up the data infrastructure for a new fund. Eager to contribute to the community, I aim to share the architecture, design, and thought process underlying this buildout, drawing upon the feedback received from previous projects like MBATS.

The objectives for this setup were pretty straightforward:

* Be able to ingest and conduct quantitative research on large market and alternative datasets.
* Perform complex computations on large and diverse datasets.
* Execute deep learning, reinforcement learning agents, and intricate simulations.
* Backtest strategies and transition these strategies into production with ease.
* Being able to run fully systematic strategies on US Cash Equities.
* Built tools, reports and alerts to help me with discretionary trading.
* Try not to reinvent the wheel - leverage powerhouse platforms like Quantconnect handle the heavy lifting wherever possible.

Throughout my career, I've had the privilege of collaborating with exceptionally talented individuals in the quantitative space. The current iteration of my approach draws inspiration from these collective experiences. It's important to note that I'm not asserting this as the definitive approach, as there is no singular right way to tackle these challenges. I've witnessed portfolio managers and traders achieving success using tools as simple as Excel to performing complex calculations and analytics directly within transactional databases using SQL. The key takeaway that I learned was that success lies not in adhering to a specific method but in finding the approach that fits the unique nature of your work and your style.

In larger institutions, standardized infrastructures are common, providing portfolio managers and traders with frameworks to conduct research and develop trading strategies. These systems are highly sophisticated, incorporating a myriad of middle office, back office, and ancillary systems crucial to overall operations. However, the objective here is not to replicate such comprehensive systems. Instead, the focus is on delving into the design and thought process behind a setup that has proven effective for me and few others helping us rapidly and cost effectively iterate over ideas and efficiently transitioning them into production.

Quantconnect Cloud stands as a remarkable platform that, in my observation, has undergone significant evolution over the years. Personally, if a strategy aligns with the capabilities of Quantconnect, it remains my preferred choice. However, my current requires involves working with multiple external datasets that needs staging, and intensive computations on these dataset. While Quantconnect has introduced research notebooks, bigger machines and GPU support, my requirements were a bit more intricate and therefore I needed a way to combine my external systems with Quantconnect. Fortunately Quantconnect was built on open-source technologies and they have made the platform very flexible and feature rich that I was able to pull it off. And on top of that the Quantconnect support and community turned out to be huge help throughout the journey.

I also briefly explain 2 use cases that I explains the reason why I need an external system to do some heavy lifting.
### Alternative data use case (hypothetical):

![image](https://github.com/saeed349/quant_infra/assets/17119819/0e65f250-2854-4266-b8c1-4c892def8f0a)

I am using data from three distinct vendors to generate a signal for constructing a long-short portfolio in US Equities. [SafeGraph](https://app.snowflake.com/marketplace/listings/SafeGraph) contributes a sizable foot-traffic dataset, comprising multiple tables encompassing Points of Interest (POI), traffic, and reference tables. Similarly, [Similarweb](https://app.snowflake.com/marketplace/providers/GZT1ZA3NH7/Similarweb%20Ltd) provides data on web and app traffic, posing an equally challenging task and [S3 Short interest](https://app.snowflake.com/marketplace/listing/GZT1Z3CC2V/s3-partners-llc-s3-short-interest-and-securities-finance-data?originTab=provider&providerName=S3%20Partners%20LLC&profileGlobalName=GZT1Z3CC2V) dataset provides the short interest and bearish bets on stocks. Effectively handling these datasets necessitates the use of a framework such as PySpark/Snowpark and would involve intermediate staging and joins due to the substantial volume of data involved. In the above diagram I have also skipped any pricing or reference datasets that's used for combining these datasets. 

### Compute use case:
Say I have to compute an indicator/feature for every stock in the US cash equity universe of 5000 active common stocks. I am not referring to common technical indicators, but something where you have to use packages like pandas, Scipy, numpy and it’s a nightmare to implement in SQL or Pyspark and your only option is Python.  
* To give a few examples of such operations from literature
  * Implementing pattern matching algorithm in Andrew Lo's [paper](https://www.cis.upenn.edu/~mkearns/teaching/cis700/lo.pdf) where we have to run multiple kernel regression and pattern matching algorithm.
  * Running Fractional differentiation of time-series like in the book [Advances in Financial Machine Learning](https://www.amazon.in/Advances-Financial-Machine-Learning-Marcos/dp/1119482089) by Dr. Marcos López de Prado.
  * Running an Reinforcement Learning algorithm like [this](https://github.com/saeed349/Deep-Reinforcement-Learning-in-Trading).
While it's undoubtedly feasible to achieve faster results in languages like C++, I deliberately chose Python to simplify the process. Python offers a robust set of packages and higher-level libraries for implementing these functions efficiently. The challenge lies in scaling these operations to thousands of tickers, particularly when dealing with lower timeframes or tick data. To address this, Python-centric frameworks like PySpark, Snowpark, Dask, Ray, Modin, and Nvidia GPU acceleration come into play. However, given that our data is already stored in a warehouse, leveraging the provided technology is the optimal approach. Fortunately, UDFs, PandasUDFs, and UDTFs come to the rescue, available in both [Databricks](https://docs.databricks.com/en/udf/python-udtf.html) and [Snowflake](https://docs.snowflake.com/en/developer-guide/snowpark/python/creating-udtfs).

Writing these operations in Python also offers the substantial benefit of facilitating a seamless transition to other distributed computing frameworks, such as Modin, with minimal intervention in the future.

# High Level Architecture
![image](https://github.com/saeed349/quant_infra/assets/17119819/9c6f6010-6eeb-4de1-bd8a-30283deaaa79)

1. First, the data is retrieved from vendor APIs and stored in S3, later transferred to a Data Warehouse such as Databricks/Snowflake.
2. Subsequently, all business logic is executed within the warehouse using SQL, Pyspark/Snowflake. This encompasses various tasks, including but not limited to:
   - Trading universe selection.
   - Generating signals from alternative data.
   - Merging datasets (market and alternative datasets).
   - Creating features for downstream ML modeling.
3. ML research and modeling are conducted on bare EC2 machines or Lambda Lab machines with Lambda Stack as the package management layer. Logging, experiment tracking, and resource management are handled through Weights & Biases (hosted). The model is registered and served via Mlflow.
4. Backtesting is performed in QuantConnect Cloud for supported markets, while for unsupported markets and datasets, backtests are executed locally via QuantConnect Lean CLI.
5. Live strategies are executed on both the QuantConnect Cloud platform and Lean CLI based on the strategy, market, and resource requirements.
6. ETL, ELT, ML model training and inference, strategy deployment & management are all managed using a self-hosted Airflow on AWS EC2.
7. Data Warehouse to QuantConnect Cloud data transfer and AWS resource management are handled using AWS Lambda.
8. All logs, including live trading and backtesting logs, as well as order files from QuantConnect, are loaded, parsed, and visualized in AWS OpenSearch (analogous to ELK stack) with Filebeats as the shipper.
9. Plotly Dash is employed for visualization and charting in discretionary trading.
10. Slack serves as the reporting and alert platform. All Airflow DAG success statuses are reported here, and signal, trading, and risk/performance PDF reports are generated and distributed via Slack as well.
