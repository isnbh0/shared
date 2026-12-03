# Shared Dotfiles & Agent Skills

Personal collection of reusable dotfiles, configurations, and portable `SKILL.md` agent skills for coding agents.

[한국어](README.ko.md)

## Installation

The reusable source of truth is each skill directory under `plugins/<plugin>/skills/<skill>/`. A skill is portable when the full directory contains a `SKILL.md` file and any supporting resources.

### Option A: Copy / Symlink Skills

Use this for any agent that reads `SKILL.md` skills directly. Resolve the target agent's current skill root from its own docs or from the compatibility SSOT in [docs/cross-platform/README.md](docs/cross-platform/README.md).

```bash
# Clone to your preferred location
git clone <repo-url> ~/shared

# Copy the whole skill directory, not only SKILL.md
mkdir -p <skill-root>
cp -R ~/shared/plugins/interview/skills/interview <skill-root>/
```

For automatic updates, symlink the skill directory instead of copying it.

Copy from a fresh clone when you can: a skill that has already run may carry build output. After
first use, `whiteboard` keeps about 400 MB in `node_modules/`.

### Option B: Claude Code Marketplace

The repository also packages selected skills as Claude Code marketplace plugins. First, register the marketplace:

```bash
/plugin marketplace add isnbh0/shared
```

Then install individual skills:

```bash
/plugin install interview@isnbh0
/plugin install clone@isnbh0
/plugin install spex@isnbh0
/plugin install critique@isnbh0
/plugin install macros@isnbh0
/plugin install study@isnbh0
/plugin install gimme@isnbh0
/plugin install promptopt@isnbh0
/plugin install doctype@isnbh0
/plugin install labs@isnbh0
/plugin install merbook@isnbh0
/plugin install system1-machine@isnbh0
/plugin install my@isnbh0
/plugin install whiteboard@isnbh0
```

## Skills

Skills are listed by plain name below. Activation syntax depends on the host and installation method; see the [cross-platform guide](docs/cross-platform/README.md).

### Published (marketplace)

Installable in Claude Code via `/plugin install <name>@isnbh0`:

#### clone

Copies a skill or plugin into a local project for adaptation without installing it.

**Input:** skill/plugin identifier, path, or GitHub URL

- Inspects ambiguous sources and asks the user what to copy
- Proposes a project-local destination and confirms it before copying
- Preserves the complete directory without activating or changing the source

#### critique

External AI critique via CLI tools (Claude, Codex, Gemini, and Pi).

| Skill | Optional inputs |
|-------|-----------------|
| claude | file path, focus |
| codex | file path, focus |
| gemini | file path, focus |
| pi | file path, focus |

- Gets an independent second opinion on specs, code, or recent changes
- **Claude backend:** Runs a configured, review-only Claude Code CLI session
- **Codex backend:** Runs a configured Codex CLI review
- **Pi backend:** Runs a read-only pi review through whichever model provider pi has configured
- **Gemini backend:** Uses the Antigravity CLI (`agy`)

#### interview

Structured requirements discovery through conversational interviews.

**Try it without installing in Claude Code:**

```bash
claude --plugin-url https://github.com/isnbh0/shared/releases/download/interview-latest/interview.zip
```

Like it? Install with the marketplace commands above.

**Inputs:** topic; optional reference path

- Extracts requirements, constraints, and design decisions through guided Q&A
- Supports reference files to anchor discussion around existing artifacts
- Produces timestamped synthesis documents in the workspace

#### study

Document-grounded Socratic study sessions on any URL or local file.

**Input:** URL or local document path

- Calibrates to user familiarity (full study, guided study, or gap check)
- Persists session notes to markdown files with resumption across sittings
- Configurable sessions directory and optional freeform `instructions` for persona/behavior customization

#### spex

Two-phase specification and implementation workflow that separates planning from execution.

Four self-contained skills:

- **write** — Create a spec, commit it, and stop — no implementation
- **write-phased** — Create a multi-phase spec for complex features
- **write-phased-gradual** — Create a rolling phased spec that plans one useful increment ahead
- **implement** — Follow an existing spec, implement, update status, and commit

#### macros

Subagent orchestration workflows and behavior modifiers: map-reduce, chunked sequencing, anytime bulk runs, durable filesystem packets, progressive mental-model calibration, interpretive leeway, agent-environment landscaping, research-backed critique, consensus review, sequential passes, and rigor mode.

