# SPUD

**S**pec-driven **P**roduct **U**X & **D**omain logic (SPUD).

A VS Code extension. Search for "spud".

![](./resources/vscode.png)

Opinionated product design guide rails (with write-time validation) for product designers in the AI era.

Forcing structured, schema-validated decisions on personas, journeys, priorities, tokenomics math and design, before codegen, saves massive iteration burn.

Problem: people set out to build a product without having fully thought through **what** they want to build. When there is ambiguity on **what** to build, many development iterations are burned as you figure-it-out-as-you-go.

Solution: SPUD is a specification-first approach to product development that guides you (in an opinionated way) to create user journey and business process flows *up-front*; thereby making it easier for an AI to know **what** you want and build more effectively.

SPUD enables you to quickly generate flow diagrams that are both human (.svg files) and machine -readable (.dot files). Machine-readable product and business specifications can be used to more effectively guide an AI agent towards building a well-specified product. 

SPUD's approach reduces iteration cycles and reduces the time it takes to build an end-to-end product while forcing you, a human, to *think up-front* and articulate at a high level **what** you're building *prior* to any implementation.

- Compiler-like checks for product thinking: Cross-file referential integrity (DESIGN → UJ → BP, PRD → personas/FUNC_REQ, tokenomics segment sum = total_supply, duplicate ID detection) catches contradictions at write-time instead of mid-build.

- Superb human + AI authoring UX: Soft-deleting with ~~...~~, purple open_questions, and explicit lifecycle states (draft / active / frozen / retired) give an AI agent unambiguous instructions on what to build, what to skip, and what's still undecided — without losing history.

- git-native & dual-readable: Plain YAML diffs cleanly in PRs, while auto-generated SVGs/Markdown let humans review visually without maintaining separate Figma/Notion/Confluence docs.

Tip: don't over-specify spud boilerplate. If you have a simple page (e.g. terms and conditions, contact page, etc.) stay lean on the spec and keep the momentum high and don't bother writing boilerplate.


![SPUD](./resources/logo.png)

## Types of processes that spud supports:

1. business-process-as-code
2. user-journey-as-code
3. product-roadmap-as-code
4. tokenomics-as-code
5. product-requirement-document-as-code
6. strategic_foundation-as-code
7. design-as-code
8. --more coming soon!--

Note: Saving a PRD, BPAC, roadmap, tokenomics or UJAC document creates a default `config-spud.yaml` in its parent folder when no shared SPUD configuration exists there. The file starts with the shared personas, user acquisition stages and roles; existing shared configuration files are left untouched.

UJAC `user_acquisition_stage` values autocomplete from the IDs in `spud.config.user_acquisition_stages`, both for a single value and for list entries.

Visual design documents use `spud.design`. Opening one fills missing template fields and adds coaching comments above `intent` and `principles`; saving generates Markdown in `out/` for active designs and the corresponding status subfolder for drafts and retired designs. The `branding` section captures the brand's personality, logo, palette and typography. `branding.logo` and moodboard images are local image paths relative to the design YAML file and are embedded in Markdown; missing files produce warnings. Each layout page may optionally set `uj` to a sibling UJAC ID from `../ujs/*.y[a]ml`; Spud autocompletes available IDs and validates references. Moodboard URLs are written as links. Set `branding.pallette` to quoted, comma-delimited `#RRGGBB` or `#RRGGBBAA` colors, for example `"#3300ff, #008800, #ff000080"`; the first is primary and the second is secondary. The Markdown embeds a generated palette SVG with progressively smaller swatches up to the fourth color. Subsequent swatches have the same width as the fourth, and transparent colors appear over a checkerboard. Design open questions are highlighted in purple, and struck-through content is omitted from the generated Markdown.

