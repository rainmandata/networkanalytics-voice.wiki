If your CDR source is not listed on our [Integrations](https://github.com/rainmandata/networkanalytics-voice/wiki/Integrations) page, no worries. Building one is stupid-easy. See the workflow below. If you're too busy to build your own, reach out to us, we can probably hook you up with someone.<p>
**CDR Flow**<br>
1. Push/pull CDR files to your local Rain Man server.
1. Bulk dump Customer CDR to the cdr_customer table.
1. Execute the fnprocess_cdr_customer() function.
1. Bulk dump Carrier CDR to the cdr_carrier table.
1. Execute the fnprocess_cdr_carrier() function.
1. Rinse. Wash. Repeat.