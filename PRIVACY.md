# Grafana Loki on TOS privacy policy

Loki stores the log entries, timestamps, labels and metadata that configured clients send to it. Log content may contain personal data or secrets. Clients should redact sensitive values before sending logs. Loki stores chunks, indexes and write-ahead logs in the NAS application data directory mounted at `/loki`. This package disables Loki usage reporting.

The included single-node configuration has no HTTP authentication and no scheduled retention. Restrict access to port 3100 to trusted senders and readers, or use an authenticated proxy. The NAS administrator controls storage, backups and retention, and handles requests to access, correct or remove stored logs. Use the repository issue tracker for packaging questions and omit private log content.
