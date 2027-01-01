# Development branches

All branches start from the shared initial project structure. Git refs are independent; the slash in a name groups related branches rather than creating a physical parent branch. We use `frontend/develop` and `backend/develop` because Git cannot have both `frontend` and `frontend/...` references simultaneously.

`main` → `develop` → component integration branch → feature branch.

Pull-request merge direction: feature → component integration → `develop` → `main`.

Use `git fetch origin` and `git switch <branch-name>` to start work. Keep feature changes focused on their component, and update from the integration branch regularly. Do not force-push shared branches.

### Frontend

| Branch | Responsibility |
|---|---|
| `frontend/develop` | Integrate Android app and robot display UI changes. |
| `frontend/android-foundation` | Kotlin/Jetpack Compose app foundation, navigation and theme. |
| `frontend/auth` | Account sign-in and onboarding UI. |
| `frontend/dashboard` | Device status and connection overview. |
| `frontend/device-pairing` | Pairing and Wi-Fi provisioning UI. |
| `frontend/robot-control` | Manual movement and control commands. |
| `frontend/settings-privacy` | Personality, sound, memory, consent and privacy settings. |
| `frontend/robot-display` | Animated face, eyes and display UI assets. |

### Backend

| Branch | Responsibility |
|---|---|
| `backend/develop` | Integrate backend and AI service changes. |
| `backend/api-auth` | FastAPI routes, account and device authentication. |
| `backend/ai-core` | Self-hosted open-weight LLM adapter, conversation and personality. |
| `backend/speech` | Self-hosted STT/TTS, audio streaming and language tests. |
| `backend/vision` | Camera frames and multimodal inference. |
| `backend/memory` | PostgreSQL/Supabase profiles, consent and semantic retrieval. |
| `backend/device-communication` | Secure device WebSocket, command delivery and telemetry. |
| `backend/actions-safety` | Action schema, validation, command policy and safety tests. |
| `backend/cloud-deployment` | Containerization, deployment, monitoring and budgets. |

### Firmware

| Branch | Responsibility |
|---|---|
| `firmware/develop` | Integrate ESP32-S3 firmware. |
| `firmware/hardware-control` | Display driver, servos, motors, sensors and local fail-safe. |
| `firmware/audio-camera` | Audio capture/playback and camera integration. |
| `firmware/connectivity` | Pairing, device authentication, Wi-Fi and secure communication. |

## Definition of done

- Feature has focused tests and documented setup.
- Device/user access is authenticated and data is scoped to the assigned user.
- Robot movement is validated locally, times out safely, and respects the physical stop.
- No credentials, private data or model weights are committed to Git.
