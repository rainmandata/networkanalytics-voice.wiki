This document assumes you have already deployed a server, installed Postgres and that you have a working knowledge of Postgres.

Note: In the future, we will provide a docker image for easy deployment.

1. Download the files from the [main repo](https://github.com/rainmandata/networkanalytics-voice). 
2. Create a new database on your Postgres instance. Keep it simple. Call it "rain_man". We love our name in lights!
3. Install/execute all files with prefix "tbl" from the main branch onto your new database. These are your base tables for which all other objects depend. [Table Descriptions](https://github.com/rainmandata/networkanalytics-voice/wiki/Tables)
4. Load the data for the customer and carrier relationships. [Here](https://github.com/rainmandata/networkanalytics-voice/wiki/Data-Relationships)
1. Install/execute all files with prefix "vw" from the main branch onto your new database. These are views that join tables to create data sets. [View Descriptions](https://github.com/rainmandata/networkanalytics-voice/wiki/Views)
1. Install/execute all files with prefix "mv" from the main branch onto your new database. These are materialized views for larger record sets. [Materialized View Descriptions](https://github.com/rainmandata/networkanalytics-voice/wiki/Materialized-Views)
1. Install/execute all files with prefix "fn" from the main branch onto your new database. These are platform functions. Generally used to data set aggregation and statistic generation. [Materialized View Descriptions](https://github.com/rainmandata/networkanalytics-voice/wiki/Materialized-Views)
1. Build your carriers. [Steps](https://github.com/rainmandata/networkanalytics-voice/wiki/Build-a-Carrier)
1. Build your customers. [Steps](https://github.com/rainmandata/networkanalytics-voice/wiki/Build-a-Customer)
1. Feed your customer CDR and carrier CDR into our ingestion tables.
1. Schedule the [maintenance](https://github.com/rainmandata/networkanalytics-voice/wiki/Maintenance) jobs.