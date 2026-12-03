# Tiny HTTP Honeypot

I built a Python HTTP decoy that serves a fictional portal and logs request metadata. The log includes the request path and body size. Form values are discarded.

## Run it

```sh
python3 gui.py
```

Keep the bind address at `127.0.0.1` for the demo. To run the automated check, use `bash scripts/live_demo.sh`.

## Example

A page request returns HTTP 200 and a sample form submission returns HTTP 401. The [demo walkthrough](docs/DEMO.md) shows both responses and their log entries.

## What I'd improve

Add filters to the event viewer and handle malformed requests more clearly.
