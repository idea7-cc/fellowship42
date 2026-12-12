# Fellowship42 repository instructions

This is the public Fellowship42 repository. The product invariants and
boundaries below are authoritative; `Working here` says what to read for a
given change.

## Non-negotiable product invariants

1. One Fellowship42 deployment is one portable church instance and one
   operational, ownership, backup, and migration boundary.
2. The open-source instance must remain fully useful without Fellowship42
   Cloud, a partner, or any private service.
3. Management is optional and revocable. Disconnecting it must not break the
   instance, remove data, or block export.
4. A church-owned Cloudflare account is the strongest ownership mode. Hosted
   and partner-operated modes must preserve a documented exit path.
5. Use standard HTTPS and well-reviewed cryptography for management transport.
   Do not invent encryption. MCP may adapt the management API for AI clients;
   it is not the durable fleet protocol.
6. Private billing, fleet orchestration, partner administration, and dashboard
   code must never be added to this repository.

## Stage: iterate

This is the pre-alpha policy other documents refer to. Fellowship42 has no
deployed instances and no users. Until a working alpha is declared and early
testing starts, speed wins over compatibility:

- `apps/instance/migrations/0001_initial.sql` is the whole schema and is edited
  in place. Do not add numbered migrations, expand/contract steps, or data
  backfills. The schema version stays at `1`. After changing the schema, reset
  local state with `rm -rf apps/instance/.wrangler/state` and rerun
  `pnpm db:migrate && pnpm db:seed`.
- Breaking changes to routes, API shapes, contracts, and UI paths are fine. Do
  not add compatibility shims, legacy redirects, deprecation paths, or dual
  code paths.
- `release-upgrade-policy.json` declares no eligible upgrade sources. Tagged
  releases are snapshots for reference and provenance, not upgrade targets.
  Nothing has to be applied "before running the new Worker".
- Deterministic lifecycle contracts and their fixtures stay green because they
  are synthetic; do not invest in live upgrade, restore, or exit evidence for
  pre-alpha changes.
- The ADR rule under `Working here` still applies. Nothing else needs a
  decision record.

Revisit this section when the alpha is declared.

## Repository boundaries

- `apps/instance` is the deployable church application. It contains the React
  UI, Hono API, D1 migrations, R2 integration, and Durable Objects.
- `apps/website` is the church's EmDash website, a component of the same
  deployable installation, not a second instance. Lifecycle contracts list its
  D1, R2, and session KV beside the instance, and
  `FELLOWSHIP42_INSTANCE_SHA256` pins it to `instance_metadata`, which remains
  the only portable identity. It reads church records only through the public
  website contract. See ADR 0027.
- `apps/project-site` is the public project/community site. It is not the
  hosted-service dashboard.
- `packages/management-protocol` is the public, versioned contract shared with
  optional management software. It must not import an application or private
  control-plane package.
- `packages/website-contract` is the public, versioned, read-only contract for
  published church content. It must not import an application package.
- `packages/emdash` (the trusted EmDash integration) and
  `packages/emdash-connect` (the sandboxed registry connector) are public
  integration packages built on the website contract.
- `packages/brand` is public shared presentation code.
- `tooling/f42ctl` is reserved for portable provisioning, export, import,
  verification, and management enrollment tooling.
- The separate private repository is named `fellowship42-cloud`. It consumes
  published protocol packages and pinned Fellowship42 release artifacts.

Dependency direction is one-way:

```text
apps/instance ──► packages/management-protocol
       │    └───► packages/website-contract
       └────────► packages/brand

apps/website ───► packages/emdash ───► packages/website-contract
       │    └───► packages/website-contract
       └────────► packages/brand
packages/emdash-connect ──► packages/emdash, packages/website-contract

fellowship42-cloud (separate private repo)
       └────────► published management protocol + release artifacts
```

The website never imports instance code and never reads the instance's D1;
church content crosses between them only through the website contract over
HTTPS (or a same-account service binding when the deployment pins the
instance address).

The public instance must never import from the private repository. The private
repository must operate instances through public contracts rather than private
database access or unpublished application internals.

## Data and security rules

- Keep `church_id` checks and composite tenant foreign keys even though the
  deployment boundary is a single church. They remain defense in depth and
  preserve explicit domain ownership.
- `instance_metadata` is the singleton portable installation identity. Do not
  use a Cloudflare account ID, Worker name, D1 ID, or control-plane customer ID
  as the portable instance ID.
- Never put Cloudflare credentials, management private keys, Access JWTs,
  production exports, donor data, or member data in source control or logs.
- Management capabilities are deny-by-default, independently revocable, and
  audited. Infrastructure deployment credentials are separate from instance
  management credentials.
- D1 is authoritative. R2 objects require D1 authorization metadata. Durable
  Objects coordinate realtime state and do not become the business record.
- Keep browser state out of authorization decisions. Validate input and use
  prepared D1 statements.
- The public website contract (`/api/website/v1`) never reads identity and
  returns only published, allowlisted fields. Adding a field there is a public
  disclosure; review it like one.

## Working here

- Before changing the system shape, read `README.md`, `docs/architecture.md`
  and `docs/repository-strategy.md`. `docs/handover.md` says where a normal
  feature change starts. Read `docs/management-protocol.md` for management
  changes and `docs/ui-design-system.md` for UI work. Folder rules live in
  `apps/instance/src/AGENTS.md` and `apps/instance/worker/AGENTS.md`.
- Cloudflare work follows the shared Cloudflare preferences. Here,
  `pnpm cf-typegen` regenerates binding types after a Wrangler change, and the
  instance's background delivery goes through its outbox Queue.
- Run `pnpm verify` before handing off a code change; CI runs the same on every
  pull request. Its task list in `package.json` is authoritative.
- Tagged releases and management-protocol packages follow `docs/releases.md`.
  The private repository must pin a published artifact and checksum; it must
  not consume a relative checkout or an unpublished public branch.
- Any change to ownership, deployment topology, management trust, repository
  boundaries, portability, authentication, or data custody requires an ADR in
  `docs/adr`.

## Shared guidance

If the Core7 Way MCP server is available, start each task with its `context`
tool using project `fellowship42` and a short, non-sensitive description.
Use `get` with the returned revision for relevant guides and Skills. Refresh
context if the revision changes. This project's instructions take precedence.
If Way is unavailable, continue with this guide.
