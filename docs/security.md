# Security Guidance

## Deployment Baselines
- Keep `ALLOW_NO_TOKEN=false` in all non-local environments.
- Set a strong `MODEL_API_TOKEN` and configure n8n to pass `x-api-token` on every `/predict` call.
- Keep the model API behind trusted network boundaries and terminate TLS at the front door/reverse proxy.

## n8n Settings This Workflow Turns On
n8n turns these off by default to protect shared installations. `docker-compose.yml` turns them on, because the workflow needs them:
- `NODES_EXCLUDE=[]` allows the step that watches the scan folder. It also allows the step that runs commands, which is used only to move files.
- `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` lets workflows read the settings in `.env`, including `MODEL_API_TOKEN`.
- `N8N_RESTRICT_FILE_ACCESS_TO=/data` lets the steps that open files use only the `/data` folder.

Together, these mean that anyone who can edit workflows in this copy of n8n can run commands inside its container and read your scans. Use this copy only for this workflow, and give accounts only to people you trust. It is reachable only from the computer it runs on. Do not open it to the internet.

## Workflow Command Execution Safety
- `USE_SHELL_MOVES=false` is the secure default.
- Enable shell moves only when required and only in trusted environments.
- If enabled, keep ingest and destination paths restricted to controlled directories.

## Upload and Parsing Safety
- Accepted upload formats are JPEG, PNG, and TIFF.
- The service enforces size and pixel limits (`MAX_UPLOAD_MB`, `MAX_PIXELS`) and rejects invalid or mismatched file types.
- The included `.env.example` allows files up to 300 MB and 100 million pixels, enough for an 11 × 17 inch color scan at 600 dpi.
- Keep limits aligned with host capacity to reduce denial-of-service risk.

## API Hardening Controls
- The API sets baseline response headers:
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
  - `Referrer-Policy: no-referrer`
  - `Cache-Control: no-store`

## Secrets Handling
- Keep the Airtable token in n8n, which encrypts it. Do not put it in `.env`.
- Give the Airtable token access to this base only.
- Store other tokens in environment variables or orchestrator secret stores.
- Do not commit credentials, tokens, or private keys to the repository.
- If a secret is exposed, rotate it out-of-band immediately.

## Supply Chain Hygiene
- CI workflow actions are pinned to immutable commit SHAs.
- Review dependency updates regularly and prefer deterministic builds where possible.

## Verification Commands
- `make test`
- `docker compose config`

## Operational Notes
- Some local tooling checks may fail in offline environments (for example, lint installs that require internet).
