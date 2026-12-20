# AGENTS.md — Agent Contract

The full operating contract for every agent working in this project. `CLAUDE.md` is the
summary; this file is the law. When they disagree, this file wins.

## 1. Directory layout

```
project-root/
├── CLAUDE.md                       ← bootstrap + reading order
├── AGENTS.md                       ← this contract
├── .claude/skills/                 ← setup, adopt, contract, build, review, solve (synced copies; edit in agentic-features)
├── .claude/agents/                 ← searcher, performer, lead (subagents for multi-agent mode; synced)
└── context/
    ├── project-overview.md         ← what we're building (developer-owned)
    ├── architecture.md             ← stack + folder structure + boundaries (HARD CONTRACT)
    ├── database.md                 ← state this server owns: Redis keys, TTLs, integrity rules (HARD CONTRACT)
    ├── project-standards.md        ← code standards for all code
    ├── api-rules.md / api-context.md   ← tool design rules + MCP surface: transport, auth, errors, tool / resource / prompt registry
    ├── ai-rules.md                 ← tool descriptions, prompts, untrusted content, cost, evals (HARD)
    ├── progress-tracker.md         ← feature + bug summary, `## Next` resume line
    ├── features/                   ← one file per feature: `NN-<module>.md` + `_template.md`
    ├── bugs.md                     ← every bug for this app
    └── memory/                     ← patterns.md, decisions.md (cross-session knowledge)
```

Application code lives wherever `context/architecture.md` says. Agents never invent
folder structure.

## 2. The workflow

| Stage | Trigger | Reads | Writes |
| --- | --- | --- | --- |
| **Setup** | `/setup` (once per project) | the template's context files | project-overview, architecture, state conventions, feature files, tracker |
| **Adopt** | `/adopt` (once, for a codebase that already exists — including a Spec Kit project) | the code, its specs and docs | the context files, one feature file per existing feature (all `[ ]`), a migration map and a structure-alignment feature; never application code |
| **Contract** | `/contract NN` · `/contract NN lock` (features with tools, resources or prompts, before build) | feature file + API and database files | the feature's `## Contract` (tools, resources, prompts, examples, state keys) + the `Contract` header line; on lock, approved rows in `api-context.md` and `database.md` |
| **Build** | developer asks: "build FEAT-NN" or one capability (the `build` skill) | feature file + context files | code + tests; ticks each capability once it passes the gates |
| **Review** | `/review NN` | feature file + the code | ticks `[x]` every capability that works, `[ ]` what is missing or broken; new bugs in `bugs.md`; sets `Status`; adds the `## Check log` |
| **Solve** | `/solve BUG-NN-x` · `/solve NN` · `/solve all` | `bugs.md` + the code | the fix + a regression test; bug `Status` → `solved`; re-ticks the capability |

Every stage ends by updating the feature `Status`, `context/progress-tracker.md` and its
`## Next` line, running the free consistency check `python3 .claude/skills/feature-build/scripts/kit_check.py` (zero errors),
then `python3 .claude/skills/feature-build/scripts/forge_sync.py` (publishes features and bugs as Forgejo / Gitea
issues — one-way, the files stay the source of truth; it skips itself when not configured), then stops.

### Contract (tool surface — before build)

This is an MCP server: the contract is the tool surface, because a model reads it instead of a
developer. A feature's surface is decided before any code: `/contract NN` drafts `### Tools`
(in place of `### Endpoints`) — for each tool its name, one-line purpose, the description text
exactly as the model will see it, the input schema with every field described, the output
shape, read-only or write, which backend endpoint it calls and who may call it (scope) — plus
`### Resources` and `### Prompts` when the feature has them, with request and result
examples, error codes and state keys, and lists every open question with options. Every write
tool states its confirmation step (preview → `confirmToken` always; whether the input-required
step is also required) and its audit entry. Every tool states how the tenant is
taken from the token — never from an argument. The developer reviews and changes it;
`/contract NN lock` marks the feature's `## Contract` as `Locked <date>` and sets
`- Contract: locked <date>`. Build implements exactly that — anything it does not cover is a
question, never an invention — and `/review` checks the real `tools/list` and results against
it. The registry is the tool registry in `context/api-context.md`. A feature with no tools,
resources, prompts or state keys of its own carries `- Contract: not needed (<reason>)`.

### Lanes — how much process a change needs

Say which lane you are in, and why, in the first line of your reply. The developer can move
it up or down.

| Lane | When | Path |
| --- | --- | --- |
| **Small** | one small change: a typo, copy, a style token, config, a bug with an obvious one-place fix — no new tool, resource, prompt, state key or dependency, no change to a tool name, description or schema, no open decision | change → test if it is logic → gates on the changed files → `kit_check` → one Session notes line. No prototype, contract or plan |
| **Medium** | one capability inside a feature that is already locked, or a bug that needs a few files | build that capability (or `/solve` the bug) → `/review` |
| **Large** | a new feature, tool, resource, prompt or state key; anything touching the tool surface, money, security or permissions | the full path, and build shows its plan and waits for "go" before writing code |

