Have you ever looked at your carrier stats mid-morning and all looked good but then looked at them mid-afternoon and one or more of your carriers performance had nose-dived? This is not uncommon in a high-CPS environment.<p>
There are a couple of main reasons why you might see this.<br>
1. You're sending more ports or CPS than the carrier has allocated you therefore when the day heats their network starts to block the excess.<br>
2. They don't have nearly as much back-end capacity as they need so during the day you wind up in an over-subscription situation.<p>
This is easily detectable in our Performance vs. Capacity report. It calculates your carrier's performance relative to the capacity you're using. e.g at 10:00 AM when you're using 100 CPS the performance is fine but at 1:00 PM when you're sending 1,000 CPS, performance falls to the floor.<p>
When you run the report you choose the carrier trunk group and a period (to the second) to report on. We will return date/time, CPS and ASR per second. Plotted on a graph what you generally see is that as the day goes on, CPS increases and ASR goes down. Using this data you can contact your carrier and show them both the times of day the problem occurs and what CPS threshold triggers degraded performance. They should be able to take this information and resolve the issue.<p>
**Prerequisites**<br>
Table: cdr_carrier - Ingest carrier CDR as defined in the [data flow](https://github.com/rainmandata/networkanalytics-voice/wiki/Data-Flow).<br>
Table: agg_carrier_tg_1sec - This is populated when cdr_carrier is processed.<br>
Function: fnanalyze_capacity_perf_carrier()<p>
Sample Execution: select * from fnanalyze_capacity_perf_carrier('123', '2021-01-01 10:00:00', '2021-01-01 17:00:00');
<p>