- **mapreduce** — Splits tasks into independent chunks, dispatches parallel subagents, consolidates results
- **chunked** — Runs a task as an ordered partition where each iteration may read prior iterations' outputs
- **anytime** — Runs bulk work so partial results are usable at any moment and more time yields more results; the stop condition comes from the conversation
- **packet** — Packages work as a durable filesystem handoff with flexible structure, pauses only work that depends on the return, then validates returned artifacts by their material contract and resumes
- **calibrate** — Aligns a mental model or state through adaptive passes from broad structure to consequential finer distinctions; composes with packet for file-based exchanges
- **leeway** — Grants interpretive latitude where the user intends it, avoiding needless rigidity and literalism without making it a new protocol
- **landscaping** — Shapes the information environment (entry points, docs, state, checks) so capable agents arrive at intended behavior through ordinary judgment rather than accumulated rules
- **doubt** — Spawns a blind subagent that reads code, verifies assumptions against web sources, applies fixes, and reports concerns ranked by severity
- **consensus** — Runs N blind agents on the same job in parallel, merges findings into consensus/unique/conflicts (no edits for concurrent safety)
- **seq** — Runs N serial blind passes with commits between rounds; requires clean worktree
- **rigor** — While active, prioritizes correctness, thorough investigation, and web-grounded verification over minimalism
- **orchestrate** — While active, delegates execution to subagents by default and operates at the high level, conserving context for direction and synthesis; an escape hatch keeps trivial work inline
- **askme** — Shorthand: stop and ask the user to clarify ambiguities or make decisions instead of assuming
- **delegate** — Shorthand: prefer subagents to save context space and parallelize independent subtasks
- **tmi** — Flags content a future reader doesn't need — session residue, defensive justifications, unsolicited caveats; reports by default, edits if explicitly instructed
- **dry-run** — One-shot failsafe: describes what it would do for the activating request instead of doing it, then waits for confirmation
- **timeless** — Shorthand: avoid time estimates (hours, calendar, size-to-time buckets); describe complexity, scope, risk, and ordering instead
- **dredge** — Searches prior coding-agent transcripts for context; checks available prompt histories for exhaustive searches and distinguishes requests whose transcripts are missing. Defaults to the current project, widens scope from query hints, and uses AgentsView when available (with a Claude Code, Codex, and Pi grep fallback)
- **timestamp** — Shorthand: resolve the timestamp value referred to by the user with `date +%y%m%d-%H%M%S`
- **new** — Scaffold a custom macro for a project or user and selected agent hosts from one source directory; user-scope macros default to a `my-` name prefix

#### my

An incubator for skills and macros I keep using. See the [plugin overview](plugins/my/README.md) for the full list.

The plugin includes principles, grounding, layout-grounding, aspects, space-race, tightloop, editorial-ko, editorial-standards, hemingway, slow-down, proofread-ko, gauntlet, design-feedback, findable, debrief-manifesto, deputy, visual-grounding, tractatus, simple-now, crazy-boss, complexity-panel, spex, video-knowhow, and codex-image-gen. Most are activated only by explicit request. The video-knowhow skill bundles one person's practice notes on making video with code, with a starter and a runnable showcase, and activates when an agent makes or reviews such a video. The spex skill requires the separate spex plugin; tractatus bundles its own renderer and uses `.agents/skill-configs/my-tractatus/` for its output directory when the user does not give a path.

#### gimme

User-invoked inversion of delegation — hand the agent a request and get back a filesystem bundle you can act on.

- Writes a timestamped bundle with `checklist.md`, `notes.md` (template with pre-labeled paste slots), and an empty `dropbox/` directory for file artifacts
- Each checklist item has action / why-it's-on-you / drop-path so results land somewhere the agent can pick up without further direction
- Secrets never enter the bundle — API keys and tokens get a store command for your OS secret store, so the bundle names only the reference
- Optional `launch_command` config (e.g. `cursor {path}`, `code {path}`, `open {path}`) opens the bundle in your editor immediately
- Never self-invoked — only runs when you explicitly activate the gimme skill

#### promptopt

Artifact-backed prompt optimization workflow for application prompts, prompt builders, agent instructions, routing prompts, and LLM workflows.

- Collects user-owned target behavior, output contract, train/val cases, and acceptance criteria before optimizing
- Writes all optimization artifacts to its own run workspace instead of editing source files
- Maintains baseline outputs, candidate ledger, optimizer state, and a decision record

#### doctype

One plugin with two independent document skills: **zoomdoc** and **tractatus**. Install `doctype` to receive both, or copy either skill directory directly:

```bash
cp -R ~/shared/plugins/doctype/skills/zoomdoc <skill-root>/
cp -R ~/shared/plugins/doctype/skills/tractatus <skill-root>/
```

The former `zoomdoc@isnbh0` plugin identifier is retired; use `doctype@isnbh0`. Existing zoomdoc HTML documents remain usable.

**Try both skills without installing in Claude Code:**

```bash
claude --plugin-url https://github.com/isnbh0/shared/releases/download/doctype-latest/doctype.zip
```

**zoomdoc**

Authors accessible, self-contained semantic-zoom HTML documents while preserving ordinary semantic structure.

- Uses document-defined ordered detail levels and optional editorial profiles instead of a fixed article ontology
- Supports arbitrary semantic HTML, including nested sections, figures, definition lists, tables, code, media, and footnotes
- Uses native radio and disclosure controls, explicit `hidden` state, and a complete finest-level JavaScript-disabled fallback
- Ships an accessible renderer and validator with optional strict coverage for source transcriptions

**tractatus**

Writes a numbered nested Markdown outline and renders it as a self-contained, read-only HTML page with collapse, expand, deep links, and keyboard navigation. A user-provided output path takes precedence; otherwise the skill reads `.agents/skill-configs/tractatus/` configuration and asks once for an output directory when unconfigured.

