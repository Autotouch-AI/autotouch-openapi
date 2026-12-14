# Autotouch AI OpenAPI Specification

[![Validate OpenAPI](https://github.com/Autotouch-AI/autotouch-openapi/actions/workflows/validate.yml/badge.svg)](https://github.com/Autotouch-AI/autotouch-openapi/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Official OpenAPI 3.0.3 specification for the [Autotouch AI](https://www.autotouch.ai) REST API (`https://app.autotouch.ai/api`).

Autotouch is the AI-first sales engagement platform for growing sales teams. AI agents research accounts, find verified emails and mobiles, build sequences and queue parallel-dialer calls. Reps approve every email and message before it goes out, and have the conversations.

## Specification Files

- **OpenAPI 3.0.3 YAML**: [`openapi.yaml`](openapi.yaml)
- **Raw URL**: `https://raw.githubusercontent.com/Autotouch-AI/autotouch-openapi/main/openapi.yaml`

## Covered Endpoints

| Method | Path | Operation ID | Description |
| --- | --- | --- | --- |
| `GET` | `/auth/check` | `checkAuth` | Verify Developer API Key and inspect granted scopes |
| `POST` | `/leads/` | `createLead` | Create a lead |
| `GET` | `/leads/{lead_id}` | `getLead` | Retrieve a lead by ID |
| `PUT` | `/leads/{lead_id}` | `updateLead` | Update a lead's scalar profile fields |
| `POST` | `/leads/{lead_id}/contact-channels` | `addLeadContactChannels` | Merge email or phone contact channels onto a lead |
| `POST` | `/leads/query` | `queryLeads` | Search, filter, and paginate leads |
| `POST` | `/leads/delete` | `deleteLeads` | Delete one or more leads by ID |
| `POST` | `/companies/` | `createCompany` | Create a company |
| `GET` | `/companies/{company_id}` | `getCompany` | Retrieve a company by ID |
| `PATCH` | `/companies/{company_id}` | `updateCompany` | Update mutable company fields |
| `POST` | `/companies/query` | `queryCompanies` | Search, filter, and paginate companies |
| `POST` | `/companies/delete` | `deleteCompanies` | Delete one or more companies by ID |

## Authentication

All endpoints require an HTTP Bearer Developer API Key generated in [Autotouch](https://app.autotouch.ai) (**Settings -> Developer API Keys**):

```http
Authorization: Bearer <AUTOTOUCH_API_KEY>
```

See the [REST API Quickstart](https://www.autotouch.ai/docs/api/quickstart) for required scopes (`leads:read`, `leads:write`, `companies:read`, `companies:write`).

## Related Resources

- [Autotouch AI](https://www.autotouch.ai)
- [REST API Quickstart](https://www.autotouch.ai/docs/api/quickstart)
- [CLI & MCP Server Docs](https://www.autotouch.ai/docs/api/cli)
- [Official SDKs on GitHub](https://github.com/Autotouch-AI)

## License

MIT — see [LICENSE](LICENSE).
