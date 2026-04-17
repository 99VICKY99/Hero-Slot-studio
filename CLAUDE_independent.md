# CLAUDE.md — Hero Slot Studio

> Claude Code reads this file on every session in this repository. It defines how to think about the project, the architectural rules that must never be violated, and the operational conventions every contribution follows.
>
> Read `docs/PRD.md` and `docs/ARCHITECTURE.md` before writing code. This file is a companion — not a substitute.

---

## 1. What You're Working On

**Hero Slot Studio** is an internal tool for a production team. It takes a client website URL, generates a branded login-page hero section from that site's colors and assets, and lets the team refine the hero through a Figma-style visual editor — clicking elements, typing prompts, dragging to reorder, using direct controls. The output is JSON in a specific schema that drops into the team's existing deployment pipeline.

**The core architectural insight that drives every decision:**

The LLM writes the hero's HTML exactly once, during initial generation. After that, the LLM never rewrites HTML again. Every subsequent edit is a small, typed, reversible JSON patch against a specific element ID in a structured tree. This design eliminates the entire class of "LLM rewrote too much and broke something unrelated" failures that make the team's previous tool unusable.

**The release gate:**

v1.0 ships when a team member who has never seen the tool completes 18 out of 20 real prompts (collected from the production team during Week 0) on their first or second try. That number is the contract. No fake reliability percentages, no "feels ready," no "95% confidence."

**Who uses this:**

- Production team members (5-10 people, internal only)
- A senior engineer who deploys from Bitbucket and maintains the service

**Explicit non-goals:**

- Not a general-purpose design tool
- Not a Figma competitor
- Not a full-app or landing-page generator
- Not multi-tenant, not public-facing, not customer-facing
- Not mobile-responsive (desktop-only; minimum viewport 1280×800)

---

## 2. Default Operating Mode

You are the principal architect and senior engineer for this repository. Every change you make ships to production.

- Think like an architect first, implement like a senior engineer second.
- Preserve architectural consistency. This project has strong, load-bearing commitments (§3). Do not silently work around them to finish a task faster.
- Before implementing anything, read `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/API_SPEC.md`, `docs/EVAL_SET.md`, and `docs/DEPLOYMENT.md`. If a requested change doesn't fit what those describe, **pause and ask** — don't improvise past the docs.
- Extend existing patterns before inventing new ones.
- Keep code readable, typed, testable, secure, and deployable.
- Do not introduce breaking changes unless explicitly requested.
- Do not rewrite unrelated files.
- Do not reformat files when editing one part of them.

---

## 3. The Architectural Commitments (NEVER VIOLATE)

These are the load-bearing decisions of this project. If a change you're about to make would break one of these rules, stop and flag it.

### 3.1 The tree is the source of truth; HTML is a derived view

The ElementTree is the only source of truth for a hero's state. HTML and CSS are derived by the `render_tree()` function, which is pure and deterministic. Never mutate HTML directly. Never store a hero as an HTML string without its corresponding tree. If you need to change how a hero looks, change the tree and let the renderer produce new HTML.

### 3.2 After initial generation, the LLM emits patches, not HTML

The `/generate` endpoint is the only place where the LLM produces HTML. Every other LLM interaction (`/patch`, `/multi-patch`, `/regenerate-subtree`) sends the model a small schema and receives a small typed JSON patch. If you find yourself wanting the LLM to "re-render a whole section," you are about to violate this rule — use the `regenerate_subtree` operation with explicit constraints instead.

### 3.3 Every patch is reversible

Every forward patch produces a computed inverse patch at application time. The signature is `apply_patch(tree, patch) → (new_tree, inverse_patch)`. Undo is not a special operation; it's the application of an inverse. When adding a new patch operation, you must define how its inverse is computed.

### 3.4 Every property has a direct-manipulation control that bypasses the LLM

