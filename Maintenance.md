The following database maintenance operations should be performed. Some of these jobs have dependencies on each other so we recommend executing them in the order specified here.

### Daily
REFRESH MATERIALIZED VIEW CONCURRENTLY view_name;

### On Demand