Below is a description of each view in the platform.<p>
**vw_current_tg_deck_carrier** - This view will return the current deck assigned to each carrier trunk group. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_current_tg_deck_carrier.txt)<br>
**vw_current_tg_deck_customer** - This view will return the current deck assigned to each customer trunk group. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_current_tg_deck_customer.txt)<br>
### Aggregate Views
* 1-minute aggregates are ideally suited for NOC graphing and alarms.<br>
* Hourly aggregates are ideally suited for hourly graphing and trending throughout the day.<br>
* Daily aggregates are ideally suited for day by day graphing and long-term reporting.<br>

**vw_agg_customer_network_1min** - This view will return formatted rows of the customer-side, network-wide aggregate, broken down per minute. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_network_1min.txt)<br>
**vw_agg_customer_network_hourly** - This view will return formatted rows of the customer-side, network-wide aggregate, broken down per hour. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_network_hourly.txt)<br>
**vw_agg_customer_network_daily** - This view will return formatted rows of the customer-side, network-wide aggregate, broken down per day. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_network_daily.txt)<br>
**vw_agg_customer_tg_1min** - This view will return formatted rows for the customer-side trunk group aggregate, broken down per minute. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_tg_1min.txt) <br>
**vw_agg_customer_tg_hourly** - This view will return formatted rows for the customer-side trunk group aggregate, broken down per hour. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_tg_hourly.txt) <br>
**vw_agg_customer_tg_daily** - This view will return formatted rows for the customer-side trunk group aggregate, broken down per day. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_tg_daily.txt) <br>
**vw_agg_customer_tg_routingprefix_1min** - This view will return formatted rows for the customer-side trunk group / routing prefix aggregate, broken down per minute. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_tg_routingprefix_1min.txt) <br>
**vw_agg_customer_tg_routingprefix_hourly** - This view will return formatted rows for the customer-side trunk group aggregate / routing prefix, broken down per hour. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_tg_routingprefix_hourly.txt) <br>
**vw_agg_customer_tg_routingprefix_daily** - This view will return formatted rows for the customer-side trunk group aggregate / routing prefix, broken down per day. [View Schema](https://github.com/rainmandata/networkanalytics-voice/blob/main/vw_agg_customer_tg_routingprefix_daily.txt) <br>