All document types use `spud` as the top-level YAML key, followed by the type key, for example `spud.bpac`, `spud.ujac`, `spud.roadmap`, `spud.tokenomics`, `spud.prd`, `spud.strategic_foundation` and `spud.design`. Active YAML statuses are highlighted dark green in the editor and display a green check mark beside the file in the VS Code Explorer. Frozen YAML statuses (`status: frozen`) indicate a feature is on hold (may be unfrozen later; do not generate), are highlighted dark blue in the editor, tint the filename dark blue with an `F` badge in the Explorer, and route generated outputs to `out/frozen/`.

## Feature requests

If you encounter an issue or want to see a feature, simply open an issue here on github. We'd love to hear from you.


## Screenshots

A picture paints a thousand words...

Business process (yaml):

![](./resources/bp1.png)

Auto-rendered business process (dot diagram):

![](./resources/bp2.png)

User journey (yaml):

![](./resources/uj1.png)

Auto-rendered user journey (dot diagram):

![](./resources/uj2.png)

Roadmap (yaml):

![](./resources/roadmap1.png)

Auto-rendered roadmap (dot diagram):

![](./resources/roadmap2.png)

Tokenomics (yaml):

![](./resources/tokenomics1.png)

Auto-rendered tokenomics (dot diagram):

![](./resources/tokenomics2.png)


## Recommended accompanying VScode extensions:

- Redhat yaml extension
- Error Lens (usernamehw.errorlens)

### Strike-through cues

Wrap YAML text in `~~...~~` to show it struck through and faded in the editor, with the markers hidden but still occupying space. If the marked text is part of an array item, the entire item is faded, including object entries such as NFRs. All renderers omit marked scalar fields and array entries from generated DOT and SVG output and from PRD and visual-design Markdown, without changing the source YAML. Marked items in nested lists are omitted without removing their unmarked parent. Remaining content must still satisfy rendering constraints, including valid step references and token allocations summing to total supply. PRD functional and non-functional requirement IDs may be wrapped without triggering a schema pattern error; NFR references use the unwrapped functional requirement ID.

--------------------

## 1. business-process-as-code

Business processes are written in .yaml

### PBAC Validator

BPAC is a minimalist, opinionated user journey format.

A business process is written in yaml under `spud.bpac` and is designed to be written by and read by non-expert humans, while simultaneously being easily interpreted by a machine.

This is a VS Code extension for validating Business-Process-As-Code (BPAC) YAML files.

BPAC will render your .yaml and produce business process flowcharts that you can use to define, articulate, organise, commmunicate around and operate your business.


## Usage

1. Open a `.yaml` that conforms to the bpac format
3. Run the command `bpac: Validate current file` or let the extension validate automatically on save.


It then highlights any matching problems directly in the active document.

Highly recommended: Error Lens extension

### Next destinations

BPAC start, task, and decision nodes accept a single destination ID or an array
of destination IDs. Each destination must match a task `id` in the same process:

```yaml
next: ASSESS
```

```yaml
next: [FIND, END]
```

The existing array of `{to, condition}` objects remains supported for labelled
arrows, and may be mixed with plain IDs:

```yaml
next:
  - FIND
  - to: END
    condition: no_time_left
```

BPAC draws only the explicitly listed outgoing connections. End tasks still
must not contain `next`. UJAC steps also accept a single ID or an array of IDs;
their explicit `next` destinations replace automatically generated outgoing
connections.

### Business process overview

Saving a BPAC process or its sibling configuration generates `out/groups.dot`
and `out/groups.svg` with a **Business processes** header. All sibling BPAC
processes (`.yaml` and `.yml`) appear as ellipses labelled with filename, process
ID, and name, enclosed by their configured coloured groups.

Define optional groups in `spud.bpac.config.groups` in `config.yaml` or `config.yml`:

```yaml
spud:
  bpac:
    config:
      groups:
        - id: DEFAULT
          name: Default group
          description: General business processes
          color: '#aaffaa'
        - id: SALES
          name: Sales
          description: Sales processes
          color: '#aaddff'
```

Assign a process using `bpac.process.group: DEFAULT.SALES`. Each segment must
match a configured group ID; duplicate configured IDs are rejected. Omit the
field to show the process in a neutral **Ungrouped** ellipse (no implicit
default). Only populated groups and their ancestors are shown. Nested groups
use the same compact, non-overlapping layout as user journeys, implemented in
the shared renderer.

The blue filename opens the source YAML; the rest of its ellipse opens the
individual process SVG. The basename `groups` is reserved for the overview.
Invalid sibling YAML and invalid group configuration/references are reported
as rendering errors. Graphviz must be installed. To regenerate the SVG from
its positioned DOT file, use:

```sh
dot -Kneato -n2 -Tsvg out/groups.dot -o out/groups.svg
```

Rendering regression tests:

```sh
npm run compile && node --test tests/bpac-groups.test.js tests/ujac-groups.test.js tests/output-status.test.js tests/status-validation.test.js tests/paths.test.js tests/editor-decorations.test.js
```

## Rules

- validates task structure by task type
- requires all-caps task ids
- requires all-caps `next.to` targets
- rejects extra keys on `next` objects
- rejects `next` on `end` tasks
- verifies that each `next.to` references an existing task id

## event bus (NATS) integration

Every time a transition to the next task in bpac.tasks:[task] occurs, an event can be fired on NATS. This is a powerful approach for linking your biz process into your organization.

For example, BP_TASK emits with value "BP_SALES_001.ASSESS->IS_TIME_AVAIL"

This reads "A biz process task emits an event. The bp with id BP_SALES_001 transitioned from task.id=ASSESS to task.id=TIME_AVAIL

This is a very powerful approach and allows for:
- logging and auditing of all bp transitions
- isolation and decoupling of tasks
- event-driven architecture
- durable workflows (e.g. temporal.io)
- retry capability

*Note: ensure NATS has Jetstream enabled for persistence*

*Note: ensure all calls are idempotent. This facilitates retries and the saga pattern.*



















------------------------------

## 2. user-journey-as-code

User journeys are written in .yaml

### UJAC Validator

UJAC is a minimalist, opinionated user journey format.

A user journey is written in yaml under `spud.ujac` and is designed to be written by and read by non-expert humans, while simultaneously being easily interpreted by a machine.

This is a VS Code extension for validating User-Journey-As-Code (UJAC) YAML files.

UJAC will render your .yaml and produce business process user journey charts that you can use to define, articulate, organise, commmunicate around and operate your business.

Unlike a BP, a user journey is **outward looking**. A user journey is more wordy and loosely described, whereas a business process is more well-defined and specific.

## Usage

1. Open a `.yaml` that conforms to the ujac format
2. Run the command `pac-validator: Validate current file` or let the extension validate automatically on save.


It then highlights any matching problems directly in the active document.

Highly recommended: Error Lens VScode extension

### Configuration groups

`spud.config.ujac.groups` is an optional array in the shared configuration document. It may be omitted or set to `[]`. Each group requires a unique ALL-CAPS `id` (letters, digits and underscores), a non-empty, non-whitespace `name` and `description` and a six-digit RGB hex `color` (`#RRGGBB`). Unknown group fields are rejected.

```yaml
spud:
  config:
    user_acquisition_stages: []
    personas: []
    roles: []
    ujac:
      groups:
        - id: DEFAULT
          name: Default group
          description: General user journeys
          color: '#aaffaa'
```

An explicit journey `spud.ujac.group` is a group ID or a dot-separated path from
the outermost group to the innermost subgroup, such as:

```yaml
spud:
  ujac:
    # Other journey fields omitted
    id: BROWSE_WEB3
    group: DEFAULT.SUB_GROUP
```

This journey belongs to `SUB_GROUP` inside `DEFAULT`. Define both `DEFAULT` and `SUB_GROUP` as separate entries in `spud.config.ujac.groups`; configuration IDs remain simple IDs, not dotted paths. Deeper nesting, such as `DEFAULT.SUB_GROUP.LEAF`, is supported. Nesting is defined by the journey path; the same configured group may appear under different parents as separate instances in the overview.

Every path segment must match a group `id` in the shared SPUD configuration in the parent resources directory. If no shared configuration exists, the extension also supports `spud.ujac.config.groups` in a sibling `config.yaml` or `config.yml`. Unknown IDs are highlighted at the group value, including when groups are empty, omitted or no configuration exists. The group is optional; omitting it retains the schema's `DEFAULT` annotation without inserting or validating an implicit value.

### Alternate paths in a journey

In `spud.ujac.journey_steps`, omit `path` or set it to `0` for a step on the main
journey. Use a positive integer for an alternate branch. Consecutive steps with
the same positive value make up that branch. The branch replaces the immediately
preceding happy-path step, forks from the happy-path step before it (or the
overview), and rejoins at the next happy-path step. For example, the journey
below keeps `FIRST_IMPRESSION` on the main path and provides an alternate route
through `COMPARE_OPTIONS` and `REVIEW_DETAILS` before `UNDERSTAND`:

```yaml
spud:
  ujac:
    journey_steps:
      - id: AWARENESS
        name: Become aware
        touchpoints: []
        emotions: []
      - id: FIRST_IMPRESSION
        name: Form a first impression
        touchpoints: []
        emotions: []
      - id: COMPARE_OPTIONS
        name: Compare options
        path: 1
        touchpoints: []
        emotions: []
      - id: REVIEW_DETAILS
        name: Review details
        path: 1
        touchpoints: []
        emotions: []
      - id: UNDERSTAND
        name: Understand the offer
        path: 0
        touchpoints: []
        emotions: []
```

Here, `path: 0` is equivalent to omitting `path`. A different positive value,
such as `path: 2`, identifies a separate alternate lane farther to the right;
it does not mean “the second step” or make a branch continue from path `1`.

Any UJAC journey step may also have an optional `next` field containing either
one step `id` or an array of step IDs from the same `journey_steps` list. When
`next` is set, it overrides that step's automatically generated outgoing
connections; list any automatic target you want to retain alongside other
destinations. Each target must match an existing step ID:

```yaml
  journey_steps:
    - id: LOGIN_OPEN
      name: Open the login modal
      touchpoints: []
      emotions: []
    - id: LOGIN_RETRY
      name: Guide the user to try again
      next: [LOGIN_OPEN, LOGIN_SUPPORT]
      touchpoints: []
      emotions: []
    - id: LOGIN_SUPPORT
      name: Contact support
      touchpoints: []
      emotions: []
```

### Business processes supporting journey steps

Each journey step accepts an optional `supporting_bps` array of unique business process
IDs (uppercase letters, digits, and underscores). Omit it or use `supporting_bps: []` when
no processes are linked:

```yaml
  journey_steps:
    - id: LOGIN_INITIATE
      name: Initiate SSO login
      supporting_bps: [AUTH]
      touchpoints: []
      emotions: []
```

Each ID must match `bpac.process.id` declared in a `.yaml` or `.yml` file
directly inside the adjacent `../bps/` directory. For example,
`resources/ujs/login.yaml` can reference `AUTH` declared in
`resources/bps/auth.yaml`; the filename does not have to match the ID.
Configuration IDs, task IDs, and processes in other directories do not count.
Unknown references are highlighted individually in the journey. Unreadable or
malformed process files are reported at `supporting_bps`, rather than silently ignored.

Validation uses unsaved contents of open process files and refreshes open
journeys when adjacent process files are opened, edited, saved, closed, created,
or deleted. These links do not change the journey's diagram connections.

### System journey overview

Journey `ujac.id` values must be unique across sibling journey YAML files.
Duplicates are reported at the ID in each affected open document and identify
the conflicting filenames. Validation includes unsaved edits in open documents
and refreshes when sibling files are edited, created, or deleted.

