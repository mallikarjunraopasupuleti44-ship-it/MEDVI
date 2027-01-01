# MEDVI

MEDVI is an early-stage standalone AI companion robot with its own integrated display, a cloud-hosted self-managed AI brain, and an Android companion app for control and settings. This repository is the project foundation; the application and firmware have not yet been implemented.

## Architecture

- **Frontend:** Android app using Kotlin and Jetpack Compose; separate robot face/UI assets for the built-in display.
- **Backend:** Python/FastAPI, self-hosted open-weight LLM and speech/vision services, PostgreSQL-compatible memory, and device authentication/communication. Model selection is provisional pending benchmarks.
- **Firmware:** ESP32-S3 hardware control; safe local movement, emergency stop and sensor checks must work without the cloud.
- **Contracts and docs:** shared device-command/event contracts, architecture and testing notes.

## Repository layout

```text
frontend/     Android companion app and robot display UI
backend/      Cloud AI core, API, memory and device gateway
firmware/     ESP32-S3 hardware control
contracts/    Shared API and device message schemas
simulator/    Virtual robot / Wokwi development
infra/        Deployment and infrastructure (no secrets)
docs/         Architecture, branch workflow and decisions
tests/        Cross-system integration and safety tests
```

## Branch workflow

- `main`: stable, reviewed releases.
- `develop`: integrates frontend, backend and firmware.
- `frontend/develop`, `backend/develop`, `firmware/develop`: respective integration branches.
- Feature branches are based on their corresponding integration branch and merged by pull request after testing. See [branch guide](docs/BRANCHES.md).

Start with backend AI core and frontend foundations. Do not commit API keys, passwords, device credentials, user recordings, or production data.
