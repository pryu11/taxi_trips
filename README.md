# taxi_trips
## Team Members
Haesang Ryu, Nadeem Ahmedi, and Mamoune El Boukfaoui
## Problem Statement
We wanted to explore taxi trips from two major cities. The two datasets we are using are the Chicago Taxi trips and the New York Taxi trips. Each of these datasets are large, so we want to focus specifically on the time period between 2019-01 and 2022-11, which is COVID. During COVID taxi demand was significantly hit, so we wanted to see how the taxi demand recovered after. When doing anything related to tips, we should filter out cash tips as these might not be honestly logged. Only use card transactions when it comes to tips.
We had 4 main questions:
1. Since 2020 was the start of COVID, was the demand for taxis recovering towards the end of the period (2022-11), or did it remain significantly depressed for the entire time period.
2.  How did monthly recorded trip volumes change between 2019 and 2022 and how growth differed between different cities ?
3.  Were customers willing to pay the same tip % during the periods of lowest and highest demand for taxis, or did lessened demand lead to lower tips?
4.   How do trip distance and duration differ between cities on matching dates ?
## Data Sources
**1) Chicago Taxi Trips** ->
Chicago Data Portal (API: https://data.cityofchicago.org/resource/wrvz-psew.csv), downloaded on daily basis and uploaded to our GCS bucket.
- BigQuery Table: bigquery-public-data.chicago_taxi_trips.taxi_trips (we decided not to use it due to its incomplete data after 2019-09). BigQuery: https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=chicago_taxi_trips&t=taxi_trips&page=table Original Source: https://data.cityofchicago.org/d/wrvz-psew

**2) New York Taxi Trips** ->
Big Query Tables: bigquery-public-data.new_york_taxi_trips.tlc_yellow_trips_2019 to tlc_yellow_trips_2023 (no data after 2022-11, so the analysis period ends at 2022-11)
Big Query: https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=new_york_taxi_trips&page=dataset
Original Source: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
## Data Description
Chicago Taxi Trips: Each row contains one taxi trip reported to the city of Chicago with start/end time, trip distance, trip duration, fare, tip, and payment type. The full table is around 77.29GB. We use the Chicago Data Portal download for 2019-01 to 2022-11 (1,430 daily files).
Ny Taxi Trips: Each row is one taxi trip reported to the city of NY with pickup/dropoff time, trip distance, fare, tip, payment type. 2019-2023 tables are around 60GB. About 176M cleaned trips fall in 2019-01 to 2022-11.
## Schema
### Raw Data
**Chicago:** gs://dsai694-taxi-trips-bucket/raw/chicago_portal/YYYY-MM/YYYY-MM-DD.csv
| # | Column | Description | 
| --- | --- | --- |
| 0 | trip_id | trip identifier | 
| 1 | trip_start_timestamp | trip start time in YYYY-MM-DD HH:MM:SS UTC | 
| 2 | trip_end_timestamp | trip end time in same format | 
| 3 | trip_miles | How far the trip was in miles | 
| 4 | trip_seconds | How long the trip took in s | 
| 5 | fare | Trip Fare (USD) | 
| 6 | tips | reported tip (USD) | 
| 7 | payment_type | Credit Card, Cash, etc. | 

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
gs://dsai694-taxi-trips-bucket/processed/chicago_portal/ and gs://dsai694-taxi-trips-bucket/processed/nyc/
| # | Column | Description | 
| --- | --- | --- |
| 0 | date | string YYYY-MM-DD, from start/pickup time | 
| 1 | fare | float of fare (USD) | 
| 2 | tip | float of tip (USD) | 
| 3 | payment_type | String of type name in Chicago and a code for NYC | 
| 4 | miles | float of trip distance (miles) | 
| 5 | minutes | float of trip time (minutes) | 

### NYC daily aggregate
gs://dsai694-taxi-trips-bucket/processed/nyc_daily_agg/ (one row per date, 1,430 rows)
| # | Column | Description | 
| --- | --- | --- |
| 0 | date | string YYYY-MM-DD | 
| 1 | trip_count | number of trips that day | 
| 2 | avg_fare | average fare (USD) | 
| 3 | avg_tip | average tip (USD) | 
| 4 | avg_tip_pct | average tip as % of fare| 
| 5 | avg_miles | average trip distance (miles) | 
| 6 | avg_minutes | average trip time (minutes) |
## Repo Structure
| Order | File | Description | 
| --- | --- | --- |
| 1 | 01_create_nyc_rdds.ipynb | creates processed NYC files from the raw data in the bucket (processed/nyc). Writes data back to bucket. | 
| 2 | 02_create_chicago_portal_rdds.ipynb | cleans the raw Chicago portal files (raw/chicago_portal) and writes processed/chicago_portal. |
| 3 | 03_join_schema.ipynb | optional validation: joins both cities by date and checks the number of days are matching. |
| 4 | 04_nyc_daily_agg.ipynb | reduces cleaned NYC trips to one row per date (processed/nyc_daily_agg). |
| 5 | 05_q1_covid_demand_recovery.ipynb | Q1: monthly trips per city as % of the same month in 2019. |
| 6 | 06_q2_monthly_trips_growth.ipynb | Q2: monthly trip counts and month-over-month growth for both cities. |
| 7 | 07_q3_tip_pct_vs_demand.ipynb | Q3: daily demand index vs. card tip %, joined on date. |
| 8 | 08_q4_distance_duration.ipynb | Q4: average distance, duration and speed on matching dates, plus distributions. |
| - | README.md | description of project | 
| - | requirements.txt | Python packages used | 

To run, first run set_gcp_credentials.ipynb. Then open notebooks in Databricks in the order above and run from a dedicated cluster (Taxi trips Cluster 1).
