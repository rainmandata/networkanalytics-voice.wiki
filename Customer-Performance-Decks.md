Customer Performance Decks might be one of our favorite features. Rain Man's entire reason for being is to identify opportunities to improve voice network performance. For the Network Engineer, it means a smoother running network with more completed minutes. For the financial side of the house, more completed minutes means more profit. For the customer, it means better completion earlier in their routing. It's not just a win/win. It's a win/win/win! <p>
The logic behind Customer Performance Decks is to optimize the customer deck to marry it to the underlying performance of your network to complete as many minutes as possible. I mean, if you're going to win the attempt, might as well complete it. If there is little, to no chance, of completing an attempt then why win it at all?<p>
Here is how it works.<br>
1. Execute fnanalyze_deck_perf_customer() for a specific customer trunk group.
1. Rain Man will identify the applicable deck for the customer trunk group and calculate the following statistics for each prefix in the deck.
* Attempts
* Completions
* ASR
* NER
* Minutes
<p>
The output of this function will tell you what portions of the deck the customer is using and how each is performing. This provides you with information necessary to optimize the deck for performance. That said, how you optimize depends on your network state.<p>
If you're in a network-full state (good carriers full all day long) then ultimately you want to get rid of attempts that are just burning off your valuable carrier capacity. Effectively unclogging your network and allowing more minutes to complete over your carriers. To achieve this, we recommend removing poorly-performing prefixes from the customer deck entirely. Now, many people react to that recommendation with "Wait, you want me to reduce minutes?". That's not really what we are doing. We are reducing attempts that never had a real chance of completing anyhow. Since carrier capacity is generally finite, let's use it as efficiently as possible. If you had a store capable of handling 100 customers at a time, wouldn't you want the 100 customers most likely to result in a sale? The same logic applies to your voice network.<p>
If you're not in a network-full state then the approach is different. We don't want to reduce attempts since you have a place to put the attempt, we just want to increase the odds of it completing. For that, we need to investigate why certain prefixes are not completing. Common scenarios include<p>
* Carriers in route can't support the prefix. Resolution: Adjust carrier routing mix to support the prefix.<br>
* Profit protection settings are blocking the attempts. Resolution: Increase the price to beat profit protection settings or add carriers that can support the deck pricing.<br>
* You're attracting more attempts than the network can handle for specific prefixes. Resolution: Get more carrier capacity for the prefix or increase the price.<p>
**Prerequisites**<br>
* The deck should be on the customer for 7 days or more to have a good sample set of data.<br>
* If you have made recent routing/config changes to the customer trunk group then let a couple days pass for fresh data.<br>
* fnanalyze_deck_perf_customer() function needs to be installed.<br>
<p>
**Example Execution**<br>
select * from fnanalyze_deck_perf_customer('123', '2021-01-01', '2021-01-07');<p>
**Future Augmentations**<br>
* Extend the feature to include statistics by prefix/jurisdiction to dive deeper.<br>