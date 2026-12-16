<p align="center">
  <img src="https://raw.githubusercontent.com/airing-labs/.github/main/assets/logo.svg" alt="AiRing Labs Logo" width="112" height="112" />
</p>

<h1 align="center">AiRing Labs</h1>

<p align="center">
  <strong>Open-Source FTTH &amp; ISP Automation Suite</strong>
</p>

**AiRing Labs** maintains vendor-neutral, production-hardened open-source software for **FTTH/GPON access networks**, **ISP observability pipelines**, and **OLT fleet operations**.

```mermaid
flowchart LR
    ZBX["Zabbix Alerts<br/>(HMAC-SHA256)"] --> AGO["airing-go (Go v2)<br/>EventBus · Enricher · RuleEngine"]
    LNMS["LibreNMS Inventory"] --> AGO
    AKV["Akvorado Flows"] --> AGO
    FD["fiberdoctor (Go)<br/>ZTE C320 / C-Data Parsers"] --> AGO
    KML["fiber-route-kml (Python)<br/>1310/1550nm Route Planner"] --> FD
    FD --> GNET["gnet-engine (Go + SvelteKit)<br/>ISP Billing · Provisioning · TR-069"]
    KML --> GNET
    AGO --> PY["airing (Python v1)<br/>FastAPI Reference API"]
    AGO --> WH["External NOC Webhook"]
```

---

## Repositories in the Suite

| Repository | Role | Stack | Status |
|---|---|---|---|
| **[airing-go](https://github.com/airing-labs/airing-go)** | **v2 Core Service**: High-throughput event ingestion, parallel LibreNMS + Akvorado enrichment, OLT fleet management, and generic webhook notifications | Go 1.23 (zero external deps) | [![CI](https://github.com/airing-labs/airing-go/actions/workflows/ci.yml/badge.svg)](https://github.com/airing-labs/airing-go/actions/workflows/ci.yml) |
| **[airing](https://github.com/airing-labs/airing)** | **v1 Python API**: FastAPI multi-vendor OLT orchestration reference implementation with OpenAPI docs, Redis/Postgres support, and injection guard | Python 3.11+ · FastAPI | [![CI](https://github.com/airing-labs/airing/actions/workflows/ci.yml/badge.svg)](https://github.com/airing-labs/airing/actions/workflows/ci.yml) |
| **[fiberdoctor](https://github.com/airing-labs/fiberdoctor)** | **OLT Diagnostics**: Bulk optical power capture, NUL-safe ZTE C320 & C-Data parsers, blast-radius triage, and GIS helpers | Go 1.23 (zero external deps) | [![CI](https://github.com/airing-labs/fiberdoctor/actions/workflows/ci.yml/badge.svg)](https://github.com/airing-labs/fiberdoctor/actions/workflows/ci.yml) |
| **[fiber-route-kml](https://github.com/airing-labs/fiber-route-kml)** | **Outside-Plant Planning**: Non-destructive KML/KMZ route injection and 1310/1550 nm optical link budget calculator | Python 3.11+ | [![CI](https://github.com/airing-labs/fiber-route-kml/actions/workflows/ci.yml/badge.svg)](https://github.com/airing-labs/fiber-route-kml/actions/workflows/ci.yml) |
| **[gnet-engine](https://github.com/airing-labs/gnet-engine)** | **ISP Operations SaaS Core**: Single-binary multi-tenant billing ledger, MikroTik provisioning, GenieACS TR-069, and OLT diagnostics | Go 1.23 · SvelteKit · SQLite WAL | [![CI](https://github.com/airing-labs/gnet-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/airing-labs/gnet-engine/actions/workflows/ci.yml) |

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
