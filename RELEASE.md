# 2.7.2

_2026_12_02_

Failover checks that the input fits the backup flavor, and fallback and
failover links stay inside their service. Follow-up fixes on failover and
the reduce step, frontend images on Node 26.

Upgrade notes:

- No migration. Existing flavor links are not checked or changed.
- Creating or updating a flavor now returns 400 when its `fallback_flavor_id`
  or `failover_flavor_id` is a flavor of another service, or when the failover
  chain loops.

## Failover (#31, #33)

- Before switching, the input is checked against the failover flavor with the
  same token count as dispatch (`app/services/context_check.py`). If it doesn't
  fit, the flavor's fallback is used when it fits, otherwise the next flavor of
  the failover chain. Each skipped flavor is logged with the reason and counts
  toward `max_failover_depth`. If nothing fits, the job fails with the original
  error.
- Fallback and failover flavors must be in the same service, on every path
  that sets them (flavor create and update, flavors nested in a service).
- `PATCH` of a flavor refuses a failover chain that loops. A flavor with
  failover off ends the chain, in the check, in the chain preview of
  `validate-failover` and at runtime.

## Follow-ups (#34)

- Reading a job status during a failover no longer raises `KeyError` (the
  failover progress has no turn counts), so the status is returned.
- Reduce step: the reduce prompt is loaded from `prompt_reduce_content`,
  linked or inline. A flavor with inline reduce content used to run every
  iterative pass, then fail with `'NoneType' object has no attribute
  'format'`. With no reduce prompt at all, the step is skipped with a warning.
- Flavor wizard: API errors (same-service or cycle checks) are shown in a
  toast instead of leaving the dialog open without a message.
- `_normalize_scopes` is a plain `@staticmethod` (broke on Python 3.13; the
  image runs 3.12).

## Frontend (#35)

- Docker images and CI build on Node 26 LTS.

---

# 2.7.1

_2026_10_05_

Failover to a backup flavor works again, and CI on `next` is green.

Upgrade notes:

- No migration.
- SQLAlchemy is capped to `<2.1`. Images stay on 2.0.x, as in 2.7.0.

## Failover (#28, #29)

Every failover failed with the original error, as if no failover was
configured: building the backup task read `Model` fields that don't exist
(`max_output_tokens`, `max_context_length`) and sent the model display name
instead of `model_identifier`.

- `backendParams` is built by one helper (`app/services/task_params.py`) for
  both dispatch paths and for failover. Failover now takes the model id,
  limits, tokenizer and chunking settings from the backup flavor.
- Failover also takes all prompts from the backup flavor (system, user,
  reduce, extraction, categorization) and its `fields`.
- A `temperature` / `top_p` passed to `/run` is kept after failover.

## CI (#30, #32)

- ruff pinned to 0.12.0, the 11 errors added since July fixed.
- `test_service_metadata.py` skipped on SQLite like the other DB-backed tests.

---

# 2.7.0

_2026_09_24_

Meeting summaries get a new catalog of five services with rich DOCX templates,
template rendering becomes pluggable (tables, repeated rows, mind maps), the
admin controls the order of the service list, and the flavor system prompt is
finally sent to the model.

Upgrade notes:

- Migration 012 (`services.display_order`). Existing services get 100.
- New Python dependency: Pillow (mind map rendering).
- Seeding at API start no longer overwrites anything. The new catalog prompts
  and templates are added, existing prompts, templates and services are left
  as they are. The catalog services are only created when a model is named
  with `SEED_CATALOG_MODEL` (or `python -m app.seeds.base_seed --catalog <model>`).
- To make "Compte rendu" the first summary offered by LinTO Studio and Meet,
  give it position 0 (the seeded catalog does it) and leave the other services
  at 100 or higher.

## Meeting catalog

Five services built for video-conference meetings, one flavor and one template
each, written for mistral-small and in French:

