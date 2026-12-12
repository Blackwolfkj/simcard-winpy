# SIM activation check (Windows Python, Python)

Verifies the buyer during SIM activation. Written in Python, targeting Windows Python.

The customer takes a selfie that is matched to the ID scan before the number goes live.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Setup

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

## Related

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Happy to take fixes — open an issue if something looks off.