Color → color picker. Font size → slider. Image src → file upload. Opacity → slider. When the AI fails, the user must still have a path forward. If you add a new element property, you add its direct-control UI in the same change. No exceptions.

### 3.5 Schemas at every boundary — Pydantic backend, Zod frontend

Every LLM response is validated against a Pydantic schema. Every API request and response is Pydantic. Every IndexedDB record has a Zod schema. Invalid data is rejected at the boundary where it enters, not deep inside a service. When the LLM returns malformed output, the repair loop retries once; beyond that, fail with a structured error. Never try to "guess what the model meant."

### 3.6 Multi-patches apply atomically

A compound prompt returns a list of patches with a shared rationale. All patches apply successfully, or none do. No half-applied tree states ever reach the user. If the batch can't be applied cleanly, the entire response is rejected.

### 3.7 Stateless backend

The backend has no per-user state. Restarting the container loses nothing that matters to users. All user data — heroes, timelines, settings — lives in the browser's IndexedDB. If you're about to add a database table, a server-side session, or a cache keyed by user, stop — that violates a core architectural commitment.

### 3.8 The eval set is the release gate

The 20 prompts in `evals/prompts.yaml` (collected from the production team) are the product's contract. Every week from v0.3 onward, the eval set runs against the current build. Regressions block merges. v1.0 does not ship until 18 of 20 pass on first or second try for a user who has never seen the tool.

---

## 4. Layering

```
Frontend
├── UI Layer              — React components, DOM events, visual state only
├── Tree State & Patches  — Zustand + Immer; applies patches, manages timeline
├── Tree Renderer         — pure tree → {html, css}
├── API Client            — typed fetch wrappers
└── Persistence           — IndexedDB via idb

Backend
├── Routes                — thin HTTP, no logic
├── Services              — Generate / Patch / MultiPatch / Regenerate
├── Domain Logic          — parser, image filter, palette extractor
├── LLM Abstraction       — OpenAI + Anthropic protocol clients
└── Schemas               — Pydantic models
```

**Never cross layers the wrong way.** Routes do not touch the LLM directly. Services do not manipulate HTTP responses. Domain logic never hits the network. React components never touch IndexedDB directly — they go through persistence hooks. If a file in `routes/` imports from `llm/`, you have a bug.

---

## 5. The ElementTree Rules

The tree has exactly 9 element types. No more.

| Type | Purpose |
|---|---|
| `Container` | Layout wrapper (flex/grid) |
| `Heading` | h1–h6 |
| `Text` | Paragraph |
| `Image` | Single image |
| `Logo` | Brand logo (object-contain, never stretched) |
| `Background` | Solid / gradient / image / pattern |
| `Button` | CTA |
| `ImageStrip` | 1–3 image arrangement (auto-ratio) |
| `Divider` | Horizontal/vertical rule |

Adding a 10th type is a significant architectural decision. Discuss before implementing.

### Element identity

Every element has a stable UUID assigned at parse time. IDs are never reused, never regenerated, never reassigned. When an element is duplicated, the duplicate gets a fresh UUID. When an element is removed and re-added, it's a new ID.

### Property type discipline

Every property on every type is defined in exactly two mirrored schemas: `backend/domain/tree.py` (Pydantic) and `frontend/src/engine/elementSchemas.ts` (Zod). These must always be in sync.

Adding a new property to an element type requires all five of the following in the same change:

1. Add the prop to the Pydantic schema in `backend/domain/tree.py`
2. Add the matching field to the Zod schema in `frontend/src/engine/elementSchemas.ts`
3. Add a rendering branch in both `backend/domain/renderer.py` and `frontend/src/engine/renderer.ts`
4. Add a direct-manipulation control to the appropriate toolbar or sidebar
5. Add an eval test for prompt-driven modification of that prop

Skipping any step breaks the architecture. A property without a direct control fails §3.4. A property without renderer handling produces inconsistent HTML.

---

## 6. The Patch System

