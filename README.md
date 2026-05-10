# ChangeDetection.io

ChangeDetection.io is a self-hosted web monitoring service. It watches pages,
feeds, APIs, and product listings, compares new content with previous snapshots,
and sends notifications when something changes.

## Run locally

Use Python 3.10 or newer:

```bash
python -m venv .venv
.venv\Scripts\activate         # Windows
# source .venv/bin/activate    # Linux/macOS
python -m pip install -r requirements.txt
python changedetection.py
```

The application listens on port `5000` by default and stores data in the
platform's application-data directory. Pass `-d PATH` to choose a specific
datastore location. Set `PORT` or `LISTEN_HOST`, or use the command-line
options shown by:

```bash
python changedetection.py --help
```

## What it provides

- Scheduled monitoring with configurable intervals and time windows.
- Requests, browser, proxy, RSS, JSON, XPath, CSS, and text filtering.
- Multiple change processors, including restock and image comparison support.
- Notifications through Apprise-compatible services, email, webhooks, and more.
- A browser dashboard plus a versioned REST API.
- Persistent JSON datastore with migrations and atomic writes.
- Optional plugin hooks and LLM-assisted change evaluation.

## Development checks

Install the requirements, then run the fast unit suite:

```bash
python -m pytest changedetectionio/tests/unit
```

Run the complete suite when browser, proxy, and notification integrations are
available:

```bash
python -m pytest changedetectionio/tests
```

Before opening a change, also compile-check the Python package:

```bash
python -m compileall -q changedetectionio changedetection.py
```

## Repository map

- `changedetectionio/` — application package and web interface.
- `changedetectionio/content_fetchers/` — content retrieval backends.
- `changedetectionio/processors/` — change detection processors.
- `changedetectionio/notification/` — notification integrations.
- `changedetectionio/tests/` — unit and integration tests.
- `docs/api-spec.yaml` — OpenAPI definition used by the API and models.

Configuration is intentionally environment-driven so the same application can
run locally or behind a reverse proxy. Keep the datastore directory backed up
before upgrading production deployments.
