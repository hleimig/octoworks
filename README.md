# Initiative Planner — Product Spec

> **Name:** **Octoworks** — `octoworks.app`
> **Status:** Draft v0.1
> **Source inspiration:** [A framework for initiative planning](https://higgorleimig.com/posts/2026-02-20-a-framework-for-initiative-planning/)
> **Scope:** this spec covers the **initiative planner** (first tool) and the broader product family.

---

## 1. Problem

Planning a non-trivial initiative (an epic, a cross-team program, a product launch, a multi-month migration) is a skill the industry rarely teaches. People learn it by trial and error, and most frameworks that exist (Critical Path Method, Work Breakdown Structure) are heavy and academic — they assume a known scope and a planning expert.

In practice, the hard part is **figuring out what needs to be true** in the first place. Once you have that, sequencing it into an MVP and milestones is mechanical.

## 2. The insight

The framework behind this tool is one recurring question, applied backwards from the goal:

> *"What needs to be true so X is true?"*

The tool turns that question into a guided interaction. The user stops facing a blank page and instead walks a tree of preconditions backwards from their finish line. From the resulting dependency graph, the tool derives the things that humans get wrong manually:

- the **critical path** (the must-haves for an MVP),
- the **starting points** (things already in place),
- **milestone groupings** (clusters of work that ship a usable slice),
- the **parallelisable work** (work that can start before upstream is done).

## 2.5 The product family

The planner is the first tool. The collection will grow to cover the *thinking* side of building — small, focused, no-account tools that produce pasteable artifacts.

**Tier 1 — build first:**
- **Initiative planner** — *this spec.*
- **Decision log (ADR writer)** — *we decided X over Y because Z.*
- **Spec / RFC generator** — *zoom into a node, get a 1-page spec.*
- **Risk / unknown register** — *what could go wrong, what are we unsure about.*
- **Status update generator** — *pulls from plan + risks + decisions → pastable update.*

**Tier 2 — later, after the planner ships:** user journey mapper, pre-mortem, trade-off matrix, kickoff doc generator.

**Shared principles across the collection:** no accounts, localStorage by default, pasteable outputs (Markdown / Mermaid / JSON), one-screen-per-tool, ~15-minute sessions, unified visual identity so the site feels like one workshop, not scattered tools.

**Repo strategy:** the planner ships in its own repo. Subsequent tools may share a repo (as separate pages) or split out once they outgrow shared scaffolding — decide after the planner is shipped.

## 3. Users and use cases

### Primary persona: engineering IC / tech lead
- Mid-to-senior engineer or EM planning a 1–3 month initiative with their team.
- Knows the goal, fuzzy on the steps, no time for a project-management degree.
- Wants a sharable artifact by the end of the session.

### Secondary persona: PM / product lead
- Same problem from the other side of the table.
- Uses it to align with engineering on scope and milestones.

### Tertiary persona: founder / solo builder
- Planning a v1 of a product or a major pivot.
- Uses the tool to think through what to build first.

### Out of scope (v1)
- Real-time multi-user collaboration.
- Cross-plan / cross-team dependency tracking.
- Granular resource / capacity planning.
- AI-suggested decompositions (deferred to v2).

## 4. Core experience

The whole product is one screen, one loop.

### 4.1 The loop

1. **Goal input.** User types the end state ("Customers are notified of suspicious activity in our platform").
2. **Decompose backwards.** Tool asks: *"What needs to be true so this is true?"* User adds one or more preconditions as children.
3. **Repeat** for any child, recursively, until the user hits things that already exist (starting points) or no longer needs to decompose.
4. **Annotate.** For any node, the user can:
   - Mark **already in place** (rendered green).
   - Mark **must-have for parent** — i.e. critical for the parent's success (rendered red border).
   - Add a free-text note.
5. **View derived artifacts.** As the user annotates, the tool continuously renders:
   - The **full dependency graph** (tree-style or free-form layout).
   - The **critical path** in red (must-haves traced from goal to a green starting point).
   - The **MVP** as a checklist.
   - **Milestone candidates** — non-critical-path nodes clustered into 2–4 groups.
6. **Export.** Markdown checklist, Mermaid diagram, JSON, or a shareable link (deep-link that restores the plan from URL state).

### 4.2 Visual conventions (matching the source post)

- **Start / end nodes** in distinct colors (e.g. blue for goal, green for starting points).
- **Critical path** in red.
- **Optional / non-critical** nodes neutral.
- **Milestone groups** with a subtle background tint or a containing shape.

The color coding is not decorative — it directly mirrors the post's own conventions, which lowers the learning curve for anyone who's read it.

### 4.3 The "no blank page" guarantee

The tool never asks the user to do something with nothing on screen. Every interaction either:
- shows the current graph with a node highlighted ("add preconditions to this"),
- or shows a derived view (MVP, milestones) that's always non-empty once the user has typed the goal.

## 5. Information architecture

Single page, three regions:

```
┌──────────────────────────────────────────────────────────────┐
│  Top bar: plan title · save · export · share link            │
├──────────────────────┬───────────────────────────────────────┤
│                      │                                       │
│  Graph view          │  Right rail (context-sensitive):      │
│  (zoom / pan / drag) │   - Selected node details             │
│                      │   - "What needs to be true?" prompt   │
│                      │   - Notes, annotations, links         │
│                      │   - Per-child "must-have" toggles     │
│                      │                                       │
├──────────────────────┴───────────────────────────────────────┤
│  Bottom: derived views (tabs): Graph · MVP · Milestones ·   │
│          Notes                                                  │
└──────────────────────────────────────────────────────────────┘
```

Tabs in the bottom region are generated artifacts, always live, always editable in their own way (e.g. milestones can be reordered; MVP items can be unchecked to de-prioritise).

## 6. Data model

> The Initiative Planner's data model is the Plan / Node / Milestone shape below. The **unified** data model for the whole suite (envelope, cross-link refs, all 5 artefact types, the index, soft-delete, migrations) lives in [`docs/data-model.md`](docs/data-model.md). This section covers only the planner-specific shape.

```ts
type NodeId = string;          // uuid v4
type PlanId = string;

interface Plan {
  id: PlanId;
  title: string;
  goalId: NodeId;              // pointer to root
  nodes: Record<NodeId, Node>;
  milestones: Record<string, Milestone>;
  createdAt: string;           // ISO 8601
  updatedAt: string;
  schemaVersion: 1;
}

interface Node {
  id: NodeId;
  label: string;               // the precondition statement
  notes?: string;              // free text
  children: NodeId[];          // "what needs to be true so this is true?"
  alreadyInPlace: boolean;     // green: this is a starting point
  // Per-parent must-have marker. criticalFor[parentId] === true means
  // this node is on the critical path between itself and parentId.
  // Stored as a map so the same node can be critical for one parent
  // and optional for another (rare but allowed).
  criticalFor: Record<NodeId, boolean>;
}

interface Milestone {
  id: string;
  title: string;
  nodeIds: NodeId[];           // nodes shipped in this milestone
  order: number;               // sequence in the plan
}
```

### Derived state (computed, never stored)
- **Critical path**: from `goalId`, follow `criticalFor[parent] === true` edges recursively. Any node reachable from goal via an unbroken chain of `criticalFor: true` is on the critical path.
- **MVP**: the union of all critical-path nodes.
- **Starting points**: nodes with `alreadyInPlace === true`.
- **Reachable from start**: any green node with a path to the goal via critical edges.

## 7. Algorithms

### 7.1 Critical path computation
Standard graph traversal. For each node, a boolean `isOnCriticalPath` is true if there's a path `goal → node` where every edge has `criticalFor[parent] === true`. Linear in node count.

### 7.2 Milestone suggestion
v1 heuristic:
1. Take the set of non-critical-path nodes.
2. Group by **connected component** in the dependency graph (excluding the goal).
3. For each component, sort by topological depth (closer to goal = later milestone).
4. Optionally, let the user drag nodes between milestone buckets.

A future improvement: use the post's "user journey" hint — ask the user to tag a few anchor nodes as journey endpoints, and use those as milestone boundaries.

### 7.3 Parallelisable work
Any node whose ancestors are all in earlier milestones (or in the MVP) is parallelisable. Surface this in the milestone view with a small "↗ can start in parallel with milestone N" badge.

## 8. Interaction details

### 8.1 Adding a child
- Click on a node → right rail shows the node.
- "Add precondition" input is focused by default.
- User types a statement, hits Enter, child appears connected to parent.
- Tab to add a sibling without leaving the input.

### 8.2 Marking "already in place"
- One click on the node, or a checkbox in the right rail.
- Node turns green. All descendants are no longer reachable from "not in place" — which the tool surfaces as a hint: *"everything downstream of this is now derivable from a starting point."*

### 8.3 Marking a child as must-have
- For each child of the selected node, a small toggle in the right rail: ⚪ "must-have" / "optional".
- Critical-path highlighting updates live.

### 8.4 Editing a label
- Double-click on the node, or edit in the right rail.
- Inline rename, no modal.

### 8.5 Deleting a node
- Removes node and all its descendants (with confirmation showing the count).
- Alternative: "orphan this node" — keep children, drop the parent edge. Useful for splitting.

## 9. Export

- **Markdown** — headings per milestone, checklists per node. Pastable into a Notion/Confluence page.
- **Mermaid** — `graph TD` block, color-coded. Pastable into any markdown renderer.
- **JSON** — full plan, round-trippable.
- **Share link** — base64-encoded plan in URL hash, no server needed. Optional v1.1: short-link service.

## 10. Persistence

v1: **localStorage only.** One active plan at a time. "Save as..." lets the user keep multiple named plans.

v1.1: optional import/export to JSON file, so plans can be shared manually and version-controlled.

v2: optional cloud sync. Defer until there's evidence people want it.

## 11. Tech stack (proposed)

| Concern | Choice | Why |
|---|---|---|
| Build | **Astro** + TypeScript | The planner is a React island inside the Astro site (see PLAN.md §3.2). Astro uses Vite under the hood. |
| UI | **React** | Familiar, large ecosystem, fine for this scope. |
| Graph | **React Flow** | Purpose-built for node-graph UIs, MIT, small. |
| State | **Zustand** | Tiny, no boilerplate, easy to serialise. |
| Styling | **CSS modules** or **Tailwind** | Whichever you prefer; no opinion. |
| Hosting | **Vercel** or **GitHub Pages** | Static, free, fast. |
| Storage | **localStorage** | Zero infra for v1. |
| Tests | **Vitest** + **@testing-library/react** | Standard. |

No backend in v1. The whole product is a static site; the Initiative Planner is the one React island that needs hydration (see PLAN.md §3).

## 12. Phasing

### v0.1 — MVP (single user, local only)
- Goal input + recursive "what needs to be true?" decomposition.
- Mark nodes as already in place, mark children as must-have.
- Live graph + critical path + MVP checklist.
- Milestone suggestion (heuristic).
- Export to Markdown, Mermaid, JSON.
- localStorage persistence.

### v0.2
- Share link (base64 in URL hash).
- Multiple plans / plan switcher.
- Import / export JSON file.
- Better milestone editing (drag between buckets, rename).

### v0.3
- User-journey anchoring.
- Notes per node.
- "Open questions" view (nodes the user has flagged as unclear).

### v1.0
- Authentication, cloud sync, plan history.
- Cross-plan references ("this plan depends on plan X").

### v2.0
- Real-time collaboration.
- AI-assisted decomposition suggestions.
- Integration with Jira / Linear / GitHub Issues.

## 13. Non-goals (explicit)

- **Not a project management tool.** No time tracking, no resource planning, no Gantt charts. If you want that, use Jira.
- **Not a documentation tool.** The export is for handing the plan to a doc system, not for hosting it.
- **Not an estimation tool.** No story points, no hours, no deadlines. The output is a *strategy*, not a *schedule*.
- **Not a tutorial on the framework.** The tool assumes you understand "what needs to be true so X is true?". A short primer links to the blog post for the first-time user.

## 14. Open questions

1. **Naming / domain.** ✅ Resolved: **Octoworks** at `octoworks.app`. Reasoning: octopus → many arms → a *suite* of tools; forge → crafting, building. Domain availability confirmed.
2. **License.** MIT is the default; revisit if a commercial angle emerges.
3. **Branding.** ✅ Palette drafted in PLAN.md §5.2. v0.1 ships with the draft; visual sign-off scheduled for v0.3 (alongside the Risk Register release).
4. **Analytics.** None in v0.1. PostHog or Plausible from v0.2 if at all.
5. **Mobile.** Not designed for mobile. Acceptable to not work well there in v1; revisit if asked.

## 15. Success criteria (v0.1)

A user with a 1–3 month initiative in their head can:
1. Open the app (no signup, no install).
2. Within 15 minutes, produce a dependency graph, an MVP checklist, and a 2–4 milestone breakdown.
3. Export it to Markdown and paste it into their team's wiki.
4. Come back the next day and pick up where they left off (localStorage).

If a non-engineer friend can use it without a tutorial, that's the bar.
