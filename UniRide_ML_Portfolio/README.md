# UniRide ML portfolio

Use the public notebook and graphs in the first three graph folders. Keep earlier experiments separate. The notebook removes Drive backups, upload widgets, repeated exploratory training and raw output tables. It retains original final training code and selected historical outputs. It has not been executed end-to-end after curation. Install requirements and supply the evaluation workbook; MBTA downloads require internet.

## Public repository safety
Do not upload the connected source or deployment ZIP unchanged. Both contain the live Supabase endpoint and publishable key (not a secret). The live shared admin password is a separate security risk. The source also contains a populated seed script and backend operations. Keep live backups, session data, password hashes and credentials private. Public source should use placeholder configuration, sanitized data and a separate isolated backend with no public privileged credentials. Old standalone HTML is a safer portfolio preview if checked for secrets and personal data. Do not confuse that preview with the connected application.

## Results
Demand: simulated university data, marginal improvement over capacity baseline. Delay: historical MBTA subset, in-trip only with available previous delay; retrospective filters limit generalization. Allocation: simulated per-trip optimization, not real-world measured improvement. See notebook limitations.
