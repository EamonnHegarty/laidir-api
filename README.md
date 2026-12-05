# laidir-api

REST API and MCP server for **Láidir**, a local-first gym tracker.
TypeScript on AWS Lambda (arm64, `nodejs24.x`), deployed by GitHub Actions via OIDC.

Infrastructure lives in [laidir-infra](https://github.com/EamonnHegarty/laidir-infra).
This repo owns the Lambda **code** (three functions) and the **API contract**.

```mermaid
flowchart LR
  app[Láidir app] -- "access token<br/>(mobile client)" --> gw
  claude[Claude connector] -- "access token<br/>(Claude client, aud = MCP URL)" --> gw
  subgraph aws[AWS · eu-west-1]
    gw[API Gateway HTTP API]
    gw -- "ANY /v1/{proxy+}<br/>JWT authorizer" --> api[api Lambda<br/>src/api]
    gw -- "GET /health, $default<br/>(no auth)" --> api
    gw -- "ANY /mcp, /.well-known/*<br/>token checked in the Lambda" --> mcp[mcp Lambda<br/>src/mcp]
    api --> ddb[(DynamoDB<br/>laidir-prod-data)]
    mcp --> ddb
    cognito[Cognito user pool] -- pre sign-up trigger --> signup[signup Lambda<br/>src/signup]
  end
  app -- sign in / sign up --> cognito
  claude -- OAuth --> cognito
```

`api` and `mcp` share the contract (`schemas/v1`), the store rules and the sync feed, so a write from Claude reaches
the app on its next pull.

## Contract

| Path                                                           | What                                                                         |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [`openapi/openapi.yaml`](openapi/openapi.yaml)                 | **Source of truth.** OpenAPI 3.1                                             |
| [`openapi/openapi.bundled.json`](openapi/openapi.bundled.json) | Single-file bundle (generated). laidir-mobile generates its client from this |
| [`schemas/v1/`](schemas/v1)                                    | Versioned entity schemas (JSON Schema 2020-12), shared by REST and MCP       |
| [`src/generated/openapi.ts`](src/generated/openapi.ts)         | TypeScript types (generated)                                                 |
| [`catalogue/v1/exercises.json`](catalogue/v1/exercises.json)   | Built-in exercise catalogue (static, versioned). See [catalogue/](catalogue) |

Entities: `Profile`, `Exercise` (custom), `RoutineFolder`, `Routine`, `Workout` (sets embedded). All carry `id`
(client UUID), `type`, `schema_version`, `created_at`, `updated_at` and `deleted_at` (soft delete). Weights are kilograms.
Built-in exercises are referenced as `builtin:<slug>`; **slugs are permanent** (deprecate, never delete).

Routines can sit in a `RoutineFolder` (`folder_id`); folders and routines are ordered by `sort_order`.
Deleting a folder tombstones it and removes `folder_id` from its routines. Readers treat a `folder_id`
that points to a missing or deleted folder as unfiled.

Changing the contract: edit `openapi/` or `schemas/`, run `pnpm gen`, commit the generated files.
CI fails if they're stale. Breaking entity changes need a new `schema_version` and `schemas/v2/`.

## Layout

```
src/api/      REST Lambda (laidir-<env>-api): GET /health, /v1/sync, /v1/profile, DELETE /v1/account
src/mcp/      MCP Lambda (laidir-<env>-mcp): /mcp (Claude connector), /.well-known/oauth-protected-resource
src/signup/   Cognito pre sign-up trigger (laidir-<env>-signup): app client only, capped accounts
src/shared/   HTTP helpers (RFC 9457 problems), build info
catalogue/    Built-in exercise catalogue
bruno/        Bruno collection for calling prod
scripts/      esbuild bundling, token helper
test/         Vitest: handlers + schema fixtures
```

## Endpoints

| Route                         | What                                                                                                                                                                   |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /health`                 | Public liveness + deployed version                                                                                                                                     |
| `GET /v1/sync?cursor=&limit=` | Changes since an opaque cursor, in server `synced_at` order (writes ≥ 2 s old)                                                                                         |
| `POST /v1/sync`               | Up to 25 whole items; each `applied`, `stale` (with the server's `current`) or `invalid`                                                                               |
| `GET /v1/profile`             | The caller's Profile (404 until first pushed)                                                                                                                          |
| `DELETE /v1/account`          | Signs out everywhere, marks the account deleted (its unexpired tokens then get 401 on `/v1` and `/mcp`), deletes all the caller's items, then their Cognito user (204) |

`/v1` sits behind API Gateway's JWT authorizer (mobile and devtools Cognito clients). The handler only runs
`/v1` logic when the route key is `ANY /v1/{proxy+}`, and every read and write is keyed on the token's `sub`.
Writes are conditional on `updated_at` (last writer wins); a retried write reports `applied`.

```mermaid
sequenceDiagram
  participant App
  participant GW as API Gateway
  participant L as api Lambda
  participant D as DynamoDB
  App->>GW: POST /v1/sync {items ≤ 25} + Bearer token
  GW->>GW: JWT authorizer (issuer, mobile/devtools client)
  GW->>L: event with verified claims
  loop each item
    L->>L: validate against schemas/v1, PK = USER#{sub}
    L->>D: PutItem if attribute_not_exists(PK) OR updated_at < incoming
    alt write accepted
      D-->>L: ok (synced_at = server clock)
      L-->>App: applied
    else condition failed (stored copy is newer)
      D-->>L: the stored item
      L-->>App: stale + current (or applied, if it's this same write retried)
    end
  end
  App->>GW: GET /v1/sync?cursor=…
  L->>D: Query GSI2 (sync feed) SK > cursor, writes ≥ 2 s old
  L-->>App: {items, next_cursor, has_more}
```

## Sign-up check

Cognito calls `src/signup/` before creating an account (self sign-up only). It allows the sign-up only when the
calling client is the app's (`laidir-<env>-mobile`, looked up by name) and the pool has fewer than `MAX_USERS`
accounts (30 in prod). Other clients, external providers and a full pool get a message on Cognito's page. Accounts
created by an admin (`admin-create-user`) skip it.

## MCP server (Claude connector)

`/mcp` is a remote MCP server (Streamable HTTP, stateless, built on `@modelcontextprotocol/server` v2). It serves
2026-07-28 clients and, through the SDK's stateless fallback, 2025-era clients that start with `initialize`.

- **Auth:** no gateway authorizer. Without a valid token `/mcp` answers `401` with
  `WWW-Authenticate: Bearer resource_metadata="<origin>/.well-known/oauth-protected-resource/mcp"`, which starts
  Claude's OAuth flow against Cognito. The Lambda verifies the access token itself (JWKS signature, issuer, expiry,
  `token_use=access`, the Claude client, and `aud` equal to the MCP URL: Claude sends the RFC 8707 `resource`
  parameter and Cognito binds it into `aud`).
  This needs a Cognito resource server whose identifier is the MCP URL (laidir-infra #15): without one, Cognito
  accepts a resource-bound authorize request but fails the code exchange with `invalid_grant`.
- **Metadata:** `GET /.well-known/oauth-protected-resource[/mcp]` (RFC 9728): `resource` is exactly `<origin>/mcp`
  and `authorization_servers` is the Cognito issuer.
- **Tools** (every one has a title and annotations) use the app's words, not the contract's: a **Program** is a
  `RoutineFolder`, a **Workout** is a `Routine` (a plan you start), a **Session** is a logged `Workout`. Same store,
  schemas and sync feed as `/v1`, scoped to the token's `sub`:
  - Programs: `list_programs`, `create_program`, `update_program`, `delete_program` (its workouts are kept, moved
    out of the Program, unless `delete_workouts`)
  - Workouts: `get_workout`, `create_workout` (all exercises in one call, optional `program_id`), `update_workout`,
    `delete_workout`
  - Sessions (read-only): `list_sessions`, `get_session`, `get_exercise_history`
  - Exercises: `search_exercises` (plurals, joined forms like "pullups", abbreviations like "rdl"/"ohp"/"db"),
    `create_custom_exercise`
  - Writes are validated against `schemas/v1` and stamped with the server clock (strictly after the stored
    `updated_at`, so last-writer-wins keeps them); deletes are tombstones; the app picks them up on its next sync.
- **Connecting:** Claude → Settings → Connectors → Add custom connector, URL `<api_endpoint>/mcp`, and under
  advanced settings the `claude_client_id` from laidir-infra (Cognito has no dynamic client registration). Then
  press **Reconnect** on Claude's "Connection issue" banner: that opens the sign-in page.
- **Lambda can't stream:** `subscriptions/listen` is declined at once and `tools.listChanged` isn't advertised.
  Every request logs its method, tool, status and time; requests over 10 s are answered 504.

```mermaid
sequenceDiagram
  participant C as Claude
  participant M as mcp Lambda
  participant G as Cognito
  C->>M: POST /mcp (no token)
  M-->>C: 401 WWW-Authenticate: resource_metadata=…
  C->>M: GET /.well-known/oauth-protected-resource/mcp
  M-->>C: resource = {origin}/mcp, authorization_servers = [issuer]
  C->>G: authorize (PKCE, resource = MCP URL) → user signs in
  G-->>C: code → token exchange → access token (aud = MCP URL)
  C->>M: POST /mcp tools/call + Bearer token
  M->>M: verify JWKS, iss, exp, token_use, client_id, aud
  M-->>C: tool result (data scoped to the token's sub)
```

## Development

Node 24 and pnpm 12.

```bash
pnpm install
pnpm check     # format, lint, spec lint, typecheck, test, build
pnpm gen       # re-bundle the spec and regenerate types
pnpm build     # dist/api/index.mjs, dist/mcp/index.mjs
```

### Calling prod with a real token

[`bruno/`](bruno) is a [Bruno](https://www.usebruno.com/) collection for the API. To get a token, sign in through
Cognito with the `laidir-prod-devtools` client (public, PKCE, redirect `http://localhost:8976/callback`):

```bash
# Uses the prod devtools client by default (set LAIDIR_DEVTOOLS_CLIENT_ID to override).
# Prints a sign-in URL: open it in a browser and sign in.
# Then writes bruno/.env (gitignored) with an access token valid for 60 minutes.
# Not `pnpm token`: that's a built-in pnpm command.
pnpm auth:token
curl -H "authorization: Bearer $(pnpm -s auth:token --print)" \
  https://yqyk3qt5b8.execute-api.eu-west-1.amazonaws.com/v1/profile
```

Open the `bruno/` folder in Bruno, choose the `prod` environment, and send requests. Everything under `/v1`
acts only on the signed-in user's own data.

## CI/CD

```
PR ─► checks: format · lint · spec lint · generated files fresh · typecheck · test · build
merge to main ─► deploy (GitHub Environment "prod", OIDC role laidir-gha-api-deploy-prod)
                 build → update-function-code (api, mcp, signup) → wait → smoke test /health, /mcp (401), MCP metadata
```

- The deploy role can only update code on the three functions. Terraform owns their configuration.
- The smoke test checks the `x-laidir-version` header equals the merged commit, so it proves the new code is live.
- Actions are pinned to full commit SHAs; Dependabot keeps them and npm packages current, with a cooldown.
- Rollback: revert the PR; the deploy runs again.
