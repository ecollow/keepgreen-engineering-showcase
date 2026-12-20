# KeepGreen Engineering Showcase

This public repository contains selected architectural notes, performance case studies, and anonymized security templates from the KeepGreen project. The project targets **.NET 10.0**, with the dedicated `MigrationTest` project targeting **net8.0**.

## Contents

- [Eliminating N+1 queries in `GetHealthDashboard`](docs/case-study-n-plus-one.md) — batching dashboard data and sharing entitlement reads, verified with SQLite.
- [Secure edge configuration template](docs/security-edge-template.md) — HTTP security headers, Content Security Policy (CSP), and origin isolation.
- `docs/adr/` — selected architecture decision records (planned).

## Scope and Redaction Policy

This repository must not contain production secrets, API keys, environment files, or raw origin IP addresses. Business logic and operational runbooks remain in the private repository. Security-related examples and templates are anonymized before publication.