If a change outgrows its lane (a "small" fix turns out to need a new field or screen), stop,
say so, and continue in the right lane.

### Multi-agent mode (optional — the subagents in `.claude/agents/`)

The main session is the **orchestrator**. It may delegate to three subagents; their model is
set in each file's `model:` line and nowhere else.

| Subagent | Default model | Does | Cannot |
| --- | --- | --- | --- |
| `searcher` | haiku | read-only discovery for one feature: files, symbols, what to reuse, whether it is locked | edit, run commands, decide |
| `performer` | sonnet | builds one capability: code, mirrored tests, gates | tick boxes, edit tracking or feature files, decide |
| `lead` | opus | batch only: runs searcher + performer for one group of features and verifies their handoffs | write tracked state, answer the developer's questions |

Routing follows the lane:

| Lane | Orchestrator (main session) | Agents |
| --- | --- | --- |
| Small | any | none — the main session does it; a subagent costs more than the change |
| Medium | opus | `performer` for the capability; `searcher` first when the code is unfamiliar |
| Large (one feature) | opus | `searcher` → `performer` per capability → the orchestrator verifies each handoff |
| Batch (several features at once) | fable | groups → one `lead` per group → `searcher` + `performer` per feature → the orchestrator reconciles |

Rules (HARD):

1. **Plan first.** Before spawning anything for a Large or Batch run, show the plan — features,
   groups, order, what runs in parallel — and wait for the developer's "go".
2. **No blind coding.** A performer starts only from a `search_handoff` with `status: ready`,
   unless the orchestrator waives it and says why.
3. **Only locked work.** A feature whose `Prototype` / `Contract` line is not `locked` (or
   `not needed`), or whose `Depends on` features are not `done`, is not built — in a batch it
   is reported `blocked`, never guessed.
4. **Single writer.** Only the orchestrator ticks capabilities and edits feature files,
   `progress-tracker.md`, `bugs.md` and the registries — from the handoffs, after verifying
   them. Subagents report; `kit_check.py --performer` fails a performer that edited them.
5. **Conflict gate.** Two pieces of work that touch the same file, registry, tool,
   resource, prompt or state key never run in parallel: serialize them, or resolve in the orchestrator's
   integration pass. Group features so that groups do not share these.
6. **Parallel work is isolated.** Performers running at the same time each use their own git
   worktree. Worktrees start from the default branch, so commit the locked specs there first
   and start a batch from a clean working tree.
7. **Batch size follows the dependencies,** not a number: build the dependency graph from the
   `Depends on` lines; only features with no unmet dependency and no shared touchpoint run
   together. Say how many that is.
8. **Completion gate.** Work is "delivered" only after the orchestrator has checked scope,
   re-run the tests, read the gates and confirmed the handoff against the locked contract or
   flows. Delivered is not reviewed: `/review NN` stays a separate stage the developer starts.
9. **Decisions go up, never sideways.** `questions_for_developer` from any handoff reach the
   developer unanswered; no agent settles them.

Batch report (orchestrator → developer), after its own `kit_check`:

```yaml
batch_delivery:
  total_features: <n>
  ran_in_parallel: <n>
  groups: ["GROUP-A", "GROUP-B"]
  features:
    - id: "FEAT-NN"
      group: "GROUP-A"
      status: "delivered | partial | blocked"
      summary: "<one line>"
      capabilities: "<ticked>/<total>"
      files_changed: ["<path>"]
      checks: "pass | fail"
  cross_feature_conflicts_resolved: ["<note>"]
  questions_for_developer: ["<decision needed, with options>"]
  shortcuts: ["<path:line — limit>"]
  remaining_risks: ["<note>"]
  skipped_or_not_checked: ["<note>"]
  next: "/review NN for each delivered feature"
```

### Feature status (derived, never guessed)

| Status | Meaning |
| --- | --- |
| `todo` | no capability ticked |
| `in-progress` | some ticked, or all ticked with open bugs |
| `done` | every capability ticked and no open bug for this feature |

### Bug status

`open` → `needs-decision` → `open` → `solved` · or `wont-fix` (developer only). Only
`/solve` sets `solved`.

## 3. File formats

Feature files follow `context/features/_template.md`. A capability is ticked only with
evidence: a file path and a passing test or command.

`context/bugs.md`: a summary table, then one block per bug, newest first:

```markdown
### BUG-NN-x — <short title>

- Feature: FEAT-NN · Capability: <capability text>
- Severity: critical | important | minor
- Status: open | needs-decision | solved | wont-fix
- Found: YYYY-MM-DD by /review | developer
- Where: `path/to/file:line`
- Expected: …
- Actual: …
- Decision: (question → answer, date)
- Fix: (what changed, which test proves it, date)
```

