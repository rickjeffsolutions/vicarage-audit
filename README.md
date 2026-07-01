# VicarageAudit
> Property tax exemption tracking and compliance filing management for religious real estate offices

VicarageAudit is an early-stage prototype aimed at diocese chancellors, Episcopal trustees, and Catholic real estate offices who manage large portfolios of exempt religious property. The concept combines a property ledger, a compliance audit layer, and basic CRM workflows into one tool — replacing the shared spreadsheets that most offices currently rely on.

## Features
- Track parcels across US counties and UK rating authorities, with per-jurisdiction exemption status
- Flag properties where exemption eligibility may be at risk due to mixed-use activity or ownership transfers
- Record and monitor re-certification deadlines and filing due dates by jurisdiction
- Maintain a documentation pipeline for annual filings (e.g. Form 136 and equivalent instruments)
- Audit log of status changes so there is a clear record of who changed what and when

## Integrations
None yet.

## Architecture
This is a prototype-stage monolith. The codebase scaffolds the core data model — properties, jurisdictions, exemption records, and filing deadlines — alongside basic UI for managing them. No external data sources, government APIs, or document generation services are wired up at this stage.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT