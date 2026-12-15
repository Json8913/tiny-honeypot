# Tiny HTTP Honeypot

[![Tests](https://github.com/Json8913/tiny-honeypot/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Json8913/tiny-honeypot/actions/workflows/tests.yml)

I built a Python HTTP decoy that serves a fictional portal and logs request metadata. The log includes the request path and body size. Form values are discarded.

## Run it

```sh
python3 gui.py
```

Keep the bind address at `127.0.0.1` for the demo. To run the automated check, use `bash scripts/live_demo.sh`.

## Example

A page request returns HTTP 200 and a sample form submission returns HTTP 401. The [demo walkthrough](docs/DEMO.md) shows both responses and their log entries.

## Triage

The [honeypot event triage guide](docs/triage.md) explains the event fields, evidence handling, privacy considerations, and follow-up checks.
