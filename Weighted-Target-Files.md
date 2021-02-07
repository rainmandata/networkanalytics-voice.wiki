Weighted target files are pretty handy when you're shopping around for new carriers. Weighted target files use historical CDR to produce a report that identifies minutes and rates for every destination you call over a given time period.<p>
The output will contain the following fields<p>
Code/Prefix<br>
Attempts<br>
Completions<br>
Minutes<br>
Total Spent<br>
Lowest Connected Rate<br>
Average Connected Rate<p>
Dependencies:<br>
Sample Execution: select * from fnweighted_targets('2021-01-01', '2021-01-31 23:59:59');<p>
