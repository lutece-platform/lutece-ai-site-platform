# Lutece AI platform — demo site

Lutece 8 site embedding [plugin-platform](https://github.com/lutece-platform/lutece-ai-plugin-platform) (bots, pipelines, RAG, vision, observability). Bootable with one Docker command.

## Stack

| Service          | Image                                                | Port  | Role                                        |
| ---------------- | ---------------------------------------------------- | ----- | ------------------------------------------- |
| `mariadb`        | `mariadb:11`                                         | 3307  | Lutece database                             |
| `db-patch`       | `mariadb:11` (one-shot)                              | —     | Functional seed (admin, roles, demo data)   |
| `elasticsearch`  | `elasticsearch:8.16.1`                               | 9200  | RAG vector store                            |
| `otel-collector` | `otel/opentelemetry-collector-contrib:0.115.1`       | 4317  | Receives OTLP traces, forwards to Jaeger    |
| `jaeger`         | `jaegertracing/all-in-one:1.76.0`                    | 16686 | Trace UI                                    |
| `liberty`        | `openliberty/open-liberty:full-java21-openj9-ubi-minimal` | 9090 | Lutece site (Jakarta EE 10)            |

The database schema is created at Liberty startup by `plugin-liquibase`

## Boot

```bash
# 0. Provider credentials (optional — the stack boots without them)
cp .env.example .env   # then fill in your Azure endpoints + API keys

# 1. Start everything — Docker is the only prerequisite.
#    `webapp-build` (one-shot) builds the exploded webapp with Maven (dependencies
#    pulled from the Lutece repositories, cached in the m2-cache volume), then
#    `plugins-init` activates every discovered plugin, then Liberty starts.
docker compose up -d
docker compose logs -f liberty
```

## Access

| | URL | Credentials |
|---|---|---|
| Front office | http://localhost:9090/lutece/ | — |
| FO login | http://localhost:9090/lutece/jsp/site/Portal.jsp?page=mylutece&action=login | `test` / `testtest` |
| Back office | http://localhost:9090/lutece/jsp/admin/AdminLogin.jsp | `admin` / `adminadmin01` |
| Jaeger UI | http://localhost:16686 | — |
| Elasticsearch | http://localhost:9200 | — |

## AI providers (LLM + embeddings)

The `db-patch` seed registers two default **Azure** providers, reading endpoints and API keys from `.env`:

| Role | Seeded provider | Vendor | Deployment | Env vars |
|---|---|---|---|---|
| LLM | `Claude Haiku Azure (default LLM)` | `anthropic` | `claude-haiku-4-5` | `AZURE_LLM_ENDPOINT`, `AZURE_LLM_API_KEY` |
| Embeddings | `Azure Embed ada-002 (default embeddings)` | `azure_openai` | `text-embedding-ada-002` | `AZURE_EMBED_ENDPOINT`, `AZURE_EMBED_API_KEY` |

No `.env`? The providers are seeded with placeholders — set real values later in the BO (`Plugins → Platform → Manage Providers`), no rebuild needed.

## Seeded demo data

`db-patch` is idempotent and seeds: a demo client (API key `pk_test_demo_client_key_change_me`, stored as SHA-256), a demo bot wired to the Azure providers, a dataset, a vision wrapper, a decision tree, a one-LLM-node pipeline, and active subscriptions on all of them.

A `platform_admin` RBAC role (wildcard on the 8 platform resource types: `BOT`, `DATASET`, `DECISION_TREE`, `MODEL`, `PIPELINE`, `VISION`, `PLATFORM_CLIENT`, `PLATFORM_OBSERVABILITY`) is attached to both the BO `admin` and the FO `test` accounts.

## Externalized configuration

`plugin-platform` reads its config through MicroProfile `@ConfigProperty` (Elasticsearch, OpenTelemetry, SSE caps). Everything lives in **`src/main/liberty/config/server.env`** — edit and `docker compose restart liberty`.

## Rebuild after a plugin change

```bash
mvn -f ../lutece-ai-plugin-platform/pom.xml clean install -Dmaven.test.skip=true
mvn clean lutece:exploded
docker compose restart liberty
```

## Full reset

```bash
docker compose down -v
```

Destroys MariaDB + Elasticsearch volumes; the DB is re-created and re-seeded on the next `up`.

## Auth modules commented out in pom.xml

Require external infrastructure — re-enable for production:

- `plugin-oauth2`, `module-mylutece-oauth2` — external OAuth2 IdP
- `plugin-adminauthenticationwsso` — WSSO server; also CDI-wired via `@Named`, so it stays active even when disabled in `plugins.dat` — hence its removal from the pom
- `plugin-apimanager`, `module-rest-healthcheck` — no published v8 version yet
