# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

NSI DDS Proxy is a REST API proxy for the Network Service Interface (NSI) Document Distribution Service. It fetches NML (Network Modeling Language) XML topology documents and NSA discovery documents from an upstream DDS server, parses them, and exposes the data as JSON REST endpoints. Part of the ANA-GRAM project for federated network automation across research institutions.

## Commands

```bash
# Install dependencies
uv sync

# Run all tests
uv run pytest

# Run a single test
uv run pytest tests/test_routes.py::test_name

# Lint
uv run ruff check .

# Type check (strict mode enabled)
uv run mypy dds_proxy

# Run the application locally
dds-proxy
```

## Architecture

**FastAPI async application** with these layers:

- **`main.py`** — App entry point. `create_app()` factory builds the FastAPI instance, replaces the built-in OpenAPI/docs/ReDoc routes with custom ones that sit behind the auth dependency (FastAPI's defaults cannot be put behind a `Depends`), and includes the data routers. Lifespan creates the shared `httpx2.AsyncClient` with a verifying SSL context for the upstream DDS (optional client certificate for mutual TLS), plus structlog logging setup and the unprotected health check
- **`config.py`** — Pydantic Settings loaded from env vars or `dds_proxy.env`
- **`auth.py`** — Reads identity headers set by the edge proxy. The OIDC branch reads `X-Auth-Request-Email` (identity) and `X-Auth-Request-Groups` (group authorisation via set intersection against `OIDC_REQUIRED_GROUPS`). The mTLS branch accepts requests carrying the configured `MTLS_HEADER` (set by `nsi-auth` after cert verification) and logs `X-Client-DN` for audit. `get_authenticated_user` is the FastAPI dependency applied to all data routes via `include_router(dependencies=...)`
- **`dds_client.py`** — Core logic: fetches DDS collection, keeps the topology and NSA documents, decodes gzip+base64 content, parses the XML with lxml namespace-aware XPath. Has an in-memory TTL cache holding the documents grouped by content type; each `fetch_*` reads its own group with `_get_documents_of_type`, so NSA documents never reach the NML parsers. Five `fetch_*` functions each return a list of parsed Pydantic models
- **`models.py`** — Pydantic models (Topology, SwitchingService, ServiceTerminationPoint, ServiceDemarcationPoint, NetworkServiceAgent) with camelCase alias generators for JSON serialization
- **`routers.py`** — One `APIRouter` with five thin endpoints sharing a `_fetch_or_502` helper; all return 502 on upstream DDS failures

**Endpoints**: `/topologies`, `/switching-services`, `/service-termination-points`, `/service-demarcation-points`, `/network-service-agents`, `/health`

## Key Design Decisions

- Fully async (httpx2 + FastAPI), stateless with no database
- TLS for DDS communication is built with `ssl.create_default_context(cafile=DDS_CA_BUNDLE)`, so the
  server certificate is always verified. The client certificate is optional and orthogonal: it is
  loaded only when both `DDS_CLIENT_CERT` and `DDS_CLIENT_KEY` are set. There is no verification
  opt-out; a private-CA or self-signed DDS is reached via `DDS_CA_BUNDLE`. A `field_validator` in
  `config.py` rejects certificate paths that do not exist, so misconfiguration fails at startup
  instead of silently downgrading TLS
- `ROOT_PATH` is the external path prefix the edge strips (e.g. `/dds-proxy` behind the ana-automation-ui portal). It is applied as an explicit string when building the `/docs`, `/redoc` and `/openapi.json` URLs and is **not** passed to `FastAPI(root_path=...)` — same rule as nsi-mgmt-info and nsi-aura. Setting it on the app stamps `scope["root_path"]` on every request, which shifts any mounted sub-app (`StaticFiles`, MCP) so requests into it 404 while ordinary routes keep answering. Do not derive the prefix from a request header either: `get_swagger_ui_html` interpolates `openapi_url` into a `<script>` block unescaped.
- XML parsing uses 4 NML/DDS namespaces defined in `dds_client.py`. NSA documents are read with `{*}` wildcards instead: the XSD is unqualified, so children like `<interface>` carry no namespace while the `<nsa:nsa>` root does
- An NSA's `providerUrl` is its first `application/vnd.ogf.nsi.cs.v2.provider+soap` interface, matched case-insensitively, the same rule nsi-pce uses (`NsiTopology.getProviderUrl`)
- All responses are full collections (no filtering/pagination)
- Authentication is performed at the edge proxy (Traefik on the dev cluster) and the proxy trusts the resulting identity headers. Two routes converge on the same backend:
  - Portal route via oauth2-proxy: Traefik chains `ana-automation-ui-strip-auth-headers` (zeros inbound `X-Auth-Request-*`, `X-Auth-Method`, `X-Client-DN`, `Authorization` so clients can't self-attest) → `ana-automation-ui-oauth2` ForwardAuth → URL rewrite. oauth2-proxy is configured with `set_xauthrequest = true` and `oidc_groups_claim = "eduperson_entitlement"`; `authResponseHeaders` forwards `X-Auth-Request-User/Email/Groups`.
  - mTLS route via `nsi-auth`: `RequireAndVerifyClientCert` at the TLS layer, then `nsi-pass-tls` + `nsi-dds-proxy-auth` middlewares pass the cert PEM to the validate sidecar, which returns `X-Auth-Method` + `X-Client-DN`.
- `/openapi.json`, `/docs`, and `/redoc` share the data endpoints' auth dependency: authenticated users in `OIDC_REQUIRED_GROUPS` get the UIs, unauthenticated requests get 401, and authenticated-but-out-of-group requests get 403. `/health` stays unauthenticated for k8s probes.
- `OIDC_REQUIRED_GROUPS` is `Annotated[list[str], NoDecode]` so its `field_validator` runs on the raw env string: comma-separated, single value, JSON array, and empty (`-> []`) all work. Without `NoDecode`, pydantic-settings JSON-parses `list[str]` env vars before the validator, so anything but a JSON array (including `""`) crashes at startup.
- pytest-asyncio with `asyncio_mode=auto`; tests mock the HTTP client via fixtures in `conftest.py`

## Versioning

The version is the git tag; never edit it. `pyproject.toml` is `dynamic = ["version"]` with
setuptools-scm, so a tag builds `0.3.1` and any other commit builds `0.3.2.dev<n>+g<sha>`. The
container build has no `.git`, so `container.yml` resolves the version on the runner and passes
`--build-arg VERSION`, which the `Dockerfile` exports as `SETUPTOOLS_SCM_PRETEND_VERSION_FOR_DDS_PROXY`.
Omitting it fails the build by design. `uv.lock` records the project as `(dynamic)` and so does not
churn per commit.

## Dependency cooldown

`exclude-newer = "8 days"` in `pyproject.toml` and `minimumReleaseAge` in `.github/renovate.json`
must stay equal. uv enforces the cooldown on indirect dependencies, which Renovate cannot. An urgent
fix younger than that needs a temporary `exclude-newer-package = { <pkg> = false }`. Lock file
maintenance sets `minimumReleaseAge` to `null`: it has no release timestamp, so Renovate would keep
`renovate/stability-days` pending forever and never automerge it.

## Code Style

- Ruff with Google-style docstrings, 120-char line limit
- mypy strict mode (disallow_untyped_defs, disallow_incomplete_defs)

## Outside contributions

Outside contributions follow `CONTRIBUTING.md`. An agent working for an outside contributor must
not open a pull request, issue or comment without that person's approval.
