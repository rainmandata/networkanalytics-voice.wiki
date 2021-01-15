99% of the data flow through Rain Man is in the form of raw CDR records. Once the CDR hit our system, they are processed to generate [customer](https://github.com/rainmandata/networkanalytics-voice/wiki/Customer-Statistics) and [carrier](https://github.com/rainmandata/networkanalytics-voice/wiki/Carrier-Statistics) aggregate statistics for dashboards, reporting and alerts. The statistics are also consumed by our ever-growing [feature list](https://github.com/rainmandata/networkanalytics-voice/wiki/Feature-List). Statistics are generally consumed by you from our [views](https://github.com/rainmandata/networkanalytics-voice/wiki/Views) or directly from the aggregate [tables](https://github.com/rainmandata/networkanalytics-voice/wiki/Tables).<p>
When statistic aggregates are calculated they are created in 1-minute, hourly and daily periods so you can choose what level of breakdown is suitable for your needs. Using the [Data Retention module](https://github.com/rainmandata/networkanalytics-voice/wiki/Data-Retention), you can also configure how long you keep each breakdown in order to help manage the database size. As an example you might only keep 1-minute aggregates for 48 hours, hourly aggregates for a week and daily aggregates for a year. The choice is yours.<p>
**CDR Flow**<br>
1. Push/pull CDR files to your local Rain Man server.
1. Bulk dump Customer CDR to the cdr_customer table.
1. Execute the fnprocess_cdr_customer() function.
1. Bulk dump Carrier CDR to the cdr_carrier table.
1. Execute the fnprocess_cdr_carrier() function.
1. Rinse. Wash. Repeat.