# Octoworks — Data Model

> **Source of truth** for the contract between tools, the cross-link layer, and persistence. Implemented by `packages/core`. Cross-referenced from `PLAN.md` (the suite plan) and `README.md` (the Initiative Planner spec).
>
> **Status:** Draft v0.1 — to be signed off before any UI work begins.

---

## 1. Goals and non-goals

**Goals:**
- One envelope wraps every artefact so the cross-link layer, persistence, and migrations don't care about type.
- Every artefact is JSON-serialisable, round-trippable, and shareable as a base64-in-URL artefact.
- Every artefact can reference any other artefact via a single, well-defined `Ref` format.
- One deletion policy (soft delete, with undo) across all artefact types.
- A single runtime validator (Zod) so localStorage corruption, share-link tampering, and migrations don't silently corrupt the index.

**Non-goals:**
- Real-time collaboration, OT/CRDT, multi-device sync (v1.0+).
- Querying across the store in SQL; the index is a flat map.
- Server-side validation. The static site validates what it reads; nothing leaves the browser except the share link the user pastes.

---

## 2. Storage envelope

Every artefact in localStorage is wrapped in a single envelope. The envelope carries metadata, the type discriminator, the schema version, and a type-specific body.

```ts
import { z } from "zod";

export const ArtefactTypeSchema = z.enum([
  "plan",
  "decision",
  "spec",
  "risk",
  "status",
]);
export type ArtefactType = z.infer<typeof ArtefactTypeSchema>;

export const ArtefactBaseSchema = z.object({
  id: z.string(),                       // ULID, see §3
  type: ArtefactTypeSchema,
  schemaVersion: z.literal(1),
  createdAt: z.string(),                // ISO 8601, UTC, e.g. "2026-06-07T15:08:00.000Z"
  updatedAt: z.string(),
});

export type ArtefactBase = z.infer<typeof ArtefactBaseSchema>;
```

A full artefact is a discriminated union keyed on `type`. The envelope helpers live in `packages/core/envelope.ts`:

```ts
export function makeArtefact<T extends ArtefactType>(
  type: T,
  body: ArtefactBodyByType[T],
  now: string = new Date().toISOString(),
): ArtefactByType[T] { /* ... */ }
```

### 2.1 localStorage namespace

```
octoworks:v1:plan:<ulid>          Plan body
octoworks:v1:decision:<ulid>      Decision body
octoworks:v1:spec:<ulid>          Spec body
octoworks:v1:risk:<ulid>          Risk body
octoworks:v1:status:<ulid>        Status body
octoworks:v1:index                derived cross-link index (see §6)
octoworks:v1:prefs                UI prefs (theme, last-used tool)
octoworks:v1:deleted               soft-deleted tombstones, see §7
```

Single namespace, schema-versioned (`v1`). A future migration is a one-pass loop. Clearing `octoworks:*` resets the suite. The `v1` segment is a hard cut: a `v2` namespace can coexist during a migration window.

### 2.2 What is *not* in localStorage

- **Computed views** (critical path, MVP, milestone buckets) — derived from the body on read.
- **Cross-link index** — derived, but cached at `octoworks:v1:index` for fast landing-page queries. Rebuilt on every write that affects refs.
- **Activity log for the landing page** — derived from artefact `updatedAt` and `createdAt`.

---

## 3. IDs

ULIDs (26-character Crockford base32). They are URL-safe, lexicographically sortable by creation time, and carry an embedded timestamp.

- **Internal storage key:** the full ULID (26 chars), no prefix.
- **External references and the share link:** the prefixed form `<type>:<ulid>` — e.g. `plan:01HXYZ...`. The prefix is *only* a hint to humans; the resolver is the storage key.

```ts
import { ulid } from "ulid";
export function newId(): string { return ulid(); }
```

**Validation regex for an ID (used when parsing share links and refs):**
```
^[0-9A-HJKMNP-TV-Z]{26}$
```

Crockford base32 excludes `I`, `L`, `O`, `U` to avoid confusion with digits.

---

## 4. The `Ref` format and parser

The cross-link layer's wire format. Used in artefact bodies, in the URL hash, and in the cross-link index.

### 4.1 Format

```
octoworks:<type>/<id>[#<section>]
```

- `<type>`: one of `plan`, `decision`, `spec`, `risk`, `status`.
- `<id>`: a 26-char ULID.
- `<section>`: optional kebab-case anchor, `[a-z0-9-]+`, ≤ 64 chars.

