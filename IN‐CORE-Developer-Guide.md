Where to start when developing for IN-CORE: working on an IN-CORE client or service, **or building your own client**. Everything talks to the same REST services.

- Per-repo setup, run and test steps: [IN‐CORE Developer Setup](https://github.com/IN-CORE/IN-CORE/wiki/IN%E2%80%90CORE-Developer-Setup)
- Process (GitFlow, branches, PRs, CLA): [CONTRIBUTING.md](https://github.com/IN-CORE/IN-CORE/blob/main/CONTRIBUTING.md)
- Scientists writing notebooks or analyses: [Development Guides](https://tools.in-core.org/doc/incore/dev_guides.html) in the IN-CORE manual

## Contents

- [Before you start](#before-you-start)
- [Pick a backend](#pick-a-backend)
- [CORS (browser clients only)](#cors-browser-clients-only)
- [Build your own client](#build-your-own-client)
- [Web clients against local services](#web-clients-against-local-services)
- [Seed data for local services](#seed-data-for-local-services)
- [incore-services in IntelliJ](#incore-services-in-intellij)
- [incore-playbook](#incore-playbook)

---

## Before you start

Discuss your idea/contribution with the community on [Slack](https://in-core.slack.com) (`#developer`) or [GitHub Discussions](https://github.com/orgs/IN-CORE/discussions).
Can't? Email incore-dev@lists.illinois.edu — we'll tell you the next steps, including access to the dev environment.

## Pick a backend

| Backend | URL | Auth | When |
|---------|-----|------|------|
| Dev (shared) | `https://dev.in-core.org` | Keycloak, approved account | Default for client work |
| Prod | `https://tools.in-core.org` | Keycloak | Scripts/backends only (see [CORS](#cors-browser-clients-only)) |
| Local | `http://localhost:8080` | `x-auth-*` headers, no Keycloak | Changing services, offline work |

Web clients read the backend from `INCORE_REMOTE_HOSTNAME`. pyincore: `IncoreClient("<url>")`.

Dev data is shared and may be reset — don't rely on it persisting.

## CORS (browser clients only)

Scripts, notebooks, pyincore and curl are **not** affected.

| Backend | Policy |
|---------|--------|
| **Prod** | Accepts browser requests only from IN-CORE's own web apps; third-party origins (incl. `localhost`) are not added. Shipping a web client against prod? Call IN-CORE from your own backend/proxy (server-to-server has no CORS). |
| **Dev** | `http://localhost:3000` and `:5000` are allowed. Need another origin? See [Before you start](#before-you-start). |
| **Your own services** | Set `SERVICES_ALLOW_ORIGIN` (comma-separated), `SERVICES_ALLOW_METHODS`, `SERVICES_ALLOW_HEADERS` on every service. Helm: `cors.origin` / `cors.methods` / `cors.headers` (see `values-incore-dev.yaml` in [incore-helm](https://github.com/IN-CORE/incore-helm)). |

> Always set `SERVICES_ALLOW_ORIGIN` when running incore-services yourself. If unset, any browser request (it sends an `Origin` header) fails with a server error.

Local example:

```bash
export SERVICES_ALLOW_ORIGIN=http://localhost:3000
export SERVICES_ALLOW_METHODS=GET,POST,DELETE,PUT,PATCH,OPTIONS
export SERVICES_ALLOW_HEADERS=authorization,content-type,accept
```

## Build your own client

**Endpoints** (`<host>` = `https://dev.in-core.org` or `https://tools.in-core.org`)

| Service | Base URL | Examples |
|---------|----------|----------|
| Data | `<host>/data/api` | `/datasets`, `/datasets/{id}/blob` |
| Hazard | `<host>/hazard/api` | `/earthquakes`, `/tornadoes`, `/hurricanes`, `/hurricaneWindfields`, `/floods`, `/tsunamis` |
| DFR3 | `<host>/dfr3/api` | `/fragilities`, `/mappings`, `/repairs`, `/restorations` |
| Space | `<host>/space/api` | `/spaces` |
| Semantics | `<host>/semantics/api` | `/types` |
| Project | `<host>/project/api` | `/projects` |

Full reference (Swagger): https://tools.in-core.org/doc/api/

**Auth** — Keycloak realm `In-core`, client `react-auth`:

```bash
TOKEN=$(curl -s -X POST https://dev.in-core.org/auth/realms/In-core/protocol/openid-connect/token \
  -d grant_type=password -d client_id=react-auth \
  -d username="$INCORE_USER" -d password="$INCORE_PW" | jq -r .access_token)

curl -H "Authorization: Bearer $TOKEN" "https://dev.in-core.org/data/api/datasets?limit=5"
```

| Client type | How to authenticate |
|-------------|---------------------|
| Script / backend service | Password grant above, or use pyincore (`IncoreClient` + `DataService`, `HazardService`, …) as an SDK |
| Browser app (SPA) | OIDC auth-code + PKCE (e.g. `keycloak-js`, `oidc-client-ts`; see `incore-studio/src/app.config.js`). Redirect URI must be registered — see [Before you start](#before-you-start). |

**Steps**

1. Get dev access ([Before you start](#before-you-start)).
2. Prototype against dev with the token flow above.
3. GET works for public data; POST/DELETE create resources owned by your user.
4. Going to prod: browser apps go through your own backend/proxy (see [CORS](#cors-browser-clients-only)); register your redirect URI for login; switch `<host>` to `https://tools.in-core.org`.

## Web clients against local services

Local services have no Keycloak in front and trust identity headers:

```
x-auth-userinfo:  {"preferred_username": "incrtest"}
x-auth-usergroup: {"groups": ["incore_ncsa"]}
```

pyincore sets them for you: `IncoreClient(service_url="http://localhost:8080", local=True, username="incrtest", usergroups=["incore_ncsa"])`.

Web clients (incore-ui, Studio, Playbook) instead log in via Keycloak at `<INCORE_REMOTE_HOSTNAME>/auth` and send a Bearer token. Put a proxy in front that serves `/auth` and turns the token into `x-auth-*` headers via [incore-auth](https://github.com/IN-CORE/incore-auth), same as deployed envs:

| Piece | Setting |
|-------|---------|
| Proxy (e.g. Traefik) on `:8000` | `/auth` → Keycloak; `/data`, `/dfr3`, `/hazard`, `/space`, `/semantics`, `/project` → `localhost:8080` with forward-auth |
| incore-auth | Forward-auth target; returns `x-auth-userinfo`, `x-auth-usergroup` (see `templates/middleware.yaml` in [incore-helm](https://github.com/IN-CORE/incore-helm)) |
| Web client | `INCORE_REMOTE_HOSTNAME=http://localhost:8000` |

Pick a Keycloak:

| Option | Keycloak | incore-auth `KEYCLOAK_URL` | Notes |
|--------|----------|----------------------------|-------|
| a. Local | Container with realm imported from `keycloak-incore-realm.json` ([incore-helm](https://github.com/IN-CORE/incore-helm)) | `http://localhost:<kc-port>/auth/realms/In-core/` | Fully offline; create your own test users |
| b. Dev | Proxy `/auth` → `https://dev.in-core.org/auth` | `https://dev.in-core.org/auth/realms/In-core/` | Needs dev access; your dev account logs in |

GeoServer (map layers) and DataWolf (Studio workflows) are optional; without them those features won't work.

## Seed data for local services

Local MongoDB starts empty. For starter datasets, fragility curves, mappings and hazards, talk to the IN-CORE devs: [Slack](https://in-core.slack.com) `#developer` or incore-dev@lists.illinois.edu.

## incore-services in IntelliJ

1. **Open** `incore-services/server` (folder with `settings.gradle`) → trust Gradle project.
2. *Settings → Build Tools → Gradle*: Gradle JVM = JDK 11.
3. Run config: *Gradle* → task `farmRun`, add env vars (`*_MONGODB_URI`, `DATA_REPO_DATA_DIR`, `SERVICES_ALLOW_*`, …; see [Developer Setup](https://github.com/IN-CORE/IN-CORE/wiki/IN%E2%80%90CORE-Developer-Setup#incore-services)).
4. Debug: run `farmDebug` (or `appDebug` per service), then *Remote JVM Debug* attach to port `5005`.

## incore-playbook

Library (`@in-core/incore-playbook`) used by the testbed apps: [Joplin](https://github.com/IN-CORE/Joplin-Playbook) · [Galveston](https://github.com/IN-CORE/Galveston-Playbook) · [SLC](https://github.com/IN-CORE/SLC-Playbook).

```bash
git clone https://github.com/IN-CORE/incore-playbook.git && cd incore-playbook
npm install && pre-commit install
yarn link                                   # register local library

cd .. && git clone https://github.com/IN-CORE/Joplin-Playbook.git && cd Joplin-Playbook
npm install && yarn link incore-playbook    # use your local library
export INCORE_REMOTE_HOSTNAME=https://dev.in-core.org && npm start
```

> `npm run start:dev` in the playbook repos still points to the retired `incore-dev.ncsa.illinois.edu` — use the `export` above.

Build `npm run build` · Test `npm run test:headless` · Lint `npm run lint`. Releasing: publish `@in-core/incore-playbook`, then bump the dependency in each testbed app.