Pages containing math request MathJax 3.2.2 and fonts from `cdn.jsdelivr.net` when online; TeX source remains visible offline.

#### labs

Experimental skills backed by deterministic local toolchains.

- **pictogram** — Authors and validates a constrained XML pose description, then compiles it into
  deterministic SVG
- Saves the DSL source and SVG together in a timestamped workspace bundle
- Includes a Rust validator/compiler, RELAX NG schema, versioned visual canon, and example

#### merbook

Semantic Mermaid diagram archetypes and composable patterns for purpose-driven flowcharts.

Four self-contained skills, invoked by name:

- **action-flow** — Every arrow is a one-way action initiated by its source toward its target; explains who acts on whom
- **artifact-process-flow** — How processes consume or consult durable information and what they produce
- **multi-view** — What stays stable across two or more views of one shared graph and what each view changes
- **numbered-edges** — Explicit steps, phases, or ordering on selected edges under a declared scope

#### system1-machine

Design a system around many cheap, low-latency judgments rather than one expensive call,
such as those from TypeSafe's Jev or another System One model.

- **system1-machine** — Decomposes a problem into judgments, deterministic operations, and the
  artifacts between them, so the design question becomes what machine to build rather than what
  prompt to write
- A design skill, not an integration skill: API contracts stay with the substrate's own docs,
  with a Jev reference covering only the properties that constrain a design

#### whiteboard

Opens Mermaid files as tabs on a shared local whiteboard, synced both ways between the files and
the browser. You start it with your host's skill selector (see the
[cross-platform guide](docs/cross-platform/README.md)); the agent does not load it on its own.

- One page holds every open file as a tab, with a live preview and an editor
- The agent and the person edit the same file, and each side's changes reach the other within a moment
- An unsaved draft that collides with a file change offers "Reload from file" or "Overwrite file"
- `wb shot` renders a diagram to PNG, so the agent can look before describing it
- With merbook also installed, the agent can use its skills to decide what a flowchart's arrows
  mean

Requires Node 24 or later and pnpm 9 or later. The first `wb open` downloads about 400 MB of
dependencies and starts a small local server, which keeps running after the session and exits after
30 minutes with no page open. The first `wb shot` downloads a headless browser of about 100 MB.
Open tabs last only while the server runs.

### Other (copy / symlink)

Available in the repo but not published to the marketplace. Install via symlink or copy:

```bash
cp -R ~/shared/plugins/<plugin>/skills/<skill> <skill-root>/
```

Direct installs use the skill's frontmatter `name`, which matches its source directory in this repository.

#### phaser

Battle-tested patterns and best practices for Phaser 3 game development.

Passive knowledgebase intended for semantic activation during Phaser work.

- Multi-scene flow, object pooling, and physics patterns
- Performance optimization and common pitfall avoidance
- Architecture guidance for game projects

#### report-writer

Structured technical analysis and debugging reports with standardized sections.

**Optional input:** topic

- Generates timestamped reports (debugging, analysis, implementation)
- Standardized sections: Executive Summary, Key Findings, Root Cause Analysis, Recommendations
- Evidence-based documentation with code references

#### rigorous-debug

Evidence-based debugging protocol using the scientific method.

- Requires one-time project-specific initialization before first use
- Enforces hypothesis → experiment → conclusion cycles
- Prevents assumption-driven debugging with structured evidence gathering

## Workspace Configuration

File-producing skills (interview, spex, report-writer, macros, study, gimme, promptopt, pictogram, tractatus, codex-image-gen, and the tractatus skill in my) support configurable workspace directories with layered precedence (first match wins):

1. **Explicit override** — ask to use a specific workspace directory for this run
2. **Local config** (`.agents/skill-configs/<skill>/config.local.yaml`) — gitignored, personal overrides
3. **Project config** (`.agents/skill-configs/<skill>/config.yaml`) — committed to repo, shared with team
4. **Legacy fallback** (`.claude/skill-configs/<skill>/`) — only for skills that shipped older config paths

There are no built-in defaults for most file-producing skills. Ask for output configuration only when the request and existing configuration do not supply it. Output follows the `.agent-workspace/<folder>` convention (`specs`, `reports`, `interviews`, `macros`, `study`, `gimme`, `promptopt`, `pictograms`).

Use `.agents/skill-configs/` for new configuration. This is a provider-neutral convention defined by this repository, not an Agent Skills ecosystem standard. The `.claude/skill-configs/` path is retained only as migration support for skills that previously used it; new skills do not need to add that fallback. Review legacy fallback removal after 2027-01-31.

The codex-image-gen skill generates new images, or edits local reference images, through an authenticated Codex installation using its bundled runner. It activates only by explicit request, preserves original bytes, reports measured metadata, and recovers interrupted jobs without regenerating. Output configuration lives under `.agents/skill-configs/codex-image-gen/`; explicit output paths take precedence.

## Other Agentic Tools

These skills use the Agent Skills `SKILL.md` format. Provider-specific install roots and activation notes live in the [cross-platform guide](docs/cross-platform/README.md); avoid copying those details into other docs.

## License

Personal use — adapt and modify as needed for your own projects.