Saving a `ujac:` journey or its sibling configuration regenerates
`out/groups.dot` and `out/groups.svg` from all journey `.yaml` and `.yml` files
in that directory, with a **User journeys** header. Each journey is an ellipse labelled with its filename,
`ujac.id` (when present), and name, nested inside a larger ellipse using its
configured group's name and
color. Dotted group paths produce nested subgroup ellipses, with each journey
drawn once inside its innermost group and enclosed by all its ancestors. Direct
members and subgroups share their parent's space without overlapping. Rows use
each member's actual dimensions, and group ellipses fit their contents with
compact padding rather than reserving subgroup-sized cells for every journey. Only
groups with journeys or populated descendants are shown. Journeys without an explicit group
appear in a neutral **Ungrouped** ellipse; no implicit `DEFAULT` is inserted.
The blue, underlined filename links to its source YAML. Click the rest of the
journey ellipse in the SVG to open its individual diagram.

The overview uses positioned Graphviz ellipses rather than rectangular clusters.
Render it manually with `dot -Kneato -n2 -Tsvg out/groups.dot -o out/groups.svg`.
The basename `groups` is reserved for the overview. Invalid sibling YAML or
unknown group references are reported as rendering errors.

## Features

- validates task structure by task type
- requires all-caps task ids
- requires all-caps `next.to` targets
- rejects extra keys on `next` objects
- rejects `next` on `end` tasks
- verifies that each `next.to` references an existing task id











-----------------------------

## 3. product-roadmap-as-code

Specify a product roadmap in .yaml file format.

The roadmap document is nested under `spud.roadmap`.

The root value is one roadmap object with an `items` array. The bundled
`resources/roadmap.schema.json` is registered automatically for YAML files with
a `spud.roadmap` key. Each roadmap accepts only `id`, `version`, `status`, `title`,
`description`, `role_id`, and `items` keys; unknown keys are rejected.
Legacy arrays of roadmaps are still supported, but all entries must have the
same status because they share one rendered file.

```yaml
spud:
  roadmap:
    id: PRODUCT_ROADMAP
    version: 0.0.1
    status: draft
    title: Product roadmap
    items:
      - title: Initial release
        description: Launch core features
        date: '2027-01-01'
```

Each item accepts only the following fields:

| Field | Required | Constraint |
|---|---|---|
| `title` | Yes | String, at most 255 characters |
| `description` | Yes | String, at most 2047 characters |
| `date` | Yes | Valid calendar date in `YYYY-MM-DD` format |
| `group` | No | Non-negative number, default `0` |
| `path` | No | Non-negative integer, default `0` |

The `group` and `path` defaults are JSON Schema annotations; validation does not
insert them into the YAML document. Consumers should treat an omitted `group` or
`path` as `0`.

`path: 0` (or an omitted `path`) keeps an item on the main roadmap. A positive
integer marks an alternate branch: consecutive items with the same positive
value form one branch, replacing the preceding happy-path item and rejoining at
the next happy-path item. Higher values appear in lanes farther to the right.
For example, these alternate milestones form path `1` between the two main-path
items:

```yaml
spud:
  roadmap:
    items:
      - title: Define the approach
        description: Agree on the main direction.
        date: '2027-01-01'
      - title: Build the initial option
        description: Continue along the main roadmap.
        date: '2027-02-01'
        # path: 0 # optional - default is 0
      - title: Evaluate an alternative
        description: Explore a different implementation.
        date: '2027-02-15'
        path: 1
      - title: Validate the alternative
        description: Check the alternate implementation.
        date: '2027-03-01'
        path: 1
      - title: Launch
        description: Deliver the selected outcome.
        date: '2027-04-01'
        path: 0
```

The main route continues through **Build the initial option** to **Launch**.
Path `1` branches from **Define the approach** and rejoins at **Launch**. Use
`path: 2` for another alternate lane at that position; path numbers can be
sparse and do not have to form a sequence.

Groups and roles are configured in a sibling `config.yml` (or `config.yaml`):

