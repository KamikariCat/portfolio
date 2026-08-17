# Analytics Platform

> Internal analytics application for a small B2B company. The system ingests data from a legacy marketplace API, normalizes it into a PostgreSQL domain model, exposes business-oriented API endpoints, and presents authenticated analytics to internal users.

**Stack:** Bun, Elysia, TypeScript, PostgreSQL, Prisma, React, Vite, Docker, GitHub Actions.

## Context

The company already had access to order and product data through a legacy API. The finance team used that data manually in Excel, with reports and calculations that could take 30–40 minutes to assemble.

The goal was to make sales and economic data available through a dedicated internal application instead of manually assembling reports.

## From Prototype to Application

The project started with a small Bun script that fetched the first 1,000 orders and printed totals to the console. The goal was to verify that the required business information could actually be extracted from the legacy API.

After the finance team confirmed that the output represented what they needed, the script was then extended to work across multiple pages and calculate totals for a concrete month. One example involved roughly 8,000 orders for a month.

The prototype gradually evolved into a data ingestion process, then an API, and finally a React frontend.

## Data Ingestion

The legacy API limits responses to approximately 1,000 records per request. The ingestion process:

1. Fetches data from the legacy API.
2. Accumulates the downloaded data as JSON.
3. Validates the incoming data.
4. Corrects known source-data inconsistencies.
5. Detects duplicate records using source identifiers.
6. Maps the external representation into the internal domain model.
7. Stores the normalized data in PostgreSQL.

The application itself does not depend on the legacy API at runtime. The legacy API is treated as an external data source, while the application operates against its own database and consistent data model.

### Data Normalization

Known source-data inconsistencies are corrected during ingestion rather than being carried into the application.

For duplicate candidates, source identifiers are used instead of the visible order contents. A suspicious duplicate is preserved separately rather than silently discarded because the system can detect a duplicate candidate but cannot reliably determine the business meaning of every duplicate.

## Domain Model

The PostgreSQL model contains:

- `Order`
- `Item`
- `Country`
- `Marketplace`
- `User`

An order has many items. Country and marketplace are separate entities because they are important analytical dimensions.

SKU information is parsed during ingestion and stored as structured JSON associated with the item, together with a `productType` field. Not every SKU attribute is modeled as a separate database entity because the business does not currently need that level of product-level analysis.

## Prices and Economic Calculations

Prices are stored as `Decimal` values rather than floating-point values.

The original price is preserved in its source currency. Conversion to Swedish kronor is part of the economic calculation layer.

The financial model is more complex than `quantity × price`. Depending on the marketplace and country, calculations may involve:

- country-specific taxes;
- marketplace-specific taxes or fees;
- VAT;
- whether VAT is paid by the marketplace or by the company;
- currency conversion to SEK.

Marketplace-specific calculation logic is kept separated rather than forcing every marketplace into one universal formula.

One marketplace currently has a working prototype of the full calculation.

## API Architecture

The API exposes several conceptual areas:

- `order` — operations close to individual orders;
- `item` — operations close to individual items;
- `analytics` — business-oriented queries combining multiple entities;
- `auth` — authentication.

Analytics endpoints are query-oriented. For example, comparing revenue across countries and marketplaces over different periods is not naturally an operation on a single entity, so it belongs in the analytics layer.

The backend does not expose the database model directly to the frontend. It constructs response models containing the data required by the UI.

Validation is performed at the API boundary using Elysia/Zod.

## Authentication and Security

The application uses server-side in-memory sessions for its small internal user base.

Authentication state is stored in an `HttpOnly` and `Secure` cookie.

The application uses CSP nonces as part of its production security configuration.

Permissions for different user roles are planned but are not yet implemented.

## Frontend Build

The frontend initially used Bun's build system and static plugin.

The Bun static plugin did not provide enough control over the generated HTML for the CSP nonce implementation. The responsibilities are therefore split:

- Bun handles the backend/runtime side.
- Vite handles the frontend build.

## Error Handling

The backend has a top-level Elysia error handler.

For production errors, an error identifier is generated and included both in the response and in the server logs. This allows an operator to locate the corresponding log entry from an error reported by a user.

## CI/CD and Deployment

The deployment pipeline is based on GitHub Actions.

A push to `master` triggers the workflow:

1. GitHub Actions builds the Docker image.
2. The image is pushed to GitHub Container Registry (GHCR).
3. A self-hosted GitHub Actions runner on the VPS executes the deployment.
4. The VPS pulls the image.
5. Docker Compose starts the application.

The current deployment has one production environment.

## Current State

Implemented:

- legacy API ingestion;
- validation and normalization;
- duplicate detection;
- PostgreSQL persistence;
- totals calculations;
- backend API;
- session-based authentication;
- CSP nonce handling;
- React + Vite frontend;
- standardized error handling;
- Docker build;
- GitHub Actions CI/CD;
- production deployment;
- one marketplace economic calculator.

The application is small and actively evolving. The core ingestion, data model, backend, authentication, deployment, and first economic calculation are working, while additional business functionality is still being implemented.

## Engineering Perspective

This is a small internal application, not a large-scale platform. The interesting part is the progression from an existing manual workflow to a working application and the engineering decisions made in response to concrete requirements.

The main decisions were to normalize source data at the ingestion boundary, keep the legacy API out of the runtime request path, model the data around analytical questions, use PostgreSQL for the relational workload, keep marketplace-specific financial rules explicit, use server-side sessions for the small internal user base, and change the frontend build tooling when CSP requirements exposed a limitation.
