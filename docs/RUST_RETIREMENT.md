# Native migration

Commit `601cbca` retains the historical Rust reference, Python orchestration and original regression suite in Git history. The active implementation, launcher routing, project checks and benchmark now run in MNCS. CI builds the external Gen-10 compiler from its pinned source.

The frozen 21-observation run preserves the original observation and claim journal bytes. Ingestion receipts encode absent claim or escalation identifiers as empty strings. Capsules can include empty provenance fields when provenance is omitted. The version 2 benchmark reports rates in integer parts per million. Its 11 queries use 280 memory units and 700 simple retrieval units. Historical reports retain their original formats.