| Service | Position | Content |
|---|---|---|
| Compte rendu | 0 | Full minutes: summary, participants, topics, decisions, proposals, actions, figures, discussion, open points |
| Points clés | 10 | One-page brief: takeaways, decisions, actions |
| Tableau de suivi | 20 | Minutes as a follow-up table (topic, discussion, outcome, owner) with status pictograms |
| Brief commercial | 30 | Customer meeting: context, needs, objections, budget and timing, next steps |
| Note technique | 40 | Technical meeting: architecture, choices and their reasons, risks, tasks |

- The prompts share the same rules: participants are the speakers of the
  transcript, never the people only mentioned; nothing invented; figures and
  deadlines kept as said; a proposal is not a decision; answer in the language
  of the meeting; plain Markdown, no code fence, no text around the document.
- All five use a shared extraction prompt (`linto-extraction-champs`) that fills
  the template placeholders from the generated summary: lists as JSON objects,
  explicit default values, no invention.
- Each service ships its DOCX template (`templates/default/linto-*.docx`):
  infographic header (title, key figures, participants, decisions, actions,
  mind map depending on the template) above `{{output}}`, Inter fonts embedded
  (SIL OFL, `templates/assets/fonts`). The templates are generated by
  `scripts/templates/*.py` and checked by `scripts/templates/check_docx.py`.
  Their description is the text LinTO Studio shows in the export menu.
- The service description is short ("Compte rendu", "Points clés"...) since
  LinTO Studio uses it as the tab label.

## Seeding

- `app.seeds.base_seed` adds the catalog prompts and templates at every API
  start and never modifies an existing row. A prompt whose content differs from
  the seed is kept (`--update-prompts` overwrites library prompts on purpose).
- `--catalog <model_identifier>` or `SEED_CATALOG_MODEL` creates the missing
  catalog services, flavors and template links on an existing model. Existing
  services are left untouched. A missing model logs an error instead of failing
  the whole seed.
- Catalog definitions live in `seeds/prompts/linto-*` (manifest and prompt
  text) and `seeds/services/*` (manifest: position, flavor parameters, prompts
  and template), documented in `seeds/README.md`.

## Service order

- `display_order` on services (migration 012, 0 to 100000, default 100).
  `GET /services` sorts by ascending position, then newest first. LinTO Studio
  shows its tabs in that order with no change on its side, and a client that
  takes the first service gets the one the admin put first.
- Editable through the API (create and update) and on the admin service form
  ("Position dans la liste").

## Template renderers

Rendering features a template opts into are now plugins, one module each under
`app/services/template_renderers`, registered with `@register` and discovered
automatically. Each plugin declares its trigger in the template, what it
expects from the service prompt and what to write in the placeholder
instruction. `docs/TEMPLATE_RENDERERS.md` is generated from that registry.

Two families:

- Output renderers act on `{{output}}`:
  - `output_tables`: Markdown tables of the output get a real table style,
    column widths, alignment and coloured status symbols.
  - `hidden_sections`: sections of the output read by the extraction but not
    printed in the document (e.g. meeting data used by the header).
- Placeholder renderers act on the extracted values:
  - `repeated_rows`: a table row with `{{list.field}}` placeholders is repeated
    once per extracted object (actions, decisions, figures...).
  - `rich_values`: a multi-line value alone in its paragraph becomes bullets,
    `**bold**` pairs are rendered in any paragraph, repeated rows included.
  - `mindmap`: a `{{mindmap_...}}` placeholder alone in its paragraph or cell
    is extracted as an indented outline and drawn as a mind map image (central
    topic, coloured branches, details), sized to the page or the cell.

The extraction run by the worker at the end of a job now goes through the same
renderers as the export, so list and mind map fields are requested in the
right format in both paths.

## PDF export

- `pdf_lock` on job PDF export: sets PDF permissions (no editing, no copying,
  printing allowed) with a random, discarded permission password. Honoured by
  most readers, ignored by converters.
- `pdf_footer_note`: small centered line added to every page footer (200
  characters max).

## Fixes

- The flavor system prompt was never sent when the flavor also had a user
  prompt: the backend loaded one or the other, so single-pass, iterative and
  reduce calls ran without it. Both are now sent, and the system prompt counts
  in the token budget. A flavor with only a system prompt keeps using it as the
  template.
