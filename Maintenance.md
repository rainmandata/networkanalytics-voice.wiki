The following database maintenance operations should be performed. Some of these jobs have dependencies on each other so we recommend executing them in the order specified here.

### Daily
REFRESH MATERIALIZED VIEW mv_redis_deck_term_prefix_customer; --Use this command to refresh customer rates daily (overnight). The view will be empty during the refresh.<br>
OR <br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_redis_deck_term_prefix_customer; --Use this command to refresh customer rates daily (overnight). The view will not be empty during the refresh but it will take longer to run than the option above.<p>
REFRESH MATERIALIZED VIEW mv_tg_rates_customer; --Use this command to refresh customer rates daily (overnight). The view will be empty during the refresh.<br>
OR<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_tg_rates_customer; --Use this command to refresh customer rates daily (overnight). The view will not be empty during the refresh but it will take longer to run than the option above.

### On Demand
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_redis_deck_term_prefix_customer; --Use this command to refresh customer rates mid-day without emptying the view during the refresh.<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_tg_rates_customer; --Use this command to refresh customer rates mid-day without emptying the view during the refresh.<br>