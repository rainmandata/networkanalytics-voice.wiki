Use the steps below to build a carrier within the platform.

1. Create 1 row in the carriers table.
1. Create 1 row per trunk group for carrier in the trunk_groups_carrier table.
1. Create 1 row in the trunks_carrier table per trunk for the trunk group created in step 2.
1. Create 1 row in the decks_carrier table for the deck that will be assigned to the carrier trunk group.
1. Load the carrier deck into the deck_term_prefix_carrier table. We recommend including the country code in the prefix.
1. Link the carrier deck to the carrier trunk group by adding a row in the decks_apply_carrier table. 

Data Relationships<br>
--carrier (header record)<br>
----trunk groups (one or more trunk groups assigned to a carrier)<br>
------trunks (one or more carrier trunks assigned to carrier trunk group)<br>
----decks (deck assigned to carrier trunk group)<br>
------deck_term_prefix (deck rows assigned to a deck)<br>
----deck_apply (deck assigned to carrier trunk group by date)<br>
