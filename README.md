# CourtBridge
One-line summary.

## Architecture
mock portal (Express) → HAR replay (Python requests) → adapter layer → Lambda-style handler → MySQL

## Endpoint status
| Endpoint | Status |
|---|---|
| login | verified (mock portal) |
| case fetch | verified (mock portal) |
| e-filing | pending capture → returns 501 |

## Modes
sandbox (offline fixtures) | live (config-driven)

## Run locally
1. pip install -r requirements.txt
2. node mock-portal/server.js
3. pytest

## Design decisions
- Unverified response shapes raise 501; the code never invents data.
- Reading public records ≠ performing authenticated actions.
- No irreversible action (like filing) is ever run as a test.