- A code fence wrapping the whole LLM answer (```` ```markdown ```` ... ```` ``` ````)
  is removed before the result is stored, so LinTO Studio no longer shows raw
  Markdown in its editor.
- Services `metadata` (e.g. the icon shown by LinTO Studio and Meet) was
  dropped on create and update: the API field never reached the
  `service_metadata` column.
- Admin: pages mounted before the runtime config was loaded ran their queries
  with an unconfigured API client, the query stayed paused and lists such as
  Services showed empty. The app now renders once the config is known.
- Admin: extracted template fields with no translation (`titre`,
  `mindmap_sujets`...) raised a missing message error in the console for each
  field; they now show a readable label from their name.

## Cleanup

Removed code that nothing imported or called: the unused
`metadata_extraction_service` (duplicate of the export and worker extraction),
13 unused functions and 4 unused schemas.

---

# 2.6.0

_2026_09_18_

Services get usage scopes, document templates get an owner and an icon, and
the per-service template listing used by LinTO Studio no longer leaks personal
templates.

- `scopes` on services (migration 011): the client products a service is
  listed for (`linto` for LinTO Studio, `meet`, `twake`...), orthogonal to the
  access lists that say who may use it. Existing services get `linto`.
  `GET /services?scope=linto` returns only the services listed for that scope;
  the admin edits the scopes on the service form and sees them in the list.

- `owner_user_id` on document templates (migration 009, backfilled from the
  legacy `user_id`): the uploader keeps ownership when the template is opened
  to the organization and back. Upload accepts `owner_user_id` and `service_id`
  (links the new template to that service).
- Personal templates (users listed in `allowed_user_ids`) were visible to the
  whole organization they were uploaded from, both in `GET /document-templates`
  and `GET /services/{id}/templates`. They are now visible to the listed users
  and to their owner only.
- `GET /services/{id}/templates` keeps the global default template when the
  admin linked none (user uploads no longer hide the standard layout), returns
  the caller's own templates, and orders system, organization, then personal.
- `icon` on document templates (migration 010): Phosphor icon name shown on the
  LinTO Studio template card, picked in the admin when uploading or editing a
  template (14 pictograms, previewed in the list).
- Fix provider failover: it never worked. On a failoverable error (e.g. a 429
  rate-limit from the upstream provider) the failover flavor's provider was read
  as `flavor.provider` (no such relationship) with fields `api_key`/`api_url`,
  so building the failover task raised AttributeError and the original error was
  surfaced to the user instead of routing to the backup provider. Now read via
  `flavor.model.provider`, decrypt `api_key_encrypted`, use `api_base_url`, and
  update `backend`, matching the dispatch path.

---

# 2.5.2

_2026_07_04_

Tokenizer resolution can no longer stall or crash a Celery worker, which was
wedging the job queue on closed sites (no HuggingFace egress).

Root cause: `AutoTokenizer.from_pretrained` fetched tokenizer files through the
HF xet CDN, a separate host with no usable timeout. A site that reached
huggingface.co but blackholed the xet CDN hung the fetch until the task time
limit. With prefork + `worker_prefetch_multiplier=1`, the message prefetched
behind a busy child stays unacked and, once past the broker visibility timeout,
is redelivered, so even fresh workers stop taking new tasks.

- Tokenizer resolution is now a single non-hanging, non-raising path: tiktoken /
  disk cache / bundled / bounded download / tiktoken estimate fallback. A job can
  no longer stall or die on tokenizer loading.
- HF xet disabled (`HF_HUB_DISABLE_XET`) plus bounded metadata/download timeouts,
  so a fetch fails fast instead of hanging. `TOKENIZER_DOWNLOAD_TIMEOUT` (default
  30 s) hard-caps a single download.
- Tokenizers baked into the image (`scripts/bake_tokenizers.py`: mistral family
  plus the tiktoken encodings, so the fallback works offline too) resolve with
  zero egress. `TOKENIZER_OFFLINE=1` skips any job-time fetch. Mount-based
  tokenizer dirs keep working unchanged: the writable cache is read first, the
  bundled set is purely additive.
