# DoTheSplit for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/julian-alarcon/DoTheSplit
- Image: `ghcr.io/julian-alarcon/dothesplit:1.2.0`
- Container port: 8080
- Required first-run variables: `EMAIL_ENC_KEY`, `EMAIL_HMAC_KEY`, `PASSWORD_PEPPER`, and `JWT_SIGNING_KEY` (generate and persist unique base64 keys; never commit them)
- Real NAS evidence: `publish/extra100-dothesplit-runtime-arm64-20261204-fixed5.json`
- Submission status: offline_only_not_submitted
