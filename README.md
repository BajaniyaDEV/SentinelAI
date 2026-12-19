# SentinelAI

**Security log analysis with detection rules, machine learning and MITRE ATT&CK mapping.**

SentinelAI reads authentication logs and finds suspicious login activity with four detectors. It labels each alert with MITRE ATT&CK context and suggested investigation steps, and saves events, alerts and incidents in SQLite. Everything runs through a FastAPI backend.

> **Status:** personal project, in progress. Log parsing, detection, MITRE mapping and storage work today. The dashboard and AI incident summaries are planned next.

## What it detects

| Detector | What triggers it | Severity | MITRE ATT&CK |
| --- | --- | --- | --- |
| Brute force | 5 failed logins for the same user and IP within 5 minutes | High | T1110 Brute Force |
| Login after failures | A successful login right after repeated failed attempts | High | T1078 Valid Accounts |
| Suspicious public IP | 5 failed logins from a public IP address | Medium | External network activity (needs review) |
| Anomaly (Isolation Forest) | An event that differs from the rest, once at least 5 events are available | Medium | Behavioural anomaly (needs review) |

Each alert also includes suggested investigation steps, such as "Check whether the targeted account was successfully accessed."

## Example

The sample file `data/raw_logs/sample_auth.log` has 7 login events: one normal login, then 5 failed logins for `admin` from a public IP, then a successful login from the same IP. SentinelAI returns 4 alerts:

| Alert | Severity | MITRE ATT&CK |
| --- | --- | --- |
| `brute_force`: 5 failed logins for admin from 185.22.10.55 | high | T1110 Brute Force |
| `suspicious_ip`: public IP generated 5 failed logins | medium | External network activity |
| `success_after_failures`: successful login after 5 failed attempts | high | T1078 Valid Accounts |
| `anomaly`: event differs from the observed baseline | medium | Behavioural anomaly |

## Quick start

Requires Python 3.11 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn backend.main:app --reload
```

The API runs at http://localhost:8000, with interactive docs at http://localhost:8000/docs.

Analyse the sample log from a second terminal:

```bash
python -c "import json; print(json.dumps({'logs': open('data/raw_logs/sample_auth.log').read()}))" > request.json
curl -X POST http://localhost:8000/logs/analyze -H "Content-Type: application/json" -d @request.json
```

Convert a log file to CSV without the API:

```bash
python -m backend.services.ingest_logs data/raw_logs/sample_auth.log
```

This writes `data/processed_logs/sample_auth.csv`. Add `--format json` for JSON.

## Supported log format

Each line has a timestamp, a status, a user, the login result and an IP address. Either form works:

```text
2026-08-19 09:10:00 INFO User=admin Event=LOGIN_FAILED IP=185.22.10.55
2026-08-19 09:12:00 INFO User=admin Login successful IP=185.22.10.55
```

Lines that don't match are reported as parse errors, and the rest of the file is still processed.

## API

| Method and path | What it does |
| --- | --- |
| `GET /health` | Checks that the API is running |
| `POST /logs/parse` | Turns raw log text into events, with line-level parse errors |
| `POST /logs/analyze` | Parses logs, runs all 4 detectors, adds MITRE context and saves the results |
| `POST /logs/analyze-and-store` | Same as `/logs/analyze` |
| `GET /alerts`, `GET /alerts/{alert_id}` | Lists saved alerts, or shows one |
| `PATCH /alerts/{alert_id}/status` | Updates an alert's status |
| `GET /incidents`, `POST /incidents`, `GET /incidents/{incident_id}` | Lists, creates or shows incidents |

The `POST /logs/...` endpoints take a JSON body like `{"logs": "<log text>"}`. Results are saved in `data/sentinelai.db`, which is created automatically.

## Project structure

```text
SentinelAI/
├── backend/
│   ├── main.py              FastAPI app and endpoints
│   ├── services/            Log parser and file ingester
│   └── database/            SQLite storage for events, alerts and incidents
├── detection/               Brute force, suspicious IP, login after failures, Isolation Forest
├── mitre/mapper.py          MITRE ATT&CK context and investigation steps
├── ai_engine/               AI incident summaries (planned)
├── dashboard/app.py         Streamlit dashboard (planned)
├── data/raw_logs/           Sample authentication log
└── test_mitre.py            Prints the MITRE mapping for each alert type
```

## Roadmap

- [x] Log ingestion and parsing
- [x] Four detectors, including Isolation Forest anomaly detection
- [x] MITRE ATT&CK mapping with investigation steps
- [x] SQLite storage for events, alerts and incidents
- [ ] Streamlit dashboard for alerts and incidents
- [ ] AI-written incident summaries
- [ ] Docker setup

## Tech stack

Python, FastAPI, pandas, scikit-learn, SQLite and Streamlit.

## Author

Dev Bajaniya, AI and Machine Learning student at Lambton College, Ottawa.
[LinkedIn](https://www.linkedin.com/in/dev-b-99714b238)