```yaml
spud:
  roadmap:
    config:
      groups:
        - id: 0               # number, matched against item `group`
          name: Default Group # string
          color: '#2563EB'    # #RRGGBB
      roles:
        - role: CEO           # ALL CAPS
          color: '#7C3AED'    # #RRGGBB
```

Roadmap documents also pass through `src/roadmap/semanticConstraints.ts` when
opened, edited, or saved. It checks that roadmap ids are unique in the folder
and, when a config file exists, that each `role_id` is one of
`spud.config.roles[].role` and each explicit item `group` matches a configured
roadmap group ID.

On save, each roadmap is rendered to `<output-directory>/<file>.dot` and
`<output-directory>/<file>.svg`, using the status directories described above,
next to the `.yaml`: a grey overview box (title, id/version, owner in its role
color, description) followed by the items connected top to bottom. Each item is
filled with its group's color (group `0` when omitted). A grey "today" line is
drawn wherever a past item is followed by a future one. As with BPAC and
UJAC, any string ending in `.md` becomes a link and an empty
`docs/<ROADMAP_ID>.<name>.md` is created if missing.














## 4. tokenomics-as-code

Specify the tokenomics of your token in .yaml file fomat.

The tokenomics document is nested under `spud.tokenomics`.

The required `version` field is a SemVer 2.0.0 string, such as `0.0.0` or
`1.2.3-rc.1+build.42`, matching the version convention in the other formats.

Positive `total_supply` and `nTokens` values may use underscores as digit
separators (for example, `1_000_000_000`).

On save (and when the extension starts with the document open), Graphviz renders
the segments as a pie chart to `out/<file>.svg` beside the source YAML. No `.dot`
file is written: the chart definition is passed directly to Graphviz. Each slice
uses its segment's `colour` and its `nTokens / total_supply` share; the legend
shows segment names, percentages, and token amounts. Percentages are also drawn
halfway around each slice at 62% of the pie radius, with black or white text
chosen for contrast. A single allocation has its `100%` label at the centre.
Graphviz lays out the chart; the renderer overlays these labels in the SVG.

Below the pie chart, the SVG includes a line chart titled "tokens released
(cumulative) over time". Its x-axis runs from `launch_date` through the longest
segment schedule (`lockup_period_days + vesting_days`); its y-axis shows
cumulative released tokens. Tokens remain locked until the lockup ends, then
vest over `vesting_days` according to its optional `vesting_profile` (default:
`linear`). Supported profiles are `linear`, `square` (`t²`), `hyperbolic`
(`t / (1 + 5(1 − t))`), and `exponential` (`(e^(5t) − 1) / (e^5 − 1)`),
where `t` is the elapsed fraction of the vesting duration. A segment with zero
vesting duration is released in full when its lockup ends.

Below that, a second line chart titled "token released (cumulative) by allocation
over time" shows one color-coded cumulative release curve for each segment, with
an allocation legend. Its y-axis maximum is the largest segment's `nTokens`, not
`total_supply`.

A third line chart titled "token released per day by allocation over time" shows
the tokens released each day for each segment, with the same allocation colors
and a legend. Its y-axis is scaled to the highest daily release across all
segments. All three line charts have white backgrounds.

A grey overview box above the chart shows the token name/symbol, id and
`v<version>`, total supply, decimals, launch date, and description. Total supply
and decimals appear on separate lines, matching the other diagram
conventions. Markdown descriptions link to sibling `docs` files as in the other
renderers. Rendering reports an error for empty segments, duplicate segment ids,
invalid amounts/durations/colours or dates, or allocations that do not sum to
`total_supply`.

Run the rendering regression tests with Graphviz installed:

```bash
npm run compile && node --test tests/tokenomics.test.js
```

## vesting_profile

Let (t) be the elapsed fraction of the vesting period, clamped to ([0,1]). The released fraction is:

```latex
Linear: (f(t)=t)
Square: (f(t)=t^2)
Hyperbolic: (f(t)=\dfrac{t}{1+5(1-t)})
Exponential: (f(t)=\dfrac{e^{5t}-1}{e^5-1})

For an allocation of (N) tokens, the amount released is (Nf(t))
```

