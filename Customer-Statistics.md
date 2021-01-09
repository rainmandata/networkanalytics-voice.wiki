This page describes the various customer statistics and what levels they are broken down at.<p>
**Network-wide** - These statistics are primarily used for network-wide dashboards and reporting. They are available in per-minute, hourly and daily breakdowns. [Additional Explanation](https://github.com/rainmandata/networkanalytics-voice/wiki/Network-Statistics)<p>
Base Tables: agg_customer_network_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_network_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* ANI Cardinality Ratio
* DNIS Cardinality Ratio
* Ringless VoiceMail Ratio
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio/Percentage)
* Revenue
* Cost
* Profit
* 404%
* 486%
* 487%
* All other SIP codes (agg_customer_network_sipcode_1min / _hourly / _daily)
* LCR Depth
<p>

**Per Customer Trunk Group** - These statistics are primarily used to report on customer trunk group performance. They are available in per-minute, hourly and daily breakdowns<p>
Base Tables: agg_customer_tg_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_tg_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* ANI Cardinality Ratio
* DNIS Cardinality Ratio
* Ringless VoiceMail Ratio
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* Cost
* Profit
* 404%
* 486%
* 487%
* All other SIP codes
* LCR Depth
* Capacity Limitation
* Ring Time
<p>

**Per Customer Trunk Group / Routing Prefix**<br>
This aggregate helps us diagnose the performance of each routing prefix so we can customize the customer's deck for optimal completion.<p>
Base Tables: agg_customer_tg_routingprefix_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_tg_routingprefix_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* LCR Depth
<p>

**Per Customer Signal IP**<br>
These statistics are primarily used to detect misconfigurations on customer's signaling equipment. They are available in per-minute, hourly and daily breakdowns<p>
Base Tables: agg_customer_signalip_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_signalip_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* ANI Cardinality Ratio
* DNIS Cardinality Ratio
* Ringless VoiceMail Ratio
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* Cost
* Profit
* 404%
* 486%
* 487%
* All other SIP codes
* LCR Depth
<p>

**Per Customer Media IP** - These statistics are primarily used to identify varying behaviors in a customer's media IP range provided they are not anchoring media. It can be particularly useful when a customer a mixing different traffic types onto your route. They are available in per-minute, hourly and daily breakdowns<p>
Base Tables: agg_customer_mediaip_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_mediaip_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* ANI Cardinality Ratio
* DNIS Cardinality Ratio
* Ringless VoiceMail Ratio
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* Cost
* Profit
* 404%
* 486%
* 487%
* All other SIP codes
* LCR Depth
<p>

**Per SwitchID (your ingress signal device)**<br>
Base Tables: agg_customer_switchid_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_switchid_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* Cost
* Profit
* 404%
* 486%
* 487%
* All other SIP codes
<p>

**Per ANI**<br>
Base Tables: agg_customer_ani_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_ani_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* 404% (Determine if 404 filtering required)
* 486% (Determine if ANI is being carrier-blocked)
* 487%
* LCR Depth
<p>

**Per DNIS LATA**<br>
If your CDR do not contain the LATA field then it can be mapped in via the [LERG](https://github.com/rainmandata/networkanalytics-voice/wiki/LERG) dataset.<br>
Base Tables: agg_customer_dnislata_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_dnislata_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* Cost
* Profit
<p>

**Per Destination State/Province**<br>
If your CDR do not contain the State/Province field then it can be mapped in via the [LERG](https://github.com/rainmandata/networkanalytics-voice/wiki/LERG) dataset.<br>
Base Tables: agg_customer_dnisstate_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_dnisstate_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* Cost
* Profit
<p>

**Per Destination OCN**<br>
If your CDR do not contain the OCN field then it can be mapped in via the [LERG](https://github.com/rainmandata/networkanalytics-voice/wiki/LERG) dataset.<br>
Base Tables: agg_customer_dnisocn_1min / _hourly / _daily<br>
Related Views: vw_agg_customer_dnisocn_1min / _hourly / _daily<br>
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* Cost
* Profit
<p>

**Per Destination CLLI (Silly)**<br>
If your CDR do not contain the CLLI field then it can be mapped in via the [LERG](https://github.com/rainmandata/networkanalytics-voice/wiki/LERG) dataset.
* Attempts
* Completions
* ASR (Answer Seizure Ratio)
* Raw Duration
* Billed Duration
* ACD/ALOC (Average Call Duration)
* SDR (Short Duration Ratio)
* Revenue
* Cost
* Profit
<p>