- Celery backstop cut to soft 9 min / hard 10 min (`TASK_SOFT_TIME_LIMIT` /
  `TASK_TIME_LIMIT`), and the Redis broker visibility timeout pinned to 15 min
  (`BROKER_VISIBILITY_TIMEOUT`), kept above the hard limit so an in-flight or
  prefetched message is never redelivered before its task is force-killed.
- Stale/orphaned job cleanup now revokes the Celery task (`terminate=True`) so the
  worker slot is freed, not just the DB row marked failed.
- llm-admin tokenizer selector surfaces bundled/cached tokenizers (offline-ready
  first) and preloads one on demand with clear success/failure feedback.

---

# 2.5.1

_2026_07_02_

Hotfix: guardrails against unresponsive LLM providers. Before this release, a
provider endpoint that accepted the connection but never answered (dead
backend, proxy black-holing the request...) blocked the Celery worker forever:
the job stayed "started" with no error and no log, and the worker never took
another task.

- Explicit timeout on every provider HTTP call (`PROVIDER_REQUEST_TIMEOUT`,
  default 300 s; `PROVIDER_CONNECT_TIMEOUT`, default 10 s). Applies to all
  call paths, including streaming (read timeout between chunks)
- Celery task time limits as last-resort backstop (`TASK_SOFT_TIME_LIMIT`,
  default 90 min; `TASK_TIME_LIMIT`, soft + 5 min): a stuck task now ends as a
  `failed` job with a readable error instead of holding the worker forever
- SDK-internal silent retries disabled: tenacity owns the retry policy and logs
  every attempt (`LLM API retry n/N: <error>`)
