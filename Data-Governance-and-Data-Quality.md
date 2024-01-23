# Data Catalogue
In the early phase documenting each external dataset in a shareable Excel file is a good start, noting its usage and storage location. As user engagement with the data increases, the catalog evolves to incorporate new features. One such feature involves updating catalog values based on live tables. In a fund, datasets with similar purposes may originate from different vendors. When new Portfolio Managers (PMs) or Quants join, understanding what others are using becomes a priority. Therefore, measuring access and usage of these datasets is crucial as the firm expands.

# Data Lineage
Databricks provides comprehensive support through the Unity Catalogue and Delta Live Tables, facilitating automatic lineage creation. When constructing pipelines with DBT, lineage information can be obtained, and with Python's recent support, it can decode Pyspark lineage as well. While Airflow offers commendable lineage options, using all the connectors in Airflow to design Directed Acyclic Graphs (DAGs) becomes a challenge, as opposed to its current role primarily as a scheduler in our case.

# Data Quality
In this project I ensure Data Quality by having a few key systems like the following in place.
* Checking for any anomalies and failures of tests at the end of each DAG runs. If any data quality tests failed pertaining to that DAG, then a Slack Alert is send.
* DAG failures are also alerted on Slack.
* Daily Data Quality report generated using PyFPDF that shows the latest timestamps and number of rows of data added, null point etc... for the pricing datasets and indicator pipelines. 