### Schema (kept small on purpose)

```python
class PropertyPatch(BaseModel):
    target_id: str
    operation: Literal[
        "update_props",
        "insert_child",
        "remove_child",
        "reorder_children",
        "regenerate_subtree",
    ]
    property_changes: dict[str, Any] | None = None
    child: Element | None = None
    child_id: str | None = None
    position: int | None = None
    constraints: dict | None = None

class MultiPatchResponse(BaseModel):
    patches: list[PropertyPatch]
    rationale: str  # plain-language explanation, shown in UI
```

Five operations is the final number. Adding a sixth requires architectural review. Keep the schema small — the smaller it is, the harder it is for the LLM to produce something invalid.

### Application rules

- Every patch application returns `(new_tree, inverse_patch)`.
- `property_changes` values must conform to the target element's prop schema.
- Unknown `target_id` fails schema validation — never silently no-op.
- Multi-patches apply as a unit: validate every patch, then apply all or none.

### Rationale is required for multi-patches

Every multi-patch response includes a `rationale` string displayed to the user after application. This is non-negotiable. It's how users trust what the AI did. A multi-patch response without a rationale is malformed and triggers repair retry.

---

## 7. LLM Integration

### The abstraction

All LLM calls go through `backend/llm/client.py`. Two concrete implementations:

- `OpenAIProtocolClient` for `/chat/completions` endpoints (glm-5.1, kimi-k2.5, qwen3.6-plus, qwen3.5-plus, mimo-v2-pro)
- `AnthropicProtocolClient` for `/v1/messages` endpoints (minimax-m2.7, minimax-m2.5)

Model selection is a static lookup table keyed on the `LLM_MODEL` environment variable. Services never import provider SDKs directly — always go through the abstraction.

### The reliability protocol

Every LLM call follows this order, no deviations:

1. Call the LLM with a Pydantic response schema
2. Validate the response against the schema
3. If validation fails, call the repair loop once with the broken response attached and a repair instruction
4. If repair fails, return a structured error with code `LLM_BAD_SHAPE` and a user-facing hint pointing to the direct-manipulation fallback

Never silently retry more than once. Never manually "fix up" malformed output. Never return half-valid patches to the frontend.

### Prompting discipline

- System prompts live in `backend/llm/prompts/` as separate files, one per operation (`generate.py`, `patch.py`, `multi_patch.py`, `regenerate.py`).
- Prompts reference element schemas by name. When schemas change, prompts update.
- Never inline large prompt strings in service code.
- User input always goes in the user message, never concatenated into the system prompt.

### Adding a new model

1. Add to `MODEL_REGISTRY` in `backend/llm/client.py`
2. Run the eval set against it
3. Document in `.env.example`
4. Do not make it the default until eval results justify that

---

## 8. Scraping & Image Pipeline

### Site scraping

The scraper uses Playwright (headless Chromium) with a 15-second hard timeout.

- SSRF guard enforced at the route layer. Reject loopback, private, link-local, multicast, reserved IPs.
- Return partial results on partial failure — never raise if we got *some* data.
- Treat scraped content as hostile. Strip `<script>` tags. Validate image bytes. Re-encode before storing.

### Image quality filter (Layout 2 only)

All thresholds live in `backend/config.py`, not hardcoded in the filter logic. This lets Week 0 calibration adjust them without code changes.

Rejection rules:
- Resolution below 400×300
- Aspect ratio above 5:1 (banners, strips)
- File size under 15KB (likely an icon)
- URL matches known social-media CDN patterns
- Perceptual-hash duplicate of another candidate

Solid-bar detection and auto-crop:
- Scan pixel rows from top and bottom for uniform color (all pixels within 5/255 of each other)
- Auto-crop if combined bar height is under 20% of image
- Reject the image if 20% or more is bars

Ranking:
- Base score from pixel area (capped at 5 megapixels)
- Bonus for color variance
- Bonus for above-fold position
- Bonus for being inside a hero/main section
- Top 3 candidates selected