- Surface the real provider exception in the job error ("Request timed out"
  instead of tenacity's opaque `RetryError[...]`)
- Debug-friendly logs across the chain:
  - API: `Dispatched job <id>: celery_task_id=... service=... flavor=... model=... provider=...`
  - worker: task start now logs job_id, model and provider URL
  - adapter: `LLM request ->` / `LLM response <- ... in N s (n retries)` /
    `LLM request FAILED` with duration, retry count and error

---

# 2.5.0

_2026_06_26_

- Multi-organization / user scoping for services and templates
  - `services` and `document_templates` can be granted to several organizations and/or users via list-based scoping (`allowed_organization_ids` / `allowed_user_ids`); legacy scalar `organization_id` / `user_id` columns are kept and back-compat-derived so existing clients (LinTO Studio) keep working
  - Service ↔ template links
- Template rework (#25)
  - New `conversation_name` and `organization_name` placeholders
  - Preserve embedded images during placeholder substitution
  - Template export fix
- Configurable logging
  - Selectable log sinks
  - Preserve tracebacks in error logs and stop logging user content
- Service types
  - Single source of truth for service types (drop dead divergent enums)
  - Allow `chat` in the `service_templates` service_type CHECK constraint
- API version 1.0.0 → 1.1.0; admin footer now reads the version from `package.json`
- DB migrations: 006 (chat service template constraint), 007 (job name metadata), 008 (multi-scope + service/template links)
- CI/CD: staging deploy stage, preprod auto-redeploy on `latest-unstable`, deploy SSH host/user moved to Jenkins credentials

---

# 2.3.2

_2026_04_17_

- Localized DOCX/PDF export
  - Add optional `timezone` query parameter to `GET /jobs/{id}/export` (IANA, e.g. `Europe/Paris`) to format `job_date` and `generated_at` placeholders; falls back to UTC on invalid input (#20)
  - Remap htmldocx hard-coded English styleIds (`Heading1`, `ListBullet`, `Title`, …) to the template's actual styleIds via the canonical `<w:name>`; restores look-and-feel on localized Word templates (#21)
- Bug fixes
  - Fix `proxy.ts` TypeScript error after Next.js 16 removed `request.ip`

---

# 2.3.1

_2026_03_11_

- Add access logs with timestamps for API (uvicorn) and frontend (Next.js proxy)
- Add timestamps to Celery worker logs

---

# 2.3.0

_2026_03_10_

- Security remediation
  - Upgrade python-multipart 0.0.16 → 0.0.22 (CVE-2026-24486, CVE-2024-53981)
  - Upgrade fastapi 0.115.3 → 0.115.12 (starlette transitive CVEs)
  - Upgrade next.js >=16.1.5, axios >=1.13.5, transitive deps (rollup, ajv, devalue, lodash)
  - Python runtime 3.11 → 3.12, Node runtime 20 → 22 LTS
  - CORS: default changed from wildcard `*` to mandatory explicit configuration
- Chat usage tracking and cost analytics
- Production DOCX report template (LINAGORA/LinTO branding)
- Bug fixes
  - Fix custom tokenizer input not showing when switching from preset
  - Fix tokenizer HuggingFace repo IDs for Mistral and Llama
  - Strip wrapping code fences from LLM output before DOCX conversion
  - DELETE endpoint for job result versions

---

# 2.2.2

_2026_03_01_

- Chat service type
  - New "chat" service type with system prompt configuration
  - Streaming chat completions endpoint with input validation limits
  - OpenAI adapter `stream_chat()` method with SSE token streaming
  - DB migration and system prompt seed
- API improvements
  - Service type config endpoint (`GET /api/v1/service-types/config/{code}`)
  - Fix flavor deletion URL in frontend API client
  - Sanitized error messages (no internal details leakage)
- Admin UI
  - Hide execute and templates tabs for chat services

---

# 2.2.1

## Patch Release - Real-time Progress Updates (2026-01-12)

### New Features

**Real-time Job Progress via WebSocket**
- Progress updates now published to Redis pub/sub during batch processing
- Clients receive percentage and phase updates (processing, reducing, extracting, categorizing)
- Enables real-time progress display in LinTO Studio frontend

### Changes
- `batch_manager.py`: Added Redis pub/sub publishing in `update_task()` method
- `services.py`: Pass `job_id` and `organization_id` to task data for progress broadcasting
- `celery_app.py`: Added `type: "job_update"` field to Redis messages for LinTO Studio compatibility

---

# 2.2.0

## Feature Release - Job TTL and Export Bug Fixes (2025-12-16)

### New Features

**Job TTL (Time-To-Live)**
- Jobs can now have an expiration date via `expires_at` field
- Flavors support `default_ttl_seconds` configuration to auto-expire jobs
- New endpoint `POST /api/v1/jobs/cleanup-expired` to delete expired jobs
- Frontend UI to configure TTL on service flavors
- Celery task support for automated cleanup

### Bug Fixes

**Version-Aware Export Extraction**
- Fixed: JIT extraction was losing placeholder descriptions when extracting for non-current versions
- Fixed: Template change was not triggering re-extraction (restored `template_changed` logic)
- Fixed: Frontend metadata display now falls back to `version_extractions` when `extracted_metadata` is empty

### Database Changes
- Added `expires_at` column to `jobs` table (nullable timestamp)
- Added `default_ttl_seconds` column to `service_flavors` table (nullable integer)
- Migration: `002_add_job_ttl.py`

### API Changes

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/jobs/cleanup-expired` | POST | Delete all jobs past their expiration date |

### Frontend Changes
- Flavor configuration now includes TTL settings
- Jobs list shows expiration status
- Job detail page shows expiration date

---

# 2.1.0

## Feature Release - User-Scoped Templates and Version-Aware Export (2025-12-14)

### New Features

**User-Scoped Document Templates**
- Templates now support three scope levels: system, organization, and user (personal)
- Users can upload their own DOCX templates via the `/api/v1/document-templates` endpoint
- Hierarchical visibility: users see system templates, org templates, and their personal templates
- Templates can be imported from higher scopes (system -> org -> user)

**Version-Aware Export**
- Export endpoint now supports `version_number` parameter for exporting specific job versions
- Per-version extraction cache: JIT metadata extraction is cached separately per version
- Extraction results stored in `job.result.version_extractions[version_number]`

**Template Scoping API**
- `organization_id` and `user_id` fields accept any string (supports MongoDB ObjectIds)
- GET `/api/v1/document-templates` accepts `organization_id`, `user_id`, and `include_system` filters
- DELETE `/api/v1/document-templates/{id}` with ownership validation

### API Changes

**Document Templates Endpoint**
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/document-templates` | POST | Upload new template (multipart/form-data) |
| `/api/v1/document-templates` | GET | List templates with scope filtering |
| `/api/v1/document-templates/{id}` | GET | Get template details |
| `/api/v1/document-templates/{id}` | PUT | Update template metadata or file |
| `/api/v1/document-templates/{id}` | DELETE | Delete template |
| `/api/v1/document-templates/{id}/placeholders` | GET | Get template placeholders with metadata |
| `/api/v1/document-templates/{id}/download` | GET | Download original DOCX file |
| `/api/v1/document-templates/{id}/import` | POST | Copy template to lower scope |
| `/api/v1/document-templates/{id}/set-default` | POST | Set as default for a service |
| `/api/v1/document-templates/{id}/set-global-default` | POST | Set as global default |

**Export Endpoint Updates**
- `GET /api/v1/jobs/{id}/export/{format}?version_number=N` - Export specific version
- JIT extraction now uses version content when `version_number` specified
- Extraction cache is per-version in `version_extractions`

### Database Changes
- `document_templates` table: `organization_id` and `user_id` changed from UUID to VARCHAR(100)
- Added `scope` computed property: "system", "organization", or "user"

### Integration Notes
- LinTO Studio integration via `/api/publication/*` proxy endpoints
- Template upload forwarded with proper multipart handling
- User ID from JWT payload used for personal template scoping

---

# 2.0.0

## Major Release - Complete Platform Rewrite (2025-12-01)

This release represents a complete rewrite of the LLM Gateway, transforming it from a simple summarization service into a full-featured LLM gateway platform.

### Highlights
- Full database-backed configuration (PostgreSQL replacing Hydra YAML)
- Next.js 16 admin frontend with i18n support (EN/FR)
- Multi-provider LLM support with encrypted credentials
- Real-time job tracking via WebSocket
- Iterative document processing with configurable chunking
- DOCX export with customizable templates

### Architecture Changes
- Replaced Hydra YAML configuration with PostgreSQL database
- Added Alembic migrations for schema management
- Introduced service flavors for model configuration
- Added organization-scoped resource management

### Backend Features
- FastAPI with full async support
- Celery task queue with Redis broker
- Fernet encryption for API keys at rest
- Automatic tokenizer resolution (tiktoken + HuggingFace)
- Orphaned job detection and cleanup
- Retry logic with exponential backoff
- Model health verification with caching

### Frontend Features
- Next.js 16 with App Router
- Server/Client Components architecture
- TailwindCSS + shadcn/ui components
- French/English internationalization
- Real-time job status via WebSocket
- Analytics dashboard with usage metrics

### Processing Modes
- **single_pass**: Direct LLM call for short documents
- **iterative**: Batched processing with rolling context
- **map_reduce**: Iterative + final consolidation pass
- Auto-fallback when context exceeded

### API Surface
- RESTful endpoints for all resources (75+ endpoints)
- WebSocket streaming for job progress
- Swagger/OpenAPI documentation
- Provider model discovery

### Document Features
- DOCX template system with placeholders
- Metadata extraction from LLM output
- Template library with global templates
- PDF export via LibreOffice

### Database Schema
13 tables supporting full CRUD operations:
- organizations, providers, models
- services, service_flavors, service_versions
- prompts, service_templates
- jobs, job_result_versions
- flavor_usage, flavor_presets
- document_templates

---

## Previous Versions

### 1.1.0

- Migrated backend to FastAPI with full async support and WebSocket result streaming
- Replaced local vLLM models with Exaion-hosted models for improved scalability
- Integrated Celery for async task management and status tracking
- Improved sentence parsing using spaCy, with cleaner LLM output and better error handling

### 1.0.0 (Initial)
- Basic summarization service
- Hydra YAML configuration
- Single provider support

### 0.1.0

- mixtral rolling prompt
- cra, cred summarization
