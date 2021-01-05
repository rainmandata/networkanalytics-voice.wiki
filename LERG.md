The Local Exchange Routing Guide (LERG) is a dataset of telecom numbering resources for use in the administration of the North American Number Plan (NANP). Specifically we make use of the LERG6 table of the dataset to map additional fields (LATA, OCN, CLLI, etc) to CDR for additional reporting.<p>
The LERG dataset is managed and licensed by TruOps Telecom Routing Administration ([TRA](https://trainfo.iconectiv.com/catalog-of-products)). If your CDR already contain LERG fields then you're good to go. If your CDR do not contain the LERG fields but you're interested in statistics on LERG-based fields then all you have to do is import your LERG dataset into our "lerg6" table and we will map them in during CDR processing.<p>
Prerequisites<br>
1. lerg6 table
1. Load your LERG dataset into lerg6 table
1. Install the mv_lerg6 materialized view.
1. Install the vw_lerg6a materialized view.
<p>
Run these commands any time you load/reload the lerg6 table.<br>
REFRESH MATERIALIZED VIEW mv_lerg6;<br>
REFRESH MATERIALIZED VIEW mv_lerg6a;<p>