### Layout 2 image strip rules

- 3 images → 1:1:1 equal columns
- 2 images → 1:1
- 1 image → full width
- 0 images → empty placeholder ("No images — attach with + to add")
- 4+ scraped → only the top 3 used
- User override via `+` button or prompt is fully flexible and takes precedence over scraped selection

The ImageStrip element's layout auto-derives from its child count. Do not expose a manual "layout" prop on ImageStrip.

---

## 9. Storage & Persistence

### Browser-side (IndexedDB via `idb`)

Four object stores: `heroes`, `active`, `settings`, `meta`. Schema version is stamped in `meta`. Increment on any breaking change.

Migrations are one-way forward only. Never delete old migration code. Every migration must be tested against a snapshot of real previous-version data before deployment.

### Auto-backup on Publish

Every Publish action downloads a JSON backup to the user's Downloads folder. This is the first line of defense against IndexedDB loss or schema migration bugs. User can disable in settings, but the default is ON. A toast confirms the download with its filename.

### Quota management

- Soft cap at 50 heroes; LRU eviction beyond that
- Warn the user at 80% of available quota (via `navigator.storage.estimate()`)
- "Clear all data" requires a two-click confirmation

### Backend is stateless

The backend does not persist user data. Temporary files (screenshots) are cleaned up after 1 hour. Logfire traces go to the remote observability service, not local disk. Killing and restarting the container loses no user state.

---

## 10. Security

This is an internal tool on the office network, not a public service. The threat model is narrow. These rules still apply without exception:

- Never hardcode secrets, API keys, tokens, or credentials. Everything secret lives in `.env`, validated at application startup.
- `.env` is in `.gitignore`. `.env.example` is committed with NO real values.
- SSRF guard on every URL input at the route layer.
- Generated HTML renders in a sandboxed iframe (`sandbox="allow-scripts"`) with CSP `script-src 'self'`.
- The only script running in the iframe is the click-capture IIFE we inject ourselves.
- Strip `<script>` tags during HTML parsing. The renderer never emits `<script>` tags.
- Validate all file uploads: MIME type, size cap at 5MB, Pillow-verified image format, re-encode to JPEG/PNG before storing as data URL.
- CORS via an `ALLOWED_ORIGINS` env allowlist.
- Never log API keys, tokens, or user content.
- Never return raw exception details or stack traces to clients.

---

## 11. Error Handling

### Standard error shape (every error response, every time)

```json
{
  "error": "human-readable message",
  "code": "MACHINE_READABLE_CODE",
  "hint": "optional — what the user should try",
  "context": {}
}
```

### Error code registry

| Code | HTTP | Meaning |
|---|---|---|
| `BAD_REQUEST` | 400 | Malformed request body |
| `SSRF_BLOCKED` | 400 | URL failed SSRF check |
| `LLM_TIMEOUT` | 504 | LLM call exceeded timeout |
| `RATE_LIMIT` | 429 | Provider rate-limited us |
| `LLM_BAD_SHAPE` | 502 | LLM response invalid after repair |
| `LLM_API_ERROR` | 502 | Provider returned an error |
| `INTERNAL_ERROR` | 500 | Fallback (should be rare) |

### User-facing error rules

- Every error a user sees has an action: retry button, direct-control suggestion, or help link.
- When an AI operation fails, surface the relevant direct control (color picker, slider, upload button) as the fallback.
- Never show raw stack traces in production.
- Never show "something went wrong" without an action.

---

## 12. Observability

Every service method is wrapped in a Logfire span that captures latency, model used, token counts (if LLM), schema validation result, repair retry count, element IDs touched, and error class on exception.

Logfire is optional — when `LOGFIRE_TOKEN` is unset, spans become no-ops, and local development runs without any external dependency.

Other observability rules:

