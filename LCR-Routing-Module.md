This LCR Routing module returns LCR-based routing rules using carrier rates combined with which carrier trunk groups are in a customer trunk group's routing profile. Ideally, the returned record set would be loaded into a cache server as a sorted key set for dipping during routing. Technically, you could query the record set directly from the database but this will not scale well at all.<p>

**Steps**<br>
1. Build your carriers using these steps. [Building Carriers](https://github.com/rainmandata/networkanalytics-voice/wiki/Relationship-*-Build-a-Carrier)
1. Build the customer using these steps. [Build a Customer](https://github.com/rainmandata/networkanalytics-voice/wiki/Relationship-*-Build-a-Customer)