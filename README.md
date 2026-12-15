# FutFun

End-to-end full-stack platform built from scratch, combining a **Next.js + Prisma + PostgreSQL** backend API with a **Flutter/Dart** cross-platform client, containerized with Docker and configured for **GCP Cloud Run**.

## Architecture

- **`futfun-backend/`** — Next.js (App Router), TypeScript, Prisma ORM, PostgreSQL (Neon), Jest tests, Docker & `cloudbuild.yaml`.
- **`futfun-frontend/`** — Cross-platform Flutter (Dart) application targeting Android, iOS, and Web, with Firebase integration.
- **Infrastructure & Ops** — GCP Cloud Run deployment scripts (`setup-gcp.ps1`, `setup-gcp-secrets.ps1`) and Redis setup guides.

## Tech Stack

- **Backend:** TypeScript, Next.js, Prisma, PostgreSQL, Redis, Jest
- **Frontend/Mobile:** Flutter, Dart, Firebase
- **Cloud & DevOps:** Docker, Google Cloud Run, Cloud Build, Secret Manager, GitHub Actions
