# G.A.S UNIVERSE — Open-Source FTTH & ISP Automation Suite

**G.A.S UNIVERSE** maintains vendor-neutral, production-hardened open-source software for **FTTH/GPON access networks**, **ISP observability pipelines**, and **OLT fleet operations**.

```mermaid
flowchart LR
    ZBX["Zabbix Alerts<br/>(HMAC-SHA256)"] --> AGO["airing-go (Go v2)<br/>EventBus · Enricher · RuleEngine"]
    LNMS["LibreNMS Inventory"] --> AGO
    AKV["Akvorado Flows"] --> AGO
    FD["fiberdoctor (Go)<br/>ZTE C320 / C-Data Parsers"] --> AGO
    KML["fiber-route-kml (Python)<br/>1310/1550nm Route Planner"] --> FD
    AGO --> PY["airing (Python v1)<br/>FastAPI Reference API"]
    AGO --> WH["External NOC Webhook"]
```

---

## Repositories in the Suite

| Repository | Role | Stack | Status |
|---|---|---|---|
| **[airing-go](https://github.com/G-A-S-UNIVERSE/airing-go)** | **v2 Core Service**: High-throughput event ingestion, parallel LibreNMS + Akvorado enrichment, OLT fleet management, and generic webhook notifications | Go 1.23 (zero external deps) | [![CI](https://github.com/G-A-S-UNIVERSE/airing-go/actions/workflows/ci.yml/badge.svg)](https://github.com/G-A-S-UNIVERSE/airing-go/actions/workflows/ci.yml) |
| **[airing](https://github.com/G-A-S-UNIVERSE/airing)** | **v1 Python API**: FastAPI multi-vendor OLT orchestration reference implementation with OpenAPI docs, Redis/Postgres support, and injection guard | Python 3.11+ · FastAPI | [![CI](https://github.com/G-A-S-UNIVERSE/airing/actions/workflows/ci.yml/badge.svg)](https://github.com/G-A-S-UNIVERSE/airing/actions/workflows/ci.yml) |
| **[fiberdoctor](https://github.com/G-A-S-UNIVERSE/fiberdoctor)** | **OLT Diagnostics**: Bulk optical power capture, NUL-safe ZTE C320 & C-Data parsers, blast-radius triage, and GIS helpers | Go 1.23 (zero external deps) | [![CI](https://github.com/G-A-S-UNIVERSE/fiberdoctor/actions/workflows/ci.yml/badge.svg)](https://github.com/G-A-S-UNIVERSE/fiberdoctor/actions/workflows/ci.yml) |
| **[fiber-route-kml](https://github.com/G-A-S-UNIVERSE/fiber-route-kml)** | **Outside-Plant Planning**: Non-destructive KML/KMZ route injection and 1310/1550 nm optical link budget calculator | Python 3.11+ | [![CI](https://github.com/G-A-S-UNIVERSE/fiber-route-kml/actions/workflows/ci.yml/badge.svg)](https://github.com/G-A-S-UNIVERSE/fiber-route-kml/actions/workflows/ci.yml) |

---

## Go v2 (`airing-go`) vs Python v1 (`airing`)

- Choose **`airing-go`** when you want a single static Linux binary (~10 MB, sub-10 MB RAM) with native event pipelines for Zabbix, LibreNMS, Akvorado, and read-only OLT fleet telemetry.
- Choose **`airing`** when you prefer a Python/FastAPI stack with SQLAlchemy, Pydantic schemas, and interactive Swagger UI (`/docs`).

---

## Security & Quality Standards

- Strict separation of public code from production credentials and subscriber data (`testdata/` uses RFC-safe synthetic fixtures only).
- Secret scanning and push protection enabled across all public repositories.
- Automated `go test -race`, `golangci-lint`, `govulncheck`, `ruff`, `black`, and `pytest` checks on every push and pull request.
- Contributions welcome — see each repository's `CONTRIBUTING.md` and `SECURITY.md`.