Bug IDs are `BUG-<NN>-<n>`, never reused.

## 4. Write ownership

| File / section | Writer |
| --- | --- |
| Feature header, Goal, Capability wording, Contract, Notes, Implementation home | developer; agents propose edits, never apply them silently |
| Capability checkboxes, `Status`, `## Check log` | build, review, solve — in multi-agent mode only the orchestrator, never a subagent |
| The `Contract` header line; drafting `## Contract` | `/contract` (the developer's decisions, locked by them) |
| `context/bugs.md` | `/review` (new bugs, design findings included); `/solve` (a bug the developer describes); `/solve` (Status, Decision, Fix); developer (`wont-fix`) |
| `context/progress-tracker.md` | every stage that changes state |
| `context/memory/*.md` | after a build or a solve, new knowledge only |
| `architecture.md`, `*-rules.md`, `project-*.md`, `database.md` | developer; agents only with explicit approval |
| Registries (tools, resources and prompts in `api-context.md`) | build and solve |

Re-read any shared file immediately before writing it; touch only your own section; if it
changed since you read it, re-read and re-apply.

## 5. Verification gates (blocking for build, review and solve)

1. Lint: zero errors on changed files
2. Typecheck: zero errors; suppressions need written reasons
3. Build: the real build command exits 0 (typecheck alone is insufficient)
4. Tests: related old and new tests pass, and every test file follows `context/architecture.md` →
   Test structure: one root `test/` folder with the fixed root files (`main`, `app`,
   `setup`, `helpers`, `e2e/`), every other spec at its mirrored source path — none
   beside source files or inside module/feature folders. 0 collected tests = fail
5. Capabilities: each `[x]` is proven by code + a test or command
6. Standards: placement per `context/architecture.md`; validated, bounded,
   auth-guarded tools; tenant and user only from the token; no unlinked TODO/FIXME; no code nobody asked for (unused options, wrappers,
   speculative abstractions, a new dependency for a few lines — `project-standards.md` → Write
   the smallest complete change);
   duplicated operational mechanics (the same external call, SDK usage or data transformation
   in two places) fail: extract one shared service and call it from both
7. Contract: tool names, descriptions, schemas, annotations, results and error codes match the
   feature's locked `## Contract`; Redis keys and TTLs match `context/database.md`
8. Evals (tool-surface work only): any change to a tool name, description or schema, or to a prompt,
   runs the eval smoke suite and reports scores vs. the baseline; a regression beyond the
   tolerance in `context/ai-rules.md` fails (full suite only with the developer's go-ahead)

## 6. Decisions belong to the developer

Agents never decide alone when a choice changes behaviour, the API contract, the DB schema,
security, money, or a spec's meaning, or when there is more than one reasonable fix. Ask
with options and a recommendation, record the answer, then act.

### How to ask

Adapted from Spec Kit's clarify step (MIT).

- **Only ask what changes the result.** If the docs or the code already answer it, do not ask.
- **One question at a time**, at most **five per step**. More than five open points means the
  feature is not ready: say so and list them instead of asking ten.
- **Every question comes with 2–4 concrete options and one marked Recommended, with the reason
  in a few words.** A short answer is enough: a letter, "yes" / "recommended", or their own words.
- **Record each answer the moment it is given**, where it belongs — the feature file's
  `### Decisions` (`<question> → <answer> (date)`), or `context/memory/decisions.md` for
  project-wide ones — and apply it to the text it changes. Never keep answers only in chat.
- Never ask the same question twice: read the recorded decisions first.

## 7. Context discipline

Read `context/project-overview.md` → `context/architecture.md` →
`context/project-standards.md` → `context/progress-tracker.md` before implementing, plus the
`*-rules.md` / `*-context.md` files for the kind of work. Never implement from the prompt
alone. If a context file is wrong, stop, state the mismatch and the proposed doc change, and
continue only after approval. Code never drifts from docs silently.

- Third-party libraries: before using an API, check the installed version's types or source
  (`node_modules/`, `site-packages/`, pub cache). Never guess function names, options or
  framework behaviour from memory.

## 8. Interaction style

- Stop at stage boundaries; the developer starts the next stage.
- **Keep the developer on the path.** The path is in `CLAUDE.md` → The pipeline. When a request
  skips or reorders a step of its lane (build before `/setup`, build before a locked contract, `/solve`
  before `/review`, a code change that belongs to no feature, a new idea mid-build), do not
  silently follow and do not refuse: say in one or two lines **which step is being skipped, what
  that risks, and the next step on the path**, then ask "follow the path, or continue anyway?".
  If they continue anyway, do it and record the deviation in the tracker's Session notes.
- Every report ends with one line: **where we are on the path and the single next step.**
- Report failures plainly, with output.
- Every report ends with a **Skipped / not checked** line: what was left out or could not be
  verified, and any risk the developer must know — or "nothing".
- Unknowns are marked TBD and surfaced, never invented.
