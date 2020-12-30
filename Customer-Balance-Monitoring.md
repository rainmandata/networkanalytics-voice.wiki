Rain Man is not a billing system but since it does ingest your network's CDR in near-real time it has the ability to calculate a customer's running balance provided it is aware of financial transactions (payments, credits, adjustments, etc) that influence balance.<p>
The formula it uses is pretty straight-forward. running_balance = sum(transactions) - usage_in_rainman<p>
transactions table - used to store financial transactions. Positive amounts are for credit transactions like payments whereas negative amounts are for debit amount like fees.<p>
Fields<br>
customer_id - Foreign key to customers table.<br>
tran_date - Date of the recorded transaction.<br>
tran_amount - Amount of the transaction. Payments = positive value. Fees = negative value.<br>
tran_ref - Text value used to reference system the transaction originating from. e.g your payment processor or billing system.<br>
tran_desc - Text description of the transaction.<br>
id - System-generated record ID.<p>
