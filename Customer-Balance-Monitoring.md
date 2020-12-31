Rain Man is not a billing system but since it does ingest your network's CDR in near-real time it has the ability to calculate a customer's running balance provided it is aware of financial transactions (payments, credits, adjustments, etc) that influence a customer's balance.<p>
The formula it uses is pretty straight-forward. sum(transactions) - sum(usage_in_rainman) = running_balance<p>
transactions table - used to store financial transactions from external systems. Positive amounts are for credit transactions like payments whereas negative amounts are for debit transactions like fees.<p>
**Table - transactions**<br>
Fields<br>
customer_id - Foreign key to customers table.<br>
tg_id - Optional. Used to associated a transaction to a specific customer trunk group.<br>
tran_date - Date of the recorded transaction.<br>
tran_amount - Amount of the transaction. Payments = positive value. Fees = negative value.<br>
period_start - Timestamp. Optional. Start of the period the transaction applies to.<br>
period_end - Timestamp. Optional. End of the period the transaction applies to.<br>
tran_ref - Text value used to reference system the transaction originating from. e.g your payment processor or billing system.<br>
tran_desc - Text description of the transaction.<br>
id - System-generated record ID.<p>
**View - vw_balances_customer**<br>
This view will return 3 fields for each customer.<br>
tran_summ - Summarized value of the records in the transactions table.<br>
usage - Summarized value of the customer's usage records in Rain Man.<br>
running_balance - tran_summ minus usage. A positive value indicates a credit balance. A negative value indicates a debit (owing) balance.<p>

**Prerequisites**<br>
1. Rows in trunk_groups_customer must have customer_id assigned so we can associate the CDR usage to a customer.<br>
1. Table - transactions_customer<br>
1. View - vw_transaction_summary_customer<br>
1. View - vw_usage_summary_customer<br>
1. View - vw_balances_customer<br>