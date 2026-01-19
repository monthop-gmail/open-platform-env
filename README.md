# open-platform-env

**open-platform-env** is a foundational platform for developing various systems, integrating Odoo 18, LINE OA, Inngest, and modern web technologies.

## Core Stack
- **Backend**: Odoo 18 (ERP & Data)
- **Frontend/Integrations**: Next.js (LIFF, Webhooks)
- **Workflow**: Inngest (Durable functions)
- **DevOps**: Docker Compose

## Repository Structure
- `/odoo`: Custom Odoo modules and configuration.
- `/app`: Next.js application for LINE integration.
- `docker-compose.yml`: Local environment setup.

## Getting Started
1. Clone the repository.
2. Copy `.env.example` to `.env`.
3. Run `docker compose up -d`.
