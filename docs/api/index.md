# API Reference

AMLify provides gRPC and REST APIs for integrating with the platform. API specifications are generated from Protocol Buffer definitions.

## Available APIs

| Service | Description |
|---------|-------------|
| Case | Case management - create, update, and query compliance cases |
| Entity | Entity (client) management - create and manage client records |
| Check | Identity verification checks |
| Form | Form submission - programmatic form submission |
| ReportingEntity | Reporting entity configuration |
| Document | Document upload and management |
| Notification | Email and notification delivery |

## Protocol

APIs support both gRPC and REST (via gRPC-Gateway HTTP transcoding). REST endpoints accept and return JSON.

## Base URL

Your AMLify administrator will provide the API base URL for your environment.

## Authentication

All API requests require authentication. See [Authentication](../integration/authentication.md) for details.

## Rate Limiting

API requests are rate-limited to ensure fair usage. If you exceed the rate limit, you will receive a `429 Too Many Requests` response. Retry after the duration specified in the `Retry-After` header.
