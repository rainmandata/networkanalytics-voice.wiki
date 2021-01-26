So a year ago you signed up with a new carrier, they provisioned service for you and provided 5 trunks/IPs to signal to. You checked the trunk group stats during interop. Overall everything looked fine. You slip them into production and off you go!<p>
But guess what, either you or possibly them, fat-fingered the configuration on 1 of those trunks and it is performing horribly compared to the rest but no one noticed because most people look at trunk group performance statistics, not trunk statistics relative to the trunk group. This happens far more often than one would think and often these misconfigurations go on for months before anyone notices.<p>
Our Carrier Trunk Performance report measure the performance of each trunk in a trunk group and then compares it to the overall trunk group performance and identifies trunks that are performing materially different than the others in the trunk group.<p>
When you run our Carrier Trunk Performance report will return the performance of all trunks with statistics relative to their trunk group and on over/under to easily identify trunks that are not performing up to snuff.<p>
**Prerequisites**<br>
Table: cdr_carrier - Ingest carrier CDR as defined in the [data flow](https://github.com/rainmandata/networkanalytics-voice/wiki/Data-Flow).<br>
Table: agg_carrier_signalip_daily<br>
Table: trunk_groups_carrier<br>
Function: fnanalyze_trunk_perf_carrier()<p>
Sample Execution: select * from fnanalyze_trunk_perf_carrier('2021-01-01 13:00:00', '2021-01-01 22:00:00');