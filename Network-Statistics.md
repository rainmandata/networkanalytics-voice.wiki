Network-level statistics provide an overall network-wide view of how your network is behaving from both the customer and carrier perspectives.<p>A very common question we get is "Why would customer network stats be different from carrier network stats?". Easy, say 1,000 customer attempts came in but it took on average 2 carrier attempts to complete each call then the customer-side statistics will display the 1,000 customer attempts while the carrier-side statistics will show the 2,000 carrier attempts.<p>
Network-level statistics are primarily used for high-level reporting and NOC dashboards. They are available in daily, hourly and per-minute breakdowns.<p>
Statistics returned include <br>
* Attempts
* Completions
* ASR
* ANI/DNIS Cardinality
* ACD/ALOC
* Raw/Billed Durations
* SDP/SDR (Short Duration Ratio/Percentage)
* Revenue / Cost / Profit
* LCR Depth
* SIP Code Breakdown
<p>
Prerequisites<br>
Tables:<br>
agg_customer_network_1min<br>
agg_customer_network_hourly<br>
agg_customer_network_daily<br>
agg_customer_network_sipcode_1min<br>
agg_customer_network_sipcode_hourly<br>
agg_customer_network_sipcode_daily<br>
<p>
Views - These provide additional derivative fields from the base tables.<br>
vw_agg_customer_network_1min<br>
vw_agg_customer_network_hourly<br>
vw_agg_customer_network_daily<br>