Examples:
```
octoworks:plan/01HXYZABCDEFGHJKMNPQRSTVW
octoworks:decision/01HXYZABCDEFGHJKMNPQRSTVW#context
octoworks:spec/01HXYZABCDEFGHJKMNPQRSTVW#open-questions
```

### 4.2 Parser

Implemented in `packages/core/ref.ts` and exposed as `parseRef(input: string): Ref | null`. Pure function, no I/O, fully tested.

```ts
export const RefSchema = z.object({
  type: ArtefactTypeSchema,
  id: z.string().regex(/^[0-9A-HJKMNP-TV-Z]{26}$/),
  section: z.string().regex(/^[a-z0-9-]{1,64}$/).optional(),
});

export type Ref = z.infer<typeof RefSchema>;

const REF_RE = /^octoworks:(plan|decision|spec|risk|status)\/([0-9A-HJKMNP-TV-Z]{26})(?:#([a-z0-9-]{1,64}))?$/;

export function parseRef(input: string): Ref | null {
  const m = input.match(REF_RE);
  if (!m) return null;
  return RefSchema.parse({
    type: m[1],
    id: m[2],
    section: m[3],
  });
}

export function formatRef(ref: Ref): string {
  return `octoworks:${ref.type}/${ref.id}${ref.section ? `#${ref.section}` : ""}`;
}
```

### 4.3 Section anchors per type

Stable, documented, part of the contract. A change to these is a breaking change to refs that point at them.

| Type | Section IDs |
|---|---|
| `plan` | `node-<nodeId>`, where `<nodeId>` is the 26-char ULID of a `Node` in the plan's `nodes` map. |
| `decision` | `context`, `decision`, `consequences`, `supersedes`, `superseded-by` |
| `spec` | `problem`, `goal`, `non-goals`, `approach`, `tradeoffs`, `open-questions`, `linked-decisions` |
| `risk` | `body`, `mitigation` |
| `status` | `headline`, `progress`, `decisions`, `risks`, `open-questions`, `next-week` |

Section IDs are kebab-case, lowercase, ≤ 64 chars, no leading/trailing hyphens.

### 4.4 Refs inside rich text

The Decision's `context` and the Spec's `approach` are free text and may contain `octoworks:...` substrings. The cross-link layer scans these on every write. Two functions:

```ts
export function extractRefs(text: string): Ref[];     // returns Ref[] in order
export function renderRefs(text: string): ReactNode;   // renders chips
```

`renderRefs` never XSS-escapes dangerously; it splits the text on the regex, leaves plain text untouched, and renders the matched substrings as `<RefChip>` components.

---

## 5. Per-artefact data models

All bodies live under `body`. The envelope (§2) wraps the body. For brevity, the `id` / `type` / `schemaVersion` / `createdAt` / `updatedAt` fields are implied.

### 5.1 Plan

Carried over from `README.md` §6, re-presented inside the envelope.

```ts
export const NodeSchema = z.object({
  id: z.string(),                          // ULID
  label: z.string().min(1).max(500),
  notes: z.string().max(10_000).optional(),
  children: z.array(z.string()),           // node IDs
  alreadyInPlace: z.boolean(),
  criticalFor: z.record(z.string(), z.boolean()),  // parentId -> bool
});
export type Node = z.infer<typeof NodeSchema>;

export const MilestoneSchema = z.object({
  id: z.string(),
  title: z.string().min(1).max(120),
  nodeIds: z.array(z.string()),
  order: z.number().int().min(0),
});
export type Milestone = z.infer<typeof MilestoneSchema>;

export const PlanBodySchema = z.object({
  title: z.string().min(1).max(200),
  goalId: z.string(),                      // points into nodes
  nodes: z.record(z.string(), NodeSchema),
  milestones: z.record(z.string(), MilestoneSchema),
});
export type PlanBody = z.infer<typeof PlanBodySchema>;

export interface Plan extends ArtefactBase {
  type: "plan";
  body: PlanBody;
}
```

**Invariants:**
- `nodes[goalId].children` may be empty (the user has finished decomposing).
- Every child ID in any node must exist in `nodes` (validated on write).
- `criticalFor` keys are node IDs; values are booleans.
- Cycles are forbidden (validated on write; see §10).

### 5.2 Decision (ADR)

