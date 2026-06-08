# Octoworks — Suite Plan

> Companion to `README.md`, which is the detailed spec for the **Initiative Planner** (tool #1). This document plans the **whole suite** at a higher level, including the tools the README only listed by name, the cross-link model, the site structure, and the shared systems.
>
> **Contract:** the unified data model for all artefacts and the cross-link layer lives in [`docs/data-model.md`](docs/data-model.md). Anything that disagrees with that document is wrong.

---

## 1. Vision

A small workshop of focused, no-account, pasteable-artefact tools for the *thinking* side of building software. Each tool ships as its own static page on `octoworks.app`, all sharing a visual identity and a cross-link layer so the artefacts they produce **connect**: a Decision references an Initiative Planner node, a Risk references a Spec section, a Status update pulls from Plan + Risks + Decisions.

The user opens the landing page, picks the tool that matches the question in front of them, and walks out with a Markdown / Mermaid / JSON artefact they can paste into their team's wiki. Tools know about each other only by stable IDs and URL hashes — no shared database, no accounts.

---

## 2. Suite at a glance

| # | Tool | One-line purpose | Primary output | Cross-links to |
|---|---|---|---|---|
| 1 | **Initiative Planner** | "What needs to be true so X is true?" backwards from the goal. | Dependency graph + MVP + milestones. | (itself; receives links from all others) |
| 2 | **Decision Log (ADR writer)** | Capture *we decided X over Y because Z*. | ADR (Markdown). | Initiative nodes, Specs, Risks |
| 3 | **Spec / RFC generator** | Zoom into a node, get a 1-page spec. | 1-page spec (Markdown). | Initiative nodes, Decisions, Risks |
| 4 | **Risk / Unknown Register** | What could go wrong, what are we unsure about. | Risk list with severity, owner, mitigation. | Initiative nodes, Specs, Decisions |
| 5 | **Status Update Generator** | Pastable weekly update from plan + risks + decisions. | Status block (Markdown). | Initiative, Risks, Decisions, Specs |

**Tier 2 (later):** User Journey Mapper, Pre-mortem, Trade-off Matrix, Kickoff Doc Generator. Listed in README §2.5; not designed in this plan.

Shared principles across the suite (carried over from README §2.5):
- No accounts. localStorage by default.
- Pasteable outputs: Markdown / Mermaid / JSON.
- One-screen-per-tool. ~15-minute sessions.
- Unified visual identity.

---

## 3. Site architecture

### 3.1 Structure

```
octoworks.app/                          <- landing page (the "one place")
octoworks.app/planner/                  <- Initiative Planner
octoworks.app/decisions/                <- Decision Log
octoworks.app/specs/                    <- Spec / RFC generator
octoworks.app/risks/                    <- Risk Register
octoworks.app/status/                   <- Status Update Generator
```

Each tool is a **real HTML page** generated at build time, hydrating only the JS it needs. No client-side router, no SPA shell. Refresh, deep-link, share — all work as you'd expect from a static site.

### 3.2 Repo layout (monorepo, static)

```
octoworks/
├─ apps/
│  ├─ web/                              <- Astro site (landing + all tools)
│  │  ├─ src/pages/index.astro          <- landing
│  │  ├─ src/pages/planner.astro
│  │  ├─ src/pages/decisions.astro
│  │  ├─ src/pages/specs.astro
│  │  ├─ src/pages/risks.astro
│  │  └─ src/pages/status.astro
│  └─ (future) docs/                    <- octoworks.app/docs if we ever need it
├─ packages/
│  ├─ ui/                               <- design system: tokens, components, web components
│  ├─ core/                             <- cross-link layer, ID scheme, localStorage store, share-link codec
│  ├─ planner/                         <- Initiative Planner (logic + view)
│  ├─ decisions/                        <- Decision Log
│  ├─ specs/                            <- Spec generator
│  ├─ risks/                            <- Risk register
│  └─ status/                           <- Status update generator
├─ README.md                            <- the Initiative Planner spec
└─ PLAN.md                              <- this file
```

**Why Astro for the web app:** outputs real static HTML, lets each page ship only the JS it needs, supports React islands (we need React Flow in the planner) without forcing React on every tool. A simple `astro build` produces a folder we can drop on Vercel, GitHub Pages, or any static host.

The packages that need interactivity (planner) ship a React island. The lighter tools (decisions, status) can be plain TS + DOM. Cross-link layer is a tiny vanilla TS module used by every tool.

### 3.3 URL conventions

- **Share link for a single artefact:** `/planner/?p=<base64>` — the README's approach, applied uniformly to every tool. Loading the page with a `#…` hash hydrates the artefact; without it, the page shows the new-artefact flow.
- **Cross-link reference to another artefact:** `/planner/?ref=decision:abc123&node=…` — opens the planner with the right node highlighted and a "linked from" panel.
- **Stable ID format:** `<type-prefix>:<ulid>` — e.g. `plan:01H...`, `decision:01H...`, `spec:01H...`, `risk:01H...`. ULIDs sort by time, which helps the landing page show "recent".

---

## 4. Cross-link model

The whole point of the suite. Each artefact has a stable ID; tools can link to artefacts in other tools.

### 4.1 Reference format

- **Internal cross-link:** `octoworks:<type>/<id>#<optional-section>` — e.g. `octoworks:plan/01HXYZ#node-2`. Rendered in the UI as a clickable chip that, when clicked, navigates to the target tool with the artefact pre-loaded and the section highlighted.
- **External link fallback:** if the target artefact isn't in the current localStorage (e.g. someone shares a link on a different device), the chip renders as a "missing artefact" placeholder rather than 404'ing. The Status generator handles this case explicitly: it shows "(artefact not in this browser)" inline.

### 4.2 Data shape

```ts
type ArtefactType = "plan" | "decision" | "spec" | "risk" | "status";

interface Ref {
  type: ArtefactType;
  id: string;                  // ULID
  section?: string;            // optional anchor within the artefact
}

interface IndexedRef extends Ref {
  // Inverse index, used to render "this risk is referenced by these plans"
  referencedBy: Ref[];
}
```

The cross-link index is **derived**, not stored — for every artefact we scan the body for `octoworks:` references and rebuild the index. Cheap because artefacts are small. Persisted in localStorage as `octoworks:v1:index` for fast landing-page queries.

### 4.3 localStorage namespace

```
octoworks:v1:plan:<id>          Initiative plan
octoworks:v1:decision:<id>      ADR
octoworks:v1:spec:<id>          Spec
octoworks:v1:risk:<id>          Risk
octoworks:v1:status:<id>        Status update
octoworks:v1:index              derived cross-link index
octoworks:v1:prefs              UI prefs (theme, last-used tool)
```

Single namespace, schema-versioned (`v1`), so a future migration is a one-pass loop. Clearing `octoworks:*` resets the suite.

### 4.4 What "connect" looks like in each tool

- **Planner:** every node has a notes field that accepts `octoworks:` links (autocomplete from local store). Node detail shows a "Referenced by" panel.
- **Decisions:** context section + consequences section each accept links. ADR footer lists the chain: "This decision is referenced by Spec X and Risk Y."
- **Specs:** spec body is structured (Problem / Approach / Trade-offs / Open Questions). Each heading can hold links. Open Questions section auto-surfaces linked Risks.
- **Risks:** risk body links to the node/spec/decision it pertains to. Risk detail shows "Mitigated by" links.
- **Status:** this is the *puller* — it scans an Initiative's linked Risks, Decisions, and Specs to compose the update. User picks a date range; tool diffs the linked artefacts to write "what changed since last week".

### 4.5 The landing page as the connection surface

The landing page reads `octoworks:v1:index` and shows:
- "Recent initiatives" with the count of linked artefacts per plan.
- "Stale initiatives" — plans with no updates in 14+ days.
- A small activity stream: "Decision ADR-004 added, references Plan-A node 3."

The landing page is the dashboard; the tools are the workshops.

---

## 5. Design system (`packages/ui`)

Lives in the monorepo, consumed by every page. Delivered as a small CSS file + a few vanilla web components + a React-component mirror for the planner island.

### 5.1 Visual identity

- **Brand metaphor:** *workshop* — a place where the thinking side of building gets done. The octopus is a small mark (favicon + landing-page footer): 8 arms = a suite of tools. The tools themselves are neutral, not "octopus-themed". Visual language is *workshop*, not *enterprise SaaS*.
- **Background:** warm off-white `#F7F4EE` (paper) on dark mode counterpart `#1B1A18` (anvil).
- **Surfaces:** `#FFFFFF` / `#232220` with a 1px hairline border `#E4DFD5` / `#33312E`.
- **Type:** Inter for UI, Newsreader for the few body-text moments (specs, status). One weight per role, no decorative type.
- **Radii:** 8px on inputs/buttons, 12px on cards, 0 on diagram nodes (sharp = technical).
- **Motion:** 120ms ease-out on hover, no bounce.

### 5.2 Semantic colours (used across tools)

These map directly to the README's diagram conventions and are reused outside the planner for status chips, risk severity, etc.

| Token | Light | Dark | Used for |
|---|---|---|---|
| `--goal` | `#2E5BFF` | `#6F8DFF` | Goal node / "objective" tags |
| `--start` | `#2E8B57` | `#57C28A` | "Already in place" / resolved risks |
| `--critical` | `#C8362B` | `#E96559` | Critical path / blockers / severity:high |
| `--neutral` | `#6B6862` | `#A09A8E` | Default nodes / severity:medium |
| `--warn` | `#C28A2E` | `#E0B65A` | Optional / severity:low / open questions |
| `--accent` | `#C45A1F` | `#E07A3F` | Forge orange: CTAs, primary buttons |

### 5.3 Components

- `Button` (primary, secondary, ghost, destructive).
- `Card` (used for landing page tiles, list items).
- `TextField`, `TextArea`, `Select`, `Checkbox`, `Toggle` — all in the same style.
- `Chip` — for cross-link references; shows artefact type with a coloured dot.
- `Tabs` — used in the planner's bottom panel, reused in the status generator.
- `Toast` — for "saved", "link copied", "deleted 3 nodes".
- `EmptyState` — every tool's first-load state uses the same component.

---

## 6. Per-tool sketches

Each tool's plan at a high level. Detailed specs (like the Initiative Planner has in `README.md`) get their own file under `docs/specs/` as we build them.

### 6.1 Initiative Planner (tool #1)

- **Spec:** `README.md` (already detailed).
- **Where it lives:** `apps/web/src/pages/planner.astro`, logic in `packages/planner/`.
- **Surface:** React island with React Flow for the graph; right-rail for node details; bottom tabs for derived views (Graph, MVP, Milestones, Notes). Identical to the README's information architecture.
- **Output:** Markdown checklist, Mermaid `graph TD`, JSON, share link.
- **Persistence:** localStorage; share link via URL hash.
- **Cross-link awareness:** node notes accept `octoworks:` links; node detail shows "Referenced by" panel.

### 6.2 Decision Log (ADR writer) — tool #2

- **Purpose:** capture *we decided X over Y because Z* in a 5-minute interaction.
- **Layout:** two-pane. Left: list of decisions (newest first), filter by status (proposed / accepted / deprecated / superseded). Right: editor.
- **Editor fields:**
  - **Title** — short, imperative.
  - **Status** — proposed / accepted / deprecated / superseded.
  - **Context** — free text + `octoworks:` links.
  - **Decision** — one or two sentences.
  - **Consequences** — positive, negative, neutral; each bullet can link to a Risk or Spec.
  - **Supersedes / Superseded by** — cross-link fields.
- **Output:** ADR Markdown (Michael Nygard format), JSON, share link.
- **First-load behaviour:** the "no blank page" guarantee from the README applies: the editor opens with a stubbed title "New decision", the Context field focused, an inline hint pointing to the blog post for first-time users.
- **Cross-link awareness:** every link chip in the editor is a clickable navigation; the ADR footer shows the inverse ("Referenced by: Risk-3, Spec-1").

### 6.3 Spec / RFC generator — tool #3

- **Purpose:** zoom into a node (typically from the Planner) and produce a 1-page spec.
- **Layout:** single column, structured. The user fills in fixed sections, the tool keeps the total legible.
- **Sections (fixed, in order):**
  1. **Source** — `octoworks:` link to the Planner node this spec elaborates.
  2. **Problem** — 2–3 sentences.
  3. **Goal & non-goals** — bullets.
  4. **Approach** — free text, may include Mermaid inline.
  5. **Trade-offs** — table (Concern / Option A / Option B / Choice).
  6. **Open questions** — bullets; auto-suggested from linked Risks with status=open.
  7. **Linked decisions** — chips, editable.
- **First-load behaviour:** if opened via `?ref=plan/…&node=…`, the Source and Goal/non-goals are pre-filled from the linked node and its ancestors. The "no blank page" guarantee: the user always lands in a populated form when arriving via a cross-link.
- **Output:** Markdown, JSON, share link.

### 6.4 Risk / Unknown Register — tool #4

- **Purpose:** keep a live, prioritised list of what could go wrong or what's unknown.
- **Layout:** table-first, with a side editor. Columns: Title, Type (risk / unknown), Severity (low/med/high), Likelihood (low/med/high), Owner, Status (open / mitigated / accepted / closed), Linked artefact.
- **Calculated field:** Severity × Likelihood → Score (1–9). Sortable, filterable.
- **First-load behaviour:** empty table shows a single example row with an "Edit" affordance — the user can mutate it rather than start from zero.
- **Output:** Markdown table, JSON, share link.
- **Cross-link awareness:** every row carries one `octoworks:` link. The Status generator queries the linked Risk set when composing updates.

### 6.5 Status Update Generator — tool #5

- **Purpose:** compose a weekly status from the live artefacts. The user picks a source Initiative (or a set of artefacts) and a date range; the tool assembles a draft.
- **Layout:** two-pane. Left: artefact picker (an Initiative with its linked Risks, Decisions, Specs, with a "since last status" filter). Right: composed Markdown with edit-in-place fields.
- **Auto-composed sections (all editable):**
  - **Headline** — derived from the Initiative title + last update date.
  - **Progress** — milestones completed in range.
  - **Decisions made** — list of linked ADRs with status=accepted in range.
  - **Risks** — open, high-severity first.
  - **Open questions** — pulled from linked Specs.
  - **Next week** — derived from the next milestone's must-haves; user can override.
- **First-load behaviour:** the user is asked "Which initiative is this for?" with a typeahead over their Plans. If they have zero plans, the tool offers to start one (deep-link into the Planner).
- **Output:** Markdown block (just the body, no surrounding chrome) for paste into Slack / Linear / Notion / email. Also JSON.

---

## 7. Phasing

The README's phasing (v0.1 → v2.0) is for the **planner specifically**. Here's how the suite rolls out around it.

### v0.1 — Landing + Planner + minimal cross-link
- Monorepo scaffolding (Astro + packages layout).
- Design system v0: tokens, Button, Card, TextField, Chip, EmptyState.
- Landing page (`octoworks.app/`) — single screen, lists the suite, currently with the Planner as the only live tool, the others as "coming soon" tiles.
- Initiative Planner shipped to the spec in `README.md`.
- localStorage namespace and ID scheme (the foundation for everything else).
- Cross-link layer v0: parser for `octoworks:` refs in text, render as inert chips. No inverse index yet.
- Deploy to a static host.

### v0.2 — Decision Log
- Decision Log shipped (spec §6.2).
- Cross-link layer v0.5: the parser is already there from v0.1; this release wires it into the Decision editor with autocomplete from the local store.

### v0.3 — Risk Register + cross-link layer v1
- Risk Register shipped (spec §6.4).
- Cross-link layer v1: full inverse index, "Referenced by" panels, landing-page activity stream.
- Landing page: live counts per plan; "coming soon" tiles become live links.
- Brand palette visual pass (per §10 decision log).

### v0.4 — Spec / RFC generator
- Spec generator shipped (spec §6.3).

### v0.5 — Status Update Generator + landing polish
- Status update generator shipped (spec §6.5). First *puller* tool — the strongest demo of cross-link value.
- Landing page: "Recent initiatives", "Stale initiatives" (>14 days), full activity stream.
- Share-link polish: `og:` tags per artefact so chat previews render the title.

### v0.6 — Tier 2 + first integrations
- User Journey Mapper, Pre-mortem, Trade-off Matrix, Kickoff Doc Generator.
- First outbound integrations: copy-to-clipboard is solid; consider a Notion / Linear webhook for the Status tool.

### v1.0 — Cloud sync, history, accounts
- Optional auth, plan history, cross-plan references. The static site stays usable without an account; the account adds sync.

---

## 8. Cross-cutting decisions (open or pre-decided)

| Decision | Status | Notes |
|---|---|---|
| Repo strategy | ✅ One monorepo, static pages | Decided in this plan. |
| Site generator | ✅ **Astro** | Static HTML + React islands for the planner. Confirmed 2026-06-07. |
| ID scheme | ✅ ULID, `<type>:<ulid>` | Sortable, URL-safe. |
| Storage | ✅ localStorage, single namespaced store | Per README §10. |
| Share links | ✅ Base64 in URL hash | Per README §9. |
| Cross-link format | ✅ `octoworks:<type>/<id>#<section>` | Internal references. |
| Test stack | ✅ Vitest + Testing Library | Per README §11. |
| Hosting | 🟡 TBD | Vercel, GitHub Pages, or Cloudflare Pages — all viable for static. |
| Analytics | ✅ None in v0.1 | Per README §14. |
| Brand palette | ✅ Ship draft, iterate in v0.2 | Palette in §5.2. Visual sign-off after Decisions lands. |
| Octopus motif | ✅ Light motif only | Favicon + landing-page footer. Tools are neutral. |

---

## 9. What this plan deliberately does *not* decide

To keep this a planning document and not a re-spec of the Initiative Planner:

- The Initiative Planner's data model and algorithms stay where they are — in `README.md`. We cross-link to it from §6.1.
- Per-tool detailed specs (sections, fields, interactions) will live in `docs/specs/<tool>.md` as we get to them.
- Visual design beyond tokens and a few component sketches — wait until the design system is implemented and iterated.
- Tier 2 tools (user journey mapper etc.) — listed, not designed.

---

## 10. Decision log

Resolved during planning on 2026-06-07:

1. ✅ **Site generator:** **Astro**. Static HTML + React islands. Per §3.
2. ✅ **Tool order:** Planner → Decisions → Risks → Specs → Status. Per §7.
3. ✅ **Visual direction:** keep the octopus motif lightly (favicon + landing-page footer). Tools themselves are neutral. Per §5.1.
4. ✅ **Brand palette:** ship the draft (§5.2), iterate in v0.2 after Decisions lands. Per §8.

Still open:

- **Hosting target:** Vercel / GitHub Pages / Cloudflare Pages. Decide at scaffold time. (Not blocking.)
- **Brand visual sign-off:** scheduled for v0.3 alongside the Risk Register release. (Per §7.)
- **Tier 2 promotion:** revisit after v0.4 (Specs). Pre-mortem and trade-off matrix are candidates for promotion to Tier 1.
- **Analytics:** none in v0.1; revisit in v0.2 (per README §14).
