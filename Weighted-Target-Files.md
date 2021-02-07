Weighted target files are pretty handy when you're shopping around for new carriers. Weighted target files use historical CDR to produce a report that identifies minutes and rates for every destination you call over a given time period.<p>
The output will contain the following fields<p>
Code/Prefix<br>
Attempts<br>
Completions<br>
Minutes<br>
Total Spent<br>
Lowest Connected Rate<br>
Average Connected Rate<p>
**Prerequisites**<br>
Table: cdr_carrier - Ingest carrier CDR as defined in the [data flow](https://github.com/rainmandata/networkanalytics-voice/wiki/Data-Flow).<br>
Table: agg_carrier_tg_routingprefix_daily - This is populated when cdr_carrier is processed.<br>
Function: fnweighted_targets()<p>
Sample Execution: select * from fnweighted_targets('2021-01-01', '2021-01-31 23:59:59');

