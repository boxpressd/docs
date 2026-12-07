> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

{/* Add product-specific terms and preferred usage */}
{/* Example: Use "workspace" not "project", "member" not "user" */}

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

{/* Define what should and shouldn't be documented */}
{/* Example: Don't document internal admin features */}


## Mandatory Boxpressd platform architecture

- Supabase/PostgreSQL is the authoritative database infrastructure. DynamoDB is prohibited. Do not introduce additional database technologies or duplicate infrastructure. A restricted PostgreSQL role in an existing project is permitted for least privilege.
- Deployment environments select the application deployment, database, and infrastructure. Sandbox and Live are independent client-selected, request-scoped or integration-specific execution modes. Authorize each mode against credentials, app permissions, venue grants, entitlement and operation capabilities. Keep release and operational safeguards independent of mode selection. Never use Live credentials or cause Live side effects from Sandbox.
- Reuse existing Boxpressd services and workflows. Merchant onboarding, mode-specific credentials, and webhook destinations must be authorized persisted configuration that requires no infrastructure changes or API redeployment.
- Preserve existing approved UI, functionality, workflows and architecture. Manage API contracts and consumer pins explicitly and preserve retained production releases and rollback targets.
- Follow expand-and-contract compatibility. `boxpressd-db` owns shared migrations. Use reviewed additive changes, retain existing migration files and checksums, and verify retained API, worker and rollback compatibility before release.

Canonical policy: `boxpressd-sites-sdk/docs/platform-architecture.md`.

## Environment parity

Environment-specific application code requires explicit approval. Carry approved configuration into each environment through its server endpoints, database records, or infrastructure settings, using the credentials and provider modes appropriate to that environment. The frontend should render capabilities, provider options, and readiness returned by the server through the same components and workflow in every environment. Hostnames, deployment labels, and build modes should never select a different frontend workflow unless that exception was explicitly requested.