## 5. prd (product requirements document)

A product requirement document is written in yaml under `spud.prd`. It captures the problem, goals, requirements and success metrics for a product area: the *what* and *why*, never the *how*.

Unlike the other document types, a PRD is document-like rather than graph-like. Saving a PRD renders a formatted markdown one-pager to `out/<file>.md` and a one-pager card to `out/<file>.svg` (no `.dot` file is produced). The usual lifecycle rules apply: `status: draft` routes output to `out/draft/`, and stale outputs from other statuses are removed. Any string value ending in `.md` creates a linked stub document in the sibling `docs/` directory, for long-form prose that doesn't belong in yaml.

When a shared SPUD configuration is available, each PRD persona must match an ID in `spud.config.personas`. Persona IDs are offered as completions in block and inline lists. `supporting_ujs` must match adjacent `../ujs/` journey IDs, and NFR `applies_to` values must match functional requirement IDs in the same PRD.

Functional requirements require only `id` and `description`; `name` is not supported. `priority` and `acceptance_criteria` are optional. When present, `acceptance_criteria` must contain at least one criterion. PRD priority text is coloured in the YAML editor and SVG: `must` red, `should` orange, `could` yellow and `wont` blue.

Non-functional requirements also require only `id` and `description`; `category`, `priority` and `target` are optional. When supplied, these fields must still satisfy their enum or non-empty string constraints. Omit an optional field rather than leaving its YAML value blank.

PRDs, visions, UJACs, BPACs, roadmaps and tokenomics documents accept an optional `open_questions` list. Non-empty questions appear in purple in the YAML editor and generated outputs and add a purple `?` file decoration in the VS Code Explorer.

```yaml
spud:
  prd:
    id: BROWSE_CATALOGUE
    version: 0.0.1
    status: draft
    name: Public property catalogue browsing
    description: One-line purpose of this PRD.
    problem: >
      The user or business pain being solved.
    personas: [PUBLIC]
    goals:
      - Establish trust in the platform
    non_goals:
      - Signup, login, payments
    functional_requirements:        # WHAT the system does
      - id: REQ_CATALOGUE_VIEW
        description: PUBLIC can view all active listings with no auth.
      priority: must              # optional MoSCoW: must | should | could | wont
      acceptance_criteria:        # optional
        - Catalogue renders within 2s on first load
  non_functional_requirements:    # HOW WELL it does it
    - id: NFR_LOAD_TIME
      category: performance       # optional: performance | security | usability | accessibility | localisation | reliability | scalability | compliance | analytics | developer
      description: Catalogue page is fast on typical connections.
      priority: must              # optional
      target: p95 first contentful paint < 2s   # optional measurable target
  success_metrics:
    - 40% of visitors view 3+ properties
```

Optional sections: `dependencies`, `risks` (with 1-10 `severity`), `open_questions`, `milestones` and `supporting_ujs` (cross-references to `ujac.id` values).


## 6. Strategic foundation-as-code

A strategic foundation is written in YAML under `spud.strategic_foundation`. Spud provides schema-based field completion and validation for every required field, plus status completion.
The `id` must use the standard uppercase identifier format, `version` must be SemVer and `status` must be `draft`, `active`, `frozen` or `retired`. Optional `open_questions` are highlighted in purple in the YAML editor and generated Markdown.

A strategic_foundation is a long-lived document and changes infrequently.

When a `spud.strategic_foundation` YAML file is first opened, Spud fills in any missing required fields, adds coaching comments to the vision, mission, values, value proposition and USP fields, and adds the hierarchy-of-needs ladder with its explanatory comments. Existing field values are preserved. Saving or opening the file generates `out/<file>.md`; draft, frozen and retired strategic foundations are written to `out/draft/`, `out/frozen/` and `out/retired/`.

## 7. DESIGN.md -as-code

.yaml rails to help you write a DESIGN.md file
