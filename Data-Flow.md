99% of the data flow through Rain Man is in the form of raw CDR records. Once the CDR hit our system, they are processed to generate aggregate statistics for dashboards, reporting and alerts. The statistics are also consumed by our ever-growing [feature list](https://github.com/rainmandata/networkanalytics-voice/wiki/Feature-List). Statistics are generally consumed by you from our [views](https://github.com/rainmandata/networkanalytics-voice/wiki/Views) or directly from the aggregate [tables](https://github.com/rainmandata/networkanalytics-voice/wiki/Tables).<p>
**CDR Flow**<br>
1. Push/pull CDR files to your local Rain Man server.
1. Bulk dump Customer CDR to the cdr_customer table.
1. Execute the fnprocess_cdr_customer() function.
1. Bulk dump Carrier CDR to the cdr_carrier table.
1. Execute the fnprocess_cdr_carrier() function.
1. Rinse. Wash. Repeat.