```ts
export const DecisionStatusSchema = z.enum([
  "proposed", "accepted", "deprecated", "superseded",
]);
export type DecisionStatus = z.infer<typeof DecisionStatusSchema>;

export const DecisionBodySchema = z.object({
  title: z.string().min(1).max(200),
  status: DecisionStatusSchema,
  context: z.string().max(20_000),         // may contain octoworks: refs
  decision: z.string().min(1).max(2000),
  consequences: z.object({
    positive: z.array(z.string().max(500)),
    negative: z.array(z.string().max(500)),
    neutral:  z.array(z.string().max(500)),
  }),
  supersedes: RefSchema.optional(),
  supersededBy: RefSchema.optional(),
});
export type DecisionBody = z.infer<typeof DecisionBodySchema>;

export interface Decision extends ArtefactBase {
  type: "decision";
  body: DecisionBody;
}
```

**Invariants:**
- If `status === "superseded"`, `supersededBy` is required and must point at a `Decision`.
- `supersedes` and `supersededBy` cannot both be set on the same artefact.
- The Decision's `context` is the field where most `octoworks:` refs are expected; the parser still scans the entire serialised body for index updates.

### 5.3 Spec

```ts
export const TradeoffSchema = z.object({
  concern: z.string().min(1).max(200),
  optionA: z.string().min(1).max(1000),
  optionB: z.string().min(1).max(1000),
  choice: z.enum(["A", "B"]),
});
export type Tradeoff = z.infer<typeof TradeoffSchema>;

export const SpecBodySchema = z.object({
  source: RefSchema.optional(),            // typically a Plan node
  problem: z.string().min(1).max(5000),
  goalNonGoals: z.object({
    goal:     z.array(z.string().max(500)),
    nonGoals: z.array(z.string().max(500)),
  }),
  approach: z.string().max(20_000),        // may include Mermaid
  tradeoffs: z.array(TradeoffSchema).max(20),
  openQuestions: z.array(z.string().max(500)),
  linkedDecisions: z.array(RefSchema).max(50),
});
export type SpecBody = z.infer<typeof SpecBodySchema>;

export interface Spec extends ArtefactBase {
  type: "spec";
  body: SpecBody;
}
```

**Invariants:**
- `source`, if present, must be a `plan` ref. (A spec elaborates a plan node.)
- `linkedDecisions` elements must all be `decision` refs. Validated on write.
- `openQuestions` auto-suggest is a UI affordance; the body is the source of truth.

### 5.4 Risk

```ts
export const RiskKindSchema = z.enum(["risk", "unknown"]);
export const SeveritySchema = z.union([z.literal(1), z.literal(2), z.literal(3)]);
export const RiskStatusSchema = z.enum(["open", "mitigated", "accepted", "closed"]);

export const RiskBodySchema = z.object({
  title: z.string().min(1).max(200),
  kind: RiskKindSchema,
  severity: SeveritySchema,
  likelihood: SeveritySchema,
  owner: z.string().max(120).optional(),
  status: RiskStatusSchema,
  linkedTo: z.array(RefSchema).max(10),    // usually 1
  mitigation: z.string().max(5000).optional(),
});
export type RiskBody = z.infer<typeof RiskBodySchema>;

export interface Risk extends ArtefactBase {
  type: "risk";
  body: RiskBody;
}
```

**Invariants:**
- `linkedTo` is validated element-by-element; each must be a valid `Ref`.
- `score = severity × likelihood` is computed on read, never stored.
- A Risk with `status === "closed"` is hidden from the Status generator's default risk list.

### 5.5 Status

```ts
export const StatusBodySchema = z.object({
  source: RefSchema,                       // the plan this update is for
  rangeStart: z.string(),                  // ISO date, inclusive
  rangeEnd: z.string(),                    // ISO date, exclusive
  headline: z.string().min(1).max(200),
  progress: z.array(z.string().max(500)),
  decisionsMade: z.array(RefSchema),       // auto-populated, user-editable
  risks: z.array(RefSchema),               // auto-populated
  openQuestions: z.array(z.string().max(500)),
  nextWeek: z.array(z.string().max(500)),
});
export type StatusBody = z.infer<typeof StatusBodySchema>;

export interface Status extends ArtefactBase {
  type: "status";
  body: StatusBody;
}
```

**Invariants:**
- `source` must be a `plan` ref.
- `rangeStart < rangeEnd` (lexicographic on ISO 8601 is correct here).
- `decisionsMade` and `risks` are pre-populated by the tool from the source plan's linked artefacts whose `updatedAt` falls in `[rangeStart, rangeEnd)`; the user can edit both lists manually.

---

## 6. The cross-link index

