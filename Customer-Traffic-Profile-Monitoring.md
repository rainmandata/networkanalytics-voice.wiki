As Rain Man ingests CDR it aggregates data to produce statistics about customer traffic profiles and performance. When you create a customer trunk group in the trunk_groups_customer table, you can define specific profile targets. These include<p>
* ASR
* ACD
* SDR/SDP
* 404%
* 487%
<p>
These statistics are calculated during the CDR ingestion process so they are as up to date as the CDR you feed into Rain Man. When you execute the fnanalyze_traffic_profile_customer() function, it will return a data set that has the target value, actual value and variance for each of these statistics for for every customer trunk group. This data set is suitable for long-term reporting, NOC dashboards for current day as well as alarming on behavior outside of expectations.<p>
Sample Execution (Long-term Report): select * from fnanalyze_traffic_profile_customer('2021-01-01', '2021-12-31');<br>
Sample Execution (NOC Current Day): select * from fnanalyze_traffic_profile_customer('2021-01-01', '2021-01-01 23:59:59');<br>