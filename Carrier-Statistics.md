This page describes the various carrier statistics and what levels they are broken down at.<p>
**Network-wide** - These statistics are primarily used for network-wide dashboards and reporting. They are available in per-minute, hourly and daily breakdowns. [Additional Explanation](https://github.com/rainmandata/networkanalytics-voice/wiki/Network-Statistics)<p>
Base Tables: agg_carrier_network_1min / _hourly / _daily<br>
Related Views: vw_agg_carrier_network_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* NER (Network Efficiency Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio/Percentage)
* Cost
* 404%
* 486%
* 487%
* All other SIP codes (agg_carrier_network_sipcode_1min / _hourly / _daily)
* LCR Depth
<p>

**Per Carrier Trunk Group** - These statistics are primarily used to report on carrier trunk group performance. They are available in per-minute, hourly and daily breakdowns<p>
Base Tables: agg_carrier_tg_1min / _hourly / _daily<br>
Related Views: vw_agg_carrier_tg_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Cost
* 404%
* 486%
* 487%
* All other SIP codes
* LCR Depth
* Capacity Limitation
* Ring Time

**Per Carrier/Customer Trunk Group** - These statistics are primarily used to report on carrier to customer trunk group performance. Meaning, how well a carrier trunk group is performing with a particular customer trunk group's traffic. They are available in per-minute, hourly and daily breakdowns<p>
Base Tables: agg_carrier_customer_tg_1min / _hourly / _daily<br>
Related Views: vw_agg_carrier_customer_tg_1min / _hourly / _daily<br>
* Carrier Trunk Group
* Customer Trunk Group
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Cost
* 404%
* 486%
* 487%
* All other SIP codes
* LCR Depth
* Capacity Limitation
* Ring Time

**Carrier Signal IP** - These statistics break down performance by carrier signal IP and are used to detect configuration mismatches or abnormal carrier behavior. They are available in per-minute, hourly and daily breakdowns.<p>
Base Tables: agg_carrier_signalip_1min / _hourly / _daily<br>
Related Views: vw_agg_carrier_signalip_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio/Percentage)

**Carrier Media IP** - These statistics break down performance by carrier media IP and are used to detect FAS, media blocking and other abnormal carrier behavior. They are available in per-minute, hourly and daily breakdowns.<p>
Base Tables: agg_carrier_mediaip_1min / _hourly / _daily<br>
Related Views: vw_agg_carrier_mediaip_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio/Percentage)
**Per Customer Trunk Group / Routing Prefix**<br>
This aggregate helps us diagnose the performance of each routing prefix so we can customize the carrier's deck for optimal completion and make the most use of the capacity allocated to you.<p>
Base Tables: agg_carrier_tg_routingprefix_1min / _hourly / _daily<br>
Related Views: vw_agg_carrier_tg_routingprefix_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* LCR Depth
<p>