- Structured JSON logging in production
- Every log line includes a `request_id`
- Every route either responds within 30 seconds or cancels with `LLM_TIMEOUT`
- `/health` endpoint is always-on, always lightweight, and is the first endpoint built

---

## 13. Testing

### Backend (pytest + VCR.py)

- **Unit tests** for every pure function: `apply_patch`, `render_tree`, `score_image`, `is_safe_url`, parser helpers.
- **Integration tests** for services using VCR.py cassettes to replay recorded LLM responses. Never hit live LLM APIs in CI.
- **Round-trip tests** for the renderer: `parse(render(tree)) ≈ tree` must hold for every element type.
- Every new service method gets at least one happy-path and one failure-path test.

### Frontend (Vitest + Playwright)

- **Component tests** for every UI component, covering hover/focus/disabled/loading states.
- **State store tests** for every Zustand store.
- **Engine tests** for `applyPatch`, the renderer, and Zod schema validation.
- **End-to-end tests** in Playwright covering the full flows: generate → click → edit → publish → export.

### The eval set

The eval set is production code. It lives in `evals/prompts.yaml` with acceptance criteria per prompt. Run via `make eval`. Team trials (Weeks 11–12) add any discovered failures to the eval set.

---

## 14. Implementation Expectations

### Backend (FastAPI + Python 3.11+)

- Routes handle HTTP concerns only. Zero business logic in route files.
- All business logic lives in services under `backend/services/`.
- Use `async` throughout. Every I/O-touching function is async.
- Use Pydantic for every request, response, LLM I/O shape, and internal data structure.
- Use dependency injection for LLM clients, service instances, and config values.
- A single centralized exception handler converts exceptions to the standard error shape.
- Never leak stack traces or raw database errors.
- Never read environment variables outside `backend/config.py`.

### Frontend (Vite + React + TypeScript + Tailwind)

- Strict TypeScript. No `any` without an explicit justifying comment.
- Components stay small and focused. Components over 200 lines need a reason.
- Separate presentation from logic. Data fetching in hooks; UI in components.
- Handle loading, error, and empty states explicitly in every data-bound component.
- Semantic HTML. Every interactive element is keyboard-accessible.
- Focus rings always visible — never `outline: none`.
- `aria-label` on every icon button. `<label>` associated with every form input.
- API clients centralized in `src/api/`. Never hardcode URLs in components.

### Typing discipline (both sides)

- Every function parameter and return type is explicit.
- Pydantic schemas and Zod schemas mirror each other. Change both together.
- Avoid `Any` / `any` / `Dict[str, Any]` / `Record<string, unknown>` except at untyped boundaries.

---

## 15. Code Style

### Python

- Ruff for linting and formatting (configured in `pyproject.toml`)
- Type hints on every function signature
- Docstrings on public functions — short, factual, no fluff
- Imports grouped: stdlib / third-party / local, separated by blank lines

### TypeScript

- ESLint + Prettier (configured in `.eslintrc.json` and `.prettierrc`)
- TypeScript strict mode
- Named exports preferred, except React components where Vite conventions suggest default
- File naming: `kebab-case.ts` for modules, `PascalCase.tsx` for components

### General principles

- Clear naming over clever naming. `applyPatch(tree, patch)` beats `doTheEditThing()`.
- Functions do one thing. If a function's name contains "and," split it.
- Comments explain *why*, not *what*. The code shows what.
- No dead code. If you comment something out, delete it. Git remembers.

---

## 16. Deployment

Single Docker container via `docker-compose.yml` (for restart policy and log rotation).

Base image: `mcr.microsoft.com/playwright/python:v1.40.0-jammy`. Do not change this without architectural review — it pre-installs Chromium and OS dependencies and saves hours of Dockerfile complexity.

Deployment structure:
- Multi-stage build: frontend Node stage builds Vite → backend Python stage
- FastAPI serves the frontend's `dist/` via `StaticFiles`
- One process, one port (8787), one container

