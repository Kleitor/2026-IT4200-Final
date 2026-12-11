# IT4200 Final

A small Flask API that returns Pokemon data as JSON.

## Changes for Final (From Celeste)
- Restored removed unit test named test_bug_type_endpoint(client)
- Fixed functionality on the bug function
- Updated type filtering to match primary and secondary types
- Made Pokemon name lookup case-insensitive
- Added validation for JSON object bodies, field values, and evolution targets when creating Pokemon
- Disabled Flask debug mode and bound the development server to 127.0.0.1
- Added tests for Bug-type results and invalid Pokemon creation requests
## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run the app

```bash
python app.py
```

The API runs at http://127.0.0.1:8000/

The built-in Flask server is for local development only. It binds to
`127.0.0.1` with debug mode disabled. Do not expose it directly to the
internet; use a production WSGI server behind HTTPS for deployment. The
`POST /pokemon` endpoint has no authentication, so do not make it publicly
accessible until suitable access controls are added.

## Run the tests

```bash
pytest
```

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | `/` | Welcome message and list of endpoints |
| GET | `/pokemon` | All Pokemon, optionally filtered with `?type=` |
| GET | `/pokemon/bug` | All Bug type Pokemon |
| GET | `/pokemon/<id>` | One Pokemon by id |
| GET | `/pokemon/name/<name>` | One Pokemon by name |
| GET | `/pokemon/<id>/evolution` | Evolution chain starting at that Pokemon |
| GET | `/pokemon/<id>/stats` | Base stats and stat total |
| GET | `/types` | Every type in the dataset |
| GET | `/areas` | Every region and its towns |
| GET | `/areas/<region>` | One region and its towns |
| GET | `/random` | A random Pokemon |
| GET | `/battle?first=<id>&second=<id>` | Compare two Pokemon by stat total |
| POST | `/pokemon` | Add a Pokemon |
