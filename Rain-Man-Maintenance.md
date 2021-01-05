The following database maintenance operations should be performed. Some of these jobs have dependencies on each other so we recommend executing them in the order specified here.<p>

Note: These recommendations are specific to maintenance of the Rain Man platform. They do not include standard database maintenance like backups, vacuum, etc.<p>

### Daily
**mv_redis_deck_term_prefix_customer**<br>
REFRESH MATERIALIZED VIEW mv_redis_deck_term_prefix_customer; --Use this command to refresh customer rates daily (overnight). The view will be empty during the refresh.<br>
OR <br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_redis_deck_term_prefix_customer; --Use this command to refresh customer rates daily (overnight). The view will not be empty during the refresh but it will take longer to run than the option above.<p>
**mv_tg_rates_customer**<br>
REFRESH MATERIALIZED VIEW mv_tg_rates_customer; --Use this command to refresh customer rates daily (overnight). The view will be empty during the refresh.<br>
OR<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_tg_rates_customer; --Use this command to refresh customer rates daily (overnight). The view will not be empty during the refresh but it will take longer to run than the option above.<p>
**mv_redis_deck_term_prefix_carrier**<br>
REFRESH MATERIALIZED VIEW mv_redis_deck_term_prefix_carrier; --Use this command to refresh carrier rates daily (overnight). The view will be empty during the refresh.<br>
OR <br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_redis_deck_term_prefix_carrier; --Use this command to refresh customer rates daily (overnight). The view will not be empty during the refresh but it will take longer to run than the option above.<p>
**mv_lcr**<br>
REFRESH MATERIALIZED VIEW mv_lcr; --Use this command to refresh carrier rates daily (overnight). The view will be empty during the refresh.<br>
OR <br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_lcr; --Use this command to refresh customer rates daily (overnight). The view will not be empty during the refresh but it will take longer to run than the option above.<p>

### On Demand
**Event - Immediate Customer Rate Change**<br>
Run these 2 commands if customer rates need to change mid-day. i.e. an immediately effective deck.<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_redis_deck_term_prefix_customer;<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_tg_rates_customer;<p>
**Event - Immediate Carrier Rate Change**<br>
Run these 2 commands if carrier rates need to change mid-day. i.e. an immediately effective deck.<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_redis_deck_term_prefix_carrier;<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_lcr;<p>
**Event - Customer Routing Change**<br>
Run this command if a customer's routing profile changes mid-day.<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_lcr;<p>
**Event - Load/reload of the lerg6 table**<br>
Run these commands any time you load/reload the lerg6 table.<br>
REFRESH MATERIALIZED VIEW mv_lerg6;<br>
REFRESH MATERIALIZED VIEW mv_lerg6a;<p>