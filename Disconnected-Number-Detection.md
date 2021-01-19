If you serve a purely retail market then you likely don't sweat 404/Disconnected Numbers too much but if you're serving the wholesale market you likely sweat them plenty. Sending attempts that result in 404s off to your quality carriers in any significant volume is a great way to not have any quality carriers.<p>
Enter Rain Man. This is another one of those classic scenarios where your CDR has valuable data in it so let's use it. Rain Man provides the ability to designate which of your carrier trunk groups is considered a trusted source for 404s. As carrier CDR come in, if 404s are detected from trusted carriers then we add that number to a list and put an expiry date on it. Once the date expires it falls off the list.<p>
This list is intended to act as a filter before your attempts go out the door to your carriers. Rain Man maintains the list automatically and you can scrub against it. For high-CPS environments, we recommend loading the list into a cache server for quick dipping.<p>
**Prerequisites**<br>
Table: trunk_groups_carrier - Set the trusted_404 column to 1/true for carriers you want to source 404s from.<br>
Table: cdr_carrier - This is the primary table for all carrier statistic generation.<br>
Function: fnprocess_cdr_carrier() - This is the primary function for all carrier statistic generation.<br>
Table: disc_numbers - This is where you will find the disconnected number list.<br>

