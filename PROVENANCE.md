# Provenance statement

Required by the n8n creator program for all packages published on or after 2026-05-01: packages must be published via GitHub Actions and carry a provenance statement (local-machine uploads are rejected).

- **Source of this workflow**: `templates/kits/N01-lead-capture-crm-whatsapp/workflow.json` in the CALIGEX repository, exported from n8n 1.x (n8n studio, Cloud or self-hosted 1.x) as a standard n8n workflow JSON export.
- **Validation**: this repository's GitHub Actions workflow (`.github/workflows/validate.yml`) runs on every push: it checks out the repo and parses `n8n-workflow.json` with Python's `json.load`, asserting the required n8n top-level keys (`name`, `nodes`, `connections`) are present. Exported from n8n 1.x studio, validated via GitHub Actions.
- **Node types used**: n8n base nodes only (Webhook, Set, Code, HubSpot, WhatsApp Business, Split In Batches, Wait). No community nodes are required.
- **Credentials required**: HubSpot OAuth2, WhatsApp Business API. No secrets are embedded in the workflow JSON; all values are read from n8n credentials.
