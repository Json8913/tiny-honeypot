# Local demo

Run `bash scripts/live_demo.sh` from the project folder. The script starts the decoy on loopback port 18080, sends a GET and a sample form POST, then stops the server and removes the temporary log. If that port is busy, run `PORT=18081 bash scripts/live_demo.sh`.

The demo returned HTTP 200 for the portal and HTTP 401 for the form. The log recorded the request metadata and body length.

![Portal response](screenshots/01-portal-response.png)

![Form response](screenshots/02-session-response.png)

![Request log](screenshots/03-request-events.png)

These images were rendered from the responses and log entries from that run.
