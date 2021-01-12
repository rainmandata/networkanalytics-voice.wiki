* DISCLAIMER: Use at your own risk.<p>
* We've all been there. Someone out-smarted us, or one of our customers, and jacked up for some bucks. Potentially many bucks. If you're reading this page then you're in Telecom and if you're in Telecom then someone is trying to get into your network pretty regularly. Fraud is almost unavoidable so catching it as soon as possible is the key to limiting potential damage to your or your customers. <p>
* There are limitless ways someone might gain access to your or your customer's networks. Regardless of their attack method, they pretty much all result in unusually high spend. This makes it pretty easy to detect and stop.<p>
* With this in mind, the detection method is pretty-straight-forward. Rain Man is aware of typical customer spend on any given day of the week. Each day of the week having different patterns (weekdays vs. weekends), it analyzes what is considered normal for a specific day of week and then compares it to current day of week to detect abnormalities from baseline. You can then use this information to determine if you need to intervene or not.<p>
**Report Logic**
* Determine current day of week.
* Determine typical spend for each customer trunk group for current day of week.
* Determine over/under, in percentage, of typical spend vs. actual.
<p>
In the output you can check the over/under and determine what to do. For example, being over by 10% is typically nothing to worry about but a customer that is 30% over could be. When fraudulent activity hits your network, it hits hard and fast. We recommend querying the report throughout the day and taking action when spend spikes.<p>
Prerequisites<br>
* Customer CDR feeding into cdr_customer with revenue/spend.<br>
* At least 7 days if traffic per customer trunk group. (Used to establish baseline)<br>
* View: vw_daily_spend_customer_tg<br>
* View: vw_spend_dayofweek_customer_tg<br>
* View: vw_agg_customer_tg_today<br>
* View: vw_potential_fraud_customer_tg_today
<p>
Sample Execution: select * from vw_potential_fraud_customer_tg_today;<p>
The data set return will include the <br>
Customer Trunk Group ID<br>
Trunk Group Name<br>
Attempts Today<br>
Typical Spend for this day of the week<br>
Today's Spend<br>
Over/Under % - Positive value = % over normal spend. Negative value = % under normal spend.<br>