A single localStorage key, `octoworks:v1:index`, holding a flat map from artefact ID to index entry. The index is **derived** from the bodies — rebuilt on every write that affects refs. Cheap because artefacts are small and writes are local.

```ts
export interface IndexEntry {
  id: string;                              // ULID
  type: ArtefactType;
  outgoing: Ref[];                         // what this artefact points to
  incoming: Ref[];                         // what points at this artefact
  updatedAt: string;                       // copied from envelope
}

export type CrossLinkIndex = Record<string, IndexEntry>;
```

**Rebuild rules:**
- Triggered on every write to any artefact (set / patch / delete / undelete).
- For the changed artefact: extract `outgoing` from the new body, diff against the previous `incoming` of every referenced target, update each target's `incoming`.
- For undelete: same as create.
- For permanent delete (§7): the artefact is removed from the index entirely; previously-`incoming` references on other artefacts become "dangling" chips.

**Reads of the index** are O(1) per artefact; the landing page does a single `JSON.parse` of one key.

**Validation:** the index is treated as cache. On read, the cross-link layer can detect drift (e.g., a `Ref` in the index doesn't resolve to a body) and trigger a rebuild. Never trust the index for correctness; the body is canonical.

---

## 7. Soft delete and the undelete window

Every delete is a soft delete. The body stays in localStorage under its original key; a tombstone entry is added to `octoworks:v1:deleted`.

```ts
export interface Tombstone {
  id: string;                              // ULID
  type: ArtefactType;
  deletedAt: string;                       // ISO 8601
  purgeAfter: string;                      // ISO 8601, deletedAt + 30d
  byUser: "self";                          // future: shared deletes
}
```

**Behaviours:**

- **Within the 30-day window:** every `read(artefactId)` returns the body, with a `deletedAt` field set on the envelope. Tools that surface a deleted artefact render a "this was deleted 3 days ago" chip with an **Undo** button. Cross-link chips pointing at the deleted artefact render with a struck-through name and the same undo affordance.
- **At 30 days (or on user-triggered "purge now"):** the body and all references to it are removed. The cross-link index is rebuilt. References on other artefacts become **dangling**: they render as `(missing: plan-3)` with a one-click "remove this reference" action.
- **On undo:** the tombstone is removed, the body's `deletedAt` is cleared, the cross-link index is rebuilt. No data loss.
- **Listing in the UI:** deleted artefacts are hidden from the default list view. The "Trash" view (in every tool) shows them with restore / purge actions.

**Why soft delete:** the cross-link graph is dense enough that an accidental delete of a plan would otherwise leave dozens of dangling references in the user's Risks, Decisions, Specs, and Statuses. Soft delete makes the mistake cheap.

---

## 8. Refs validation per field

Each ref-typed field in a body is validated at write time. The rules below are enforced by Zod refinements on each `BodySchema`.

| Field | Allowed ref types |
|---|---|
| `Decision.supersedes`, `Decision.supersededBy` | `decision` |
| `Spec.source` | `plan` |
| `Spec.linkedDecisions[]` | `decision` |
| `Risk.linkedTo[]` | any (typically `plan` / `decision` / `spec`) |
| `Status.source` | `plan` |
| `Status.decisionsMade[]` | `decision` |
| `Status.risks[]` | `risk` |
| `Plan.<node>.notes` (text) | any (refs are extracted from text, not field-typed) |
| `Decision.context` (text) | any |
| `Spec.approach` (text) | any |
| `Spec.openQuestions` (text array) | n/a (no refs in these strings) |

The validator lives in `packages/core/validation.ts` and is reused by `set` / `patch` / `shareLink.load`.

---

## 9. Time and date model

- **Timestamps** (`createdAt`, `updatedAt`, `deletedAt`, `purgeAfter`): ISO 8601 with `Z` timezone, millisecond precision. e.g. `"2026-06-07T15:08:00.123Z"`.
- **Status ranges** (`rangeStart`, `rangeEnd`): ISO 8601 *date* strings, `"YYYY-MM-DD"`. Lexicographic comparison matches chronological.
- **ULID timestamp** is authoritative for ordering. `updatedAt` is a secondary, human-facing timestamp.
- **No local-time storage.** The user's local timezone is applied at render time only. A "compose status for last week" feature resolves "last week" against the user's local timezone and converts to UTC ranges before reading artefacts.

---

## 10. The Plan graph: cycle prevention and integrity

The Plan's node graph is a tree (or DAG) rooted at `goalId`. The store enforces:

- **No cycles.** On every write, the cross-link layer runs a DFS from the modified node. If a back-edge is found, the write is rejected and the user is shown a list of nodes that would form the cycle.
- **Children must exist.** Every child ID in a `Node.children` array must exist in `Plan.nodes`. Orphaned refs are rejected.
- **Goal must exist.** `Plan.goalId` must be a key in `Plan.nodes`.
- **Milestone node IDs must exist.** Every `Milestone.nodeIds` element must be a key in `Plan.nodes`.

These are runtime checks, executed by `validatePlan(plan)`, returning `{ ok: true } | { ok: false, errors: string[] }`.

---

## 11. Schema versioning and migration

`schemaVersion: 1` is mandatory on every artefact. A change that breaks shape is a new version.

```ts
// packages/core/migrations.ts
export type Migration = (raw: unknown) => unknown;
export const migrations: Record<number, Migration> = { /* 1 -> 2, etc. */ };

export function migrateToCurrent(raw: unknown): ArtefactByType<ArtefactType> {
  let v = (raw as any).schemaVersion;
  let cur = raw;
  while (v !== CURRENT_VERSION) {
    cur = migrations[v](cur);
    v = (cur as any).schemaVersion;
  }
  return cur as any;
}
```

`CURRENT_VERSION = 1` for now. On read, every artefact flows through `migrateToCurrent` before being handed to the consumer. The migration runner is the only place that touches raw localStorage values.

Migrations must be **pure functions** with no I/O. They are tested against fixtures.

---

## 12. Share-link format

The share link is the artefact JSON, base64url-encoded into the URL hash. No server.

```
https://octoworks.app/planner/#p=<base64url(JSON.stringify(artefact))>
https://octoworks.app/decisions/#p=<base64url(JSON.stringify(decision))>
https://octoworks.app/risks/#p=<base64url(JSON.stringify(risk))>
https://octoworks.app/specs/#p=<base64url(JSON.stringify(spec))>
https://octoworks.app/status/#p=<base64url(JSON.stringify(status))>
```

**Cross-link navigation (a *link to* an artefact, not a copy):**
```
https://octoworks.app/planner/?ref=plan:01HXYZ...
https://octoworks.app/planner/?ref=plan:01HXYZ...&node=node-01HABC...
```

**Loading a share link:**
1. Parse the hash. Decode the base64url. Run `JSON.parse`.
2. Run `migrateToCurrent` on the parsed artefact.
3. Run the body schema (Zod) to validate.
4. If valid, present the artefact with a banner: "Imported a shared Plan. Save to your workspace?" with a **Save** button that writes it to localStorage (assigning a new ULID, preserving `schemaVersion`, refreshing `createdAt`).
5. If invalid, present an error explaining the failure (corrupt JSON, schema mismatch, unknown ref) and offer a "Download the raw JSON" link.

**Cross-link nav loading:**
1. Read the `ref` query param. Parse it as a Ref.
2. Look up the artefact in localStorage. If missing, render the "missing artefact" placeholder.
3. If present, open the target tool, load the artefact, scroll to / highlight the section if `node` is set.

---

## 13. Concurrent edits and conflict handling

- Single-tab is the v1 assumption. Two tabs editing the same artefact: last write wins. We store `updatedAt` on every write; if the in-memory copy's `updatedAt` is older than the stored one at flush time, we keep the stored one and surface a non-blocking toast: "This artefact was updated in another tab. Reloaded."
- Multi-tab is detected by listening to the browser's `storage` event. On a `storage` event for a key the current tool has open, the tool reloads from storage and re-renders. The user is shown a toast, not a modal.
- True concurrent edit (v1.0+ with cloud sync) is out of scope.

---

## 14. The Status tool's diff algorithm

The first cross-tool computation. Documented here so the contract is clear.

Given a `Status.source` (a Plan) and a `rangeStart` / `rangeEnd`:

1. Resolve the Plan. Walk its `nodes`, build a set of node IDs.
2. For every artefact in localStorage, check whether it references any of those node IDs (via `Ref.id` in `Risk.linkedTo`, `Spec.source`, etc.) — *or* references the Plan itself.
3. For each candidate, compare `updatedAt` against `[rangeStart, rangeEnd)`. Keep those in range.
4. **Decisions in range:** candidates with `type === "decision"` and `status === "accepted"` and `updatedAt` in range. Sorted by `updatedAt` desc.
5. **Risks in range:** candidates with `type === "risk"` and `status !== "closed"`. Sorted by score (severity × likelihood) desc, then by `updatedAt` desc.
6. **Open questions:** collected from the `openQuestions` field of any `Spec` in range that references the Plan.
7. The user can override every list before saving the Status.

The output is a `Status` artefact with `body` populated as in §5.5. The user can edit it before saving.

---

## 15. What `packages/core` exports

A flat, tree-shakeable surface. The web app imports only what it needs.

| Module | Exports |
|---|---|
| `envelope.ts` | `ArtefactType`, `ArtefactBase`, `makeArtefact`, `isArtefact`, all `Body` types |
| `ids.ts` | `newId`, `isValidId` |
| `ref.ts` | `Ref`, `RefSchema`, `parseRef`, `formatRef`, `extractRefs`, `renderRefs` |
| `storage.ts` | `get`, `set`, `patch`, `remove`, `list`, `subscribe` — the localStorage adapter, one per artefact type |
| `index.ts` | `CrossLinkIndex`, `rebuildIndex`, `getIncoming`, `getOutgoing` |
| `delete.ts` | `softDelete`, `restore`, `purge`, `listDeleted`, `purgeExpired` |
| `share.ts` | `encodeShareLink`, `decodeShareLink`, `importFromShareLink` |
| `validation.ts` | `validatePlan`, `validateDecision`, `validateSpec`, `validateRisk`, `validateStatus` |
| `migrations.ts` | `migrateToCurrent`, `migrations`, `CURRENT_VERSION` |
| `derived/plan.ts` | `criticalPath`, `mvp`, `milestoneBuckets`, `reachableFromStart` |
| `derived/status.ts` | `composeStatusBody` (see §14) |
| `derived/exports.ts` | `toMarkdown`, `toMermaid`, `toJson` per type |

The web app and each per-tool package import from `@octoworks/core`. No tool reaches into localStorage directly; all writes go through `storage.ts` so the index, tombstones, and migrations stay consistent.

---

## 16. Worked example: cross-link lifecycle

1. User opens the Initiative Planner, types a goal, decomposes into 8 nodes, marks 3 as `alreadyInPlace`. The Plan is saved to `octoworks:v1:plan:01HPLAN...`. The index is rebuilt — Plan has no outgoing refs, nothing incoming.
2. User opens the Decision Log, writes a decision. In the **Context** field they type: *"We're doing this because `octoworks:plan/01HPLAN...#node-01HNODE...` is on the critical path."* On save, the Decision is stored at `octoworks:v1:decision:01HDEC...`. The cross-link layer extracts the ref, finds the Plan in the index, adds `decision:01HDEC...` to the Plan's `incoming[]`. The landing page activity stream now shows "Decision ADR-001 added, references Plan-X node 3."
3. User opens the Initiative Planner, clicks the Plan. The **Referenced by** panel on the goal node shows the Decision.
4. User deletes the Decision. The Decision body is preserved, a tombstone is written. The Plan's `incoming[]` is updated to remove the reference. The Decision still appears in the Plan's "Referenced by" panel with a struck-through name and an **Undo** button.
5. User clicks **Undo**. The tombstone is removed, the Plan's `incoming[]` is restored.
6. The user pastes the Plan's share link into a teammate's chat. The teammate opens it, sees the Plan banner with a **Save** button. The link is `https://octoworks.app/planner/#p=<base64url(plan)>`; the Plan has no incoming refs, so the teammate's save is clean.

---

## 17. Open issues to resolve before scaffold

| # | Issue | Proposed resolution |
|---|---|---|
| 1 | ULID library: `ulid` (npm) vs `ulidx` vs hand-rolled. | Use `ulid` (well-maintained, 0 deps). |
| 2 | Zod version: v3 vs v4. | Zod 3, for ecosystem compatibility (React Flow and other libs we use still target Zod 3 in their docs). |
| 3 | Section anchor for `Plan` nodes: full ULID or short hash? | Full ULID — keeps refs unique even if labels collide; readability cost is acceptable in the share link. |
| 4 | Should we support `octoworks:` refs to *external* artefacts (e.g. a GitHub issue)? | Out of v1 scope. Cross-link model is internal-only. Revisit in v1.0. |
| 5 | The `Risk.linkedTo[]` is typed as "any ref" but in practice almost always a Plan node. Should we tighten it? | Keep flexible. Refining to "plan or decision" is a small UX win and a small validation cost; defer the decision to the Risk spec doc. |
| 6 | `OctoworksPrefs` shape (theme, last tool used). | Defer to a `docs/prefs.md` once the UI starts. |
