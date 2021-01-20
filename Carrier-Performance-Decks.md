"We have tons of capacity available on every code on our network any time of day!" - Said almost all carriers.<p>
If this were true, most carriers would be out of business. Having capacity laying around, doing nothing, wide open all the time would be expensive overhead. Carriers need their networks as full as possible as many hours of the day as possible.<p>
Most of the folks making the statement of never-ending capacity aren't being malicious. They probably are not the Network Engineers so they don't know that there are bottlenecks on their network. The great thing is that these bottlenecks are easy to detect and almost as easy to resolve. As Rain Man ingests carrier CDR, it create performance statistics for every code/prefix in the carriers deck and we maintain it over time. Identifying the bottlenecks is as simple as reporting on the performance of each prefix relative to the performance of the other prefixes in the carrier's deck. Prefixes with poor performance can be removed from the carrier's deck so you don't route calls to them that have a known history of not completing.<p>
**Prerequisites**<br>
Table: cdr_carrier - Ingest of carrier CDR as defined in the [data flow](https://github.com/rainmandata/networkanalytics-voice/wiki/Data-Flow).<br>
Table: decks_apply_carrier - Carrier trunk group must have a deck assigned to it.<br>
View: vw_current_tg_deck_carrier<br>
Table: deck_term_prefix_carrier - carrier trunk group needs its deck loaded.<br>
Function: fnanalyze_deck_perf_carrier()<p>
Sample Execution: select * from fnanalyze_deck_perf_carrier('123', '2021-01-01', '2021-12-31');
<p>
The process itself is simple.<br>
1. Execute the function for a given carrier trunk group and date range. We recommend 5 business days or more.<br>
2. Review the performance metrics returned and decide what prefixes to remove from the carrier deck.<br>
3. Pull the prefixes you decide are below acceptable performance levels and load the pruned deck into your routing engine.<br><br>
When your carrier sends you a fresh deck at some later date, load the entire deck into your routing. Their new pricing might allow them to perform differently per prefix which would make our prior analysis irrelevant. Let their new deck cook for a few days and run our Carrier Performance Deck report again.<p>
Quality carrier capacity is valuable. Let's make the best use of it we can.<p>
