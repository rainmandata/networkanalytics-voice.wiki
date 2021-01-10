**Imcomplete**<br>

1. Suspend all CDR ingestion jobs.
1. Allow cdr_customer and cdr_carrier tables to finish processing existing records.
1. BACKUP DATABASE. Do not skip this step or Murphy's Law will find you.
1. Process new [pull requests](https://github.com/rainmandata/networkanalytics-voice/wiki/Release-History) in chronological order. Each pull request has ordered upgrade steps.
1. Test any customizations/integrations to your Rain Man instance.
1. Fire up your CDR ingestion jobs.