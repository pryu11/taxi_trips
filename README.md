# taxi_trips
## Team Members
Paul Ryu, Nadeem Ahmedi, and Mamoune El Boukfaoui
## Problem Statement
We wanted to explore taxi trips from two major cities. The two datasets we are using are the Chicago Taxi trips and the New York Taxi trips. Each of these datasets are large, so we want to focus specifically on the time period between 2019-2023, which is COVID. During COVID taxi demand was significantly hit, so we wanted to see how the taxi demand recovered after. When doing anything related to tips, we should filter out cash tips as these might not be honestly logged. Only use card transactions when it comes to tips.
We had 4 main questions:
1. Since 2020 was the start of COVID, was the demand for taxis recovering towards the end of the period (2023), or did it remain significantly depressed for the entire time period.
2.  How did monthly recorded trip volumes change between 2020 and 2023 and how growth differed between different cities ?
3.  Were customers willing to pay the same tip % during the periods of lowest and highest demand for taxis, or did lessened demand lead to lower tips?
4.   How do trip distance and duration differ between cities on matching dates ?
## Data Sources
**Chicago Taxi Trips**
BigQuery Table: bigquery-public-data.chicago_taxi_trips.taxi_trips
BigQuery: https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=chicago_taxi_trips&t=taxi_trips&page=table
Original Source: https://data.cityofchicago.org/d/wrvz-psew
**New York Taxi Trips**
Big Query Tables: bigquery-public-data.new_york_taxi_trips.tlc_yellow_trips_2019 to tlc_yellow_trips_2023
Big Query: https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=new_york_taxi_trips&page=dataset
Original Source: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
## Data Description
Chicago Taxi Trips: Each row contains one taxi trip reported to the city of Chicago with start/end time, trip distance, trip duration, fare, tip, and payment type. The full table is around 77.29GB
Ny Taxi Trips: Each row is one taxi trip reported to the city of NY with pickup/dropoff time, trip distance, fare, tip, payment type. 2019-2023 tables are around 60GB.
## Schema
### Raw Data
**Chicago:** gs://dsai694-taxi-trips-bucket/raw/chicago/
| # | Column | Description | 
| --- | --- | --- |
| 0 | trip_start_timestamp | trip start time in YYYY-MM-DD UTC Timestamp | 
| 1 | trip_end_timestamp | trip end time in same format | 
| 2 | trip_miles | How far the trip was in miles | 
| 3 | trip_seconds | How long the trip took in s | 
| 4 | fare | Trip Fare (USD) | 
| 5 | tips | reported tip (USD) | 
| 6 | payment_type | Credit Card, Cash, etc. | 
**NYC:** gs://dsai694-taxi-trips-bucket/raw/nyc/
| # | Column | Description | 
| --- | --- | --- |
| 0 | pickup_datetime | Pickup time in  YYYY-MM-DD UTC Timestamp | 
| 1 | dropoff_datetime | Dropoff time in same format | 
| 2 | trip_distance | How far the trip was in miles | 
| 3 | fare_amount | Trip Fare (USD) | 
| 4 | tip_amount | reported tip (USD) | 
| 5 | payment_type | Code: 1 = credit card, 2 = cash, 3 = no charge, 4 = dispute | 
### Preprocessed data (same columns for both cities)
gs://dsai694-taxi-trips-bucket/processed/chicago/ and gs://dsai694-taxi-trips-bucket/processed/nyc/
| # | Column | Description | 
| --- | --- | --- |
| 0 | date | string YYYY-MM-DD, from start/pickup time | 
| 1 | fare | float of fare (USD) | 
| 2 | tip | float of tip (USD) | 
| 3 | payment_type | String of type name in Chicago and a code for NYC | 
| 4 | miles | float of trip distance (miles) | 
| 5 | minutes | float of trip time (minutes) | 
## Repo Structure
| Order | File | Description | 
| --- | --- | --- |
| 1 | 01_create_chicago_nyc_rdds.ipynb | creates processed files from the raw data in the bucket. Writes data back to bucket. | 
| 2 | 01_load_chicago_ny_rdds.ipynb | Q2: loads raw data as RDDs, counts trips per month, and joins the two cities on month with join(). |
| 3 | 02_q3_q4_daily_rdds.ipynb | Q3/Q4: loads raw data as RDDs, aggregates per day, joins both cities on date, and saves the result with saveAsTextFile(). |
| - | README.md | description of project | 
| - | requirements.txt | Python packages used | 
To run, first run set_gcp_credentials.ipynb. Then open notebook in Databricks and run from a cluster (not serverless)
