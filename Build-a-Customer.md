Use the steps below to build a customer within the platform.

1. Create 1 row in the customers table.
1. Create 1 row per trunk group for customer in the trunk_groups_customer table.
1. Create 1 row in the trunks_customer table per trunk for the trunk group created in step 2.
1. Create 1 row in the decks_customer table for the deck that will be assigned to the carrier trunk group.
1. Load the customer deck into the deck_term_prefix_customer table. We recommend including the country code in the prefix.
1. Link the customer deck to the customer trunk group by adding a row in the decks_apply_customer table. 
1. Create 1 entry in the tg_routing table for each carrier trunk group that is in route for this customer trunk group.
<p>
Data Relationships<br>
--customer (header record)<br>
&nbsp;&nbsp;&nbsp;-->trunk groups (one or more trunk groups assigned to a customer)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->trunks (one or more customer trunks assigned to customer trunk group)<br>
&nbsp;&nbsp;-->decks (deck assigned to customer trunk group via deck_apply_customer)<br>
------deck_term_prefix (deck rows assigned to a deck)<br>
----deck_apply (deck assigned to customer trunk group by date)<br>
----routing (1 or more carrier trunk groups assigned to customer trunk group routing profile)<br>