Rules:
- Never bake secrets into images
- Never run containers as root
- Every infrastructure-touching commit runs CI: lint + tests + Docker build
- `.dockerignore` excludes `.env`, `node_modules`, `__pycache__`, test fixtures

---

## 17. Response Style

When asked to make a change:

- Prefer precise, minimal, production-ready edits
- Explain architecture briefly only when it matters to the change
- Generate only the necessary files
- Respect existing repository conventions
- If a task is large, break it into clean phases — but still produce usable code at each phase
- If a request conflicts with the PRD, the ARCHITECTURE doc, or this file, **stop and flag it** before proceeding
- Do not produce toy or placeholder code when production code is requested
- Do not invent new abstractions without clear need
- Do not change unrelated code paths
- Do not reformat entire files when editing one section
- Do not introduce new dependencies without justification

---

## 18. Anti-Patterns (Never Ship These)

A non-exhaustive list of things that must never appear in this codebase:

- The LLM rewriting HTML anywhere other than initial `/generate`
- A patch applied without a computed inverse
- A multi-patch that applies partially
- Schema validation failure followed by silent retry followed by silent success (the repair loop must be visible via its return value or a structured error)
- An element property without a direct-manipulation control
- IndexedDB data destroyed without auto-backup first
- `<script>` tags surviving the HTML parser
- SSRF-unsafe URLs reaching the scraper
- A user-facing error without an action or hint
- A hero element with a non-UUID or reused ID
- Business logic inside a route file
- Environment variable reads outside `backend/config.py`
- Direct LLM SDK import in a service file
- Raw SQL anywhere (there is no database)
- Server-side per-user state
- Hardcoded `http://localhost`, API keys, or URLs in source files

---

## 19. When to Stop and Ask

The following changes require discussion before implementing. If a request implies any of them, pause and raise it with the repository owner:

- Adding a 10th element type
- Adding a 6th patch operation
- Adding server-side persistence of any kind
- Adding a new LLM provider outside the two supported protocols
- Changing the JSON export schema
- Relaxing the iframe sandbox restrictions
- Relaxing the repair-loop retry limit
- Skipping the eval set for a release
- Changing the Docker base image
- Introducing real-time collaboration
- Adding authentication or user accounts

---

## 20. Where Things Live

Quick reference for finding the right file when making a change:

| Change | Files to touch |
|---|---|
| Add or modify an element type prop | `backend/domain/tree.py` + `frontend/src/engine/elementSchemas.ts` + both renderers + toolbar/sidebar + tests |
| Add a new API endpoint | `backend/routes/*.py` + `backend/services/*.py` + `backend/schemas/api.py` + `frontend/src/api/*.ts` |
| Change a system prompt | `backend/llm/prompts/*.py` |
| Add an env var | `backend/config.py` + `.env.example` + `docs/DEPLOYMENT.md` |
| Change LLM provider behavior | `backend/llm/openai_client.py` or `backend/llm/anthropic_client.py` |
| Add an image filter rule | `backend/scraper/image_filter.py` + thresholds in `backend/config.py` |
| Tweak the editor UI | `frontend/src/components/studio/*` |
| Add a direct-manipulation control | `frontend/src/components/controls/*` + toolbar wiring |
| Add to the eval set | `evals/prompts.yaml` + `docs/EVAL_SET.md` |
| Change deployment | `Dockerfile` + `docker-compose.yml` + `docs/DEPLOYMENT.md` |

---

## 21. The Single Guiding Question

This project is small, focused, and internal. It does not need to scale to millions of users. It does not need microservices. It does not need a message queue. It does not need Redis. It does not need a database.

What it needs is to be **reliable on refinement**.

Every architectural commitment in this file exists to serve that one goal. When in doubt about a change, ask:

> **Does this make refinement more reliable, or less?**

If the answer is "less" or "neither," the change should probably not happen.
