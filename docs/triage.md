# Honeypot event triage

The honeypot writes one JSON object per event to standard output. An `http_request` event contains:

- `time`: UTC timestamp
- `source_ip` and `source_port`: peer address reported by the server
- `method` and `path`: request method and path; query-string values are removed
- `body_bytes`: declared request body length for POSTs, not the body contents

## Review steps

1. Preserve the original log and record its SHA-256 hash. Keep a copy of the honeypot configuration and note the host, port, and collection window.
2. Confirm the event is from an approved lab or authorized deployment. Treat the source address as an observation: NAT, proxies, and shared networks can make attribution uncertain.
3. Review events in timestamp order. Repeated POSTs to `/session`, unusual paths, and bursts from one address are useful leads, but a single request is not proof of compromise.
4. Correlate the time window with firewall, reverse-proxy, and host logs. The honeypot deliberately discards credentials and other body data, so it cannot establish what values were submitted.
5. Record the observed facts, relevant log references, and your conclusion. Escalate unexplained activity or service impact through the system owner's incident process.

## Privacy and evidence

Request logs contain network identifiers and can still be sensitive. Restrict access, follow the data-retention rules for the environment, and redact addresses before sharing a sample outside the incident team. Do not treat a honeypot event alone as evidence that a real account was accessed.
