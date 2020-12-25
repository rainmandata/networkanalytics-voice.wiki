This LCR Routing module returns LCR-based routing rules using carrier rates combined with which carrier trunk groups are in a customer trunk group's routing profile. Ideally, the returned record set would be loaded into a cache server cluster as a sorted key set for dipping during routing. Technically, you could query the record set directly from the database during routing but this will not scale well at all.<p>

**Steps**<br>
1. Build your carriers using these steps. [Building Carriers](https://github.com/rainmandata/networkanalytics-voice/wiki/Build-a-Carrier)
1. Build the customer using these steps. [Building Customer](https://github.com/rainmandata/networkanalytics-voice/wiki/Build-a-Customer)
1. Build the initial record sets using these commands.<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_redis_deck_term_prefix_carrier;<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_lcr;<p>
**Implementation Scenario 1 - Cache Load**<br>
In the interest of scalability and dipping speed we would recommend loading a sorted key set into cache server cluster like REDIS.<p>
Execute the following query to return routing rules for a specific customer trunk group.<br>
`select sorted_set_key, value, key_order from mv_lcr where tg_id_customer = '123' order by sorted_set_key, key_order`<p>
Load the returned set as a sorted key into your cache cluster.<p>
The cache can now be dipped using the customer trunk group ID / prefix to return sorted routing options. <p>
Example: Customer Trunk Group '123' calling prefix '1412440' would be dipped using sorted set key of '123_1412440'.<br>
The values return will be all routing options for that trunk group / prefix. The values returned will have jurisdiction / carrier trunk group / rate fields delimited by "_". <br>Example value: "A_512_0.0007260000". Note: There will be multiple values returned. 1 for each routing option.<p>
The dip isn't the last step though. You may be selling the customer an inter/intra style rate deck but you may have local, intralata, interlata, etc as available routing options. We will return all those options to you if they are configured in the customer's routing. You will need to filter routing options that are not application to this specific call attempt.<p>
**Implementation Scenario 2 - Direct Database Access**<br>
NOTE: We do not recommend this method but it is technically available so we will provide instructions. At best this would be used in a low CPS environment.<p>
`select key_order, juris, tg_id_carrier, carrier_rate from mv_lcr where tg_id_customer = '123' and prefix = '1412440' order by key_order`<p>
This will return an ordered record set based on the customer trunk group and prefix. As in the Cache Load scenario, we will return all the routing options in the trunk group's routing profile. You will need to filter routing options that are not application to this specific call attempt.<p>


### Module Maintenance
Run these two commands to rebuild LCR dataset when new carrier decks become effective. We recommend running them each night in case you miss a new carrier deck.<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_redis_deck_term_prefix_carrier;<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_lcr;
<p>
Run this command on-demand if you change routing profile of a customer trunk group.<br>
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_lcr;<p>