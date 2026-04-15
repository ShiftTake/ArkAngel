# ArkAngel

Monorepo for the ArkAngel project.

## Structure

- `apps/web`: React + Tailwind CSS Dashboard/Editor
- `apps/api`: Python (FastAPI/Flask) Orchestration & User Management
- `apps/engine`: Python/C++/CUDA Core Pixel-UID & Video Generation
- `packages/ledger-protocol`: Shared logic for the "Blockchain" temporal chain
- `packages/shared-types`: TypeScript/Python schemas for Pixel UIDs & Metadata
- `packages/ui-components`: Tailwind components shared across web/marketing
- `infra/docker`: Container configs for GPU-accelerated environments
- `infra/terraform`: Infrastructure as Code (AWS/GCP/Azure)
- `infra/scripts`: Deployment and CI/CD automation
- `docs`: Whitepapers, UID math specs, and System Architecture
