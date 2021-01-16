### System Config Tables
**data_retention_setup** - This table stores the data retention setup for each data set.<br>
### LERG Tables
**lerg6** - Used to append LERG data if not available in the CDR.

### Carrier Tables
**carriers** - This table holds base carrier information. 1 row per carrier. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_carriers.txt)<br>
**trunk_groups_carrier** - This table holds the base information for each trunk group on a carrier. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_trunk_groups_carrier.txt)<br>
**trunks_carrier** - This table holds base information for each trunk assigned to a carrier trunk group. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_trunks_carrier.txt)<br>
**decks_carrier** - This table holds the deck header information for customers. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_decks_carrier.txt)<br>
**deck_term_prefix_carrier** - This table holds the carrier deck entries. It is only required if using Rain Man for rating or [LCR Instructions](https://github.com/rainmandata/networkanalytics-voice/wiki/LCR-Routing-Module). [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_deck_term_prefix_carrier.txt)<br>
**decks_apply_carrier** - This table is used to control what date various decks get applied to carrier trunk groups. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_decks_apply_carrier.txt)<br>

### Customer Tables
**customers** - This table holds base information for each customer. 1 row per customer. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_customers.txt)<br>
**trunk_groups_customer** - This table hold base information for each customer trunk group. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_trunk_groups_customer.txt)<br>
**trunks_customer** - This table holds base information for each trunk assigned to a customer trunk group. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_trunks_customer.txt)
**signal_ips_customer** - This table hold base information for each customer signal IP. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_signal_ips_customer.txt)<br>
**decks_customer** - This table holds the deck header information for customers. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_decks_customer.txt)<br>
**deck_term_prefix_customer** - This table holds the customer deck entries. It is only required if using Rain Man for rating or dipping customer rates during routing. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_deck_term_prefix_customer.txt)<br>
**decks_apply_customer** - This table is used to control what date various decks get applied to customer trunk groups. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_decks_apply_customer.txt)<br>
**tg_routing** - This table stores 1 row for each carrier trunk group in route for a customer trunk group. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_tg_routing.txt)<br>
**transactions_customer** - This table stores external financial transactions. It is used in the [Customer Balance Monitoring module](https://github.com/rainmandata/networkanalytics-voice/wiki/Customer-Balance-Monitoring-Module).<br>

### CDR Tables
**cdr_customer** - This table is used to bulk ingest customer CDR into the platform. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_cdr_customer.txt)<br>
**cdr_carrier** - This table is used to bulk ingest carrier CDR into the platform. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_cdr_carrier.txt)<br>
### Customer Aggregate Tables<br>
Aggregate tables are used to store detailed records as summary aggregates. See [Data Retention](https://github.com/rainmandata/networkanalytics-voice/wiki/Data-Retention) for more details on the flow of data in Rain Man.<p>
* 1-minute aggregates are ideally suited for NOC graphing and alarms.<br>
* Hourly aggregates are ideally suited for hourly graphing and trending throughout the day.<br>
* Daily aggregates are ideally suited for day by day graphing and long-term reporting.<p>
BatchIDs are left intact for minute, hourly and daily aggregates in the event CDR reprocessing is required. Reprocessing the same CDR batch will clean out the tainted data.<br>
All aggregate data sets have related [views](https://github.com/rainmandata/networkanalytics-voice/wiki/Views) that produce additional fields derived by aggregate counts. We recommend using the views instead of directly accessing aggregate tables.<p>
**agg_customer_batch** - This table stores aggregated values for each customer CDR batch processed. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_batch.txt)<br>
**agg_customer_network_1min** - This table stores aggregated values of customer-side CDR, network-wide, broken down per minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_network_1min.txt)<br>
**agg_customer_network_hourly** - This table stores aggregated values of customer-side CDR, network-wide, broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_network_hourly.txt)<br>
**agg_customer_network_daily** - This table stores aggregated values of customer-side CDR, network-wide, broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_network_daily.txt)<br>
**agg_customer_network_sipcode_1min** - This table stores aggregated counts of customer-side, network-wide SIP codes, broken down per minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_network_sipcode_1min.txt)<br>
**agg_customer_network_sipcode_hourly** - This table stores aggregated counts of customer-side, network-wide SIP codes, broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_network_sipcode_hourly.txt)<br>
**agg_customer_network_sipcode_daily** - This table stores aggregated counts of customer-side, network-wide SIP codes, broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_network_sipcode_daily.txt)<br>
**agg_customer_tg_1min** - This table stores aggregated values for customer trunk groups broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_tg_1min.txt)<br>
**agg_customer_tg_hourly** - This table stores aggregated values for customer trunk groups broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_tg_hourly.txt)<br>
**agg_customer_tg_daily** - This table stores aggregated values for customer trunk groups broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_tg_daily.txt)<br>
**agg_customer_tg_routingprefix_1min** - This table stores aggregated values for customer trunk groups / routing prefix broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_tg_routingprefix_1min.txt)<br>
**agg_customer_tg_routingprefix_hourly** - This table stores aggregated values for customer trunk groups / routing prefix broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_tg_routingprefix_hourly.txt)<br>
**agg_customer_tg_routingprefix_daily** - This table stores aggregated values for customer trunk groups / routing prefix broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_tg_daily.txt)<br>
**agg_customer_signalip_1min** - This table stores aggregated values for customer signaling IPs broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_signalip_1min.txt)<br>
**agg_customer_signalip_hourly** - This table stores aggregated values for customer signaling IPs broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_signalip_hourly.txt)<br>
**agg_customer_signalip_daily** - This table stores aggregated values for customer signaling IPs broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_signalip_daily.txt)<br>
**agg_customer_mediaip_1min** - This table stores aggregated values for customer media IPs broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_mediaip_1min.txt)<br>
**agg_customer_mediaip_hourly** - This table stores aggregated values for customer media IPs broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_mediaip_hourly.txt)<br>
**agg_customer_mediaip_daily** - This table stores aggregated values for customer media IPs broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_mediaip_daily.txt)<br>
**agg_customer_switchid_1min** - This table stores aggregated values for your ingress switches broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_switchid_1min.txt)<br>
**agg_customer_switchid_hourly** - This table stores aggregated values for ingress switches broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_switchid_hourly.txt)<br>
**agg_customer_switchid_daily** - This table stores aggregated values for ingress switches broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_switchid_daily.txt)<br>
**agg_customer_ani_1min** - This table stores aggregated values per ANI broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_ani_1min.txt)<br>
**agg_customer_ani_hourly** - This table stores aggregated values per ANI broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_ani_hourly.txt)<br>
**agg_customer_ani_daily** - This table stores aggregated values per ANI broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_ani_daily.txt)<br>
**agg_customer_dnislata_1min** - This table stores aggregated values per DNIS LATA broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnislata_1min.txt)<br>
**agg_customer_dnislata_hourly** - This table stores aggregated values per DNIS LATA broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnislata_hourly.txt)<br>
**agg_customer_dnislata_daily** - This table stores aggregated values per DNIS LATA broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnislata_daily.txt)<br>
**agg_customer_dnisocn_1min** - This table stores aggregated values per DNIS OCN broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnisocn_1min.txt)<br>
**agg_customer_dnisocn_hourly** - This table stores aggregated values per DNIS OCN broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnisocn_hourly.txt)<br>
**agg_customer_dnisocn_daily** - This table stores aggregated values per DNIS OCN broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnisocn_daily.txt)<br>
**agg_customer_dnisstate_1min** - This table stores aggregated values per DNIS State broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnisstate_1min.txt)<br>
**agg_customer_dnisstate_hourly** - This table stores aggregated values per DNIS State broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnisstate_hourly.txt)<br>
**agg_customer_dnisstate_daily** - This table stores aggregated values per DNIS State broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_customer_dnisstate_daily.txt)<br>
### Carrier Aggregate Tables<br>
**agg_carrier_network_1min** - This table stores aggregated values of carrier-side CDR, network-wide, broken down per minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_network_1min.txt)<br>
**agg_carrier_network_hourly** - This table stores aggregated values of carrier-side CDR, network-wide, broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_network_hourly.txt)<br>
**agg_carrier_network_daily** - This table stores aggregated values of carrier-side CDR, network-wide, broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_network_daily.txt)<br>
**agg_carrier_network_sipcode_1min** - This table stores aggregated counts of carrier-side, network-wide SIP codes, broken down per minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_network_sipcode_1min.txt)<br>
**agg_carrier_network_sipcode_hourly** - This table stores aggregated counts of carrier-side, network-wide SIP codes, broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_network_sipcode_hourly.txt)<br>
**agg_carrier_network_sipcode_daily** - This table stores aggregated counts of carrier-side, network-wide SIP codes, broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_network_sipcode_daily.txt)<br>
**agg_carrier_tg_1min** - This table stores aggregated values for carrier trunk groups broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_tg_1min.txt)<br>
**agg_carrier_tg_hourly** - This table stores aggregated values for carrier trunk groups broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_tg_hourly.txt)<br>
**agg_carrier_tg_daily** - This table stores aggregated values for carrier trunk groups broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_tg_daily.txt)<br>
**agg_carrier_customer_tg_1min** - This table stores aggregated values for carrier vs. customer trunk groups broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_customer_tg_1min.txt)<br>
**agg_carrier_customer_tg_hourly** - This table stores aggregated values for carrier vs. customer trunk groups broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_customer_tg_hourly.txt)<br>
**agg_carrier_customer_tg_daily** - This table stores aggregated values for carrier vs. customer trunk groups broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_customer_tg_daily.txt)<br>
**agg_carrier_mediaip_1min** - This table stores aggregated values for carrier media IPs broken down by minute. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_mediaip_1min.txt)<br>
**agg_carrier_mediaip_hourly** - This table stores aggregated values for carrier media IPs broken down by hour. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_mediaip_hourly.txt)<br>
**agg_carrier_mediaip_daily** - This table stores aggregated values for carrier media IPs broken down by day. [Table Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/tbl_agg_carrier_mediaip_daily.txt)<br>