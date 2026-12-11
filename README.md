# Passport kiosk check in Windows Python

Confirms the traveller in front of a self-service kiosk. I put this together in Python for Windows Python.

Kiosk takes a photo, matches it, and calls a staff member if the check fails.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

Not production code. Review the thresholds before you ship anything.
