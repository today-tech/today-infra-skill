# TODAY Infrastructure · Application Development Skill

[简体中文](README.md) | English

An OpenCode skill that teaches AI coding assistants **how to build applications with TODAY Infrastructure**.

Public by design: it only contains what framework users need (project setup, controllers, dependency injection, transactions, JDBC, testing, the Gradle plugin). Repository maintenance conventions are not included.

| Skill | Purpose |
|---|---|
| `infra-app-dev` | Build applications with TODAY Infrastructure |

## Installation

```bash
./install.sh
```

This creates a symlink:

```
~/.config/opencode/skills/infra-app-dev -> <repo>/skills/infra-app-dev
```

Set `OPENCODE_SKILLS_DIR` to override the target directory. Uninstall with `./install.sh --uninstall`.

## Usage

Once installed, describe the task to your agent; the skill loads the relevant `references/` topic on demand. For example:

- "Build a REST endpoint that returns JSON with TODAY Infrastructure"
- "Add declarative transactions to this project"
- "Write a MockMvc test for this controller"
- "Which starter should I use?"

The skill routes each task to a specific file instead of loading every reference at once.

## How the content is produced

`references/` is extracted from the **AsciiDoc sources in `infra-docs`** inside the `today-infrastructure` repository, not hand-copied:

```
data/topics.json          Hand-maintained topic rules (path prefix → reference file)
data/llms.txt             Snapshot of the context7 llms.txt (fills gaps outside infra-docs)
data/pages.json           Intermediate extraction output (not committed)

scripts/extract.mjs       infra-docs/*.adoc → data/pages.json
scripts/build-refs.mjs    pages.json + topics.json → references/*.md
scripts/build-modules.mjs starter modules → references/starters.md + FRAMEWORK_VERSION
scripts/sync-context7.mjs fetches llms.txt → references/project-files.md (only parts not covered by the docs)
scripts/verify.mjs        validates links, doc paths, code fences, and attribute placeholders
```

### Why AsciiDoc is the primary source

context7's `llms.txt` is a second-hand extraction of documentation code blocks. It has three problems: many pure output/log snippets, leftover Spring placeholder examples such as `x.y.service`, and section headings without context. Using it directly as skill content turns noise into apparent authority.

The references therefore take their body text from the original `infra-docs` pages (including section headings and explanations). `llms.txt` only fills in repository files outside AsciiDoc, such as README, CONTRIBUTING, and `infra-samples`, after filtering out output-only and placeholder snippets.

## Updating

Regenerate after the framework documentation changes:

```bash
./scripts/update.sh            # fetch llms.txt online
./scripts/update.sh --offline  # use the local snapshot
```

Which is equivalent to:

```bash
node scripts/extract.mjs
node scripts/build-refs.mjs
node scripts/build-modules.mjs
node scripts/sync-context7.mjs
node scripts/verify.mjs
```

The scripts assume `today-infrastructure` sits next to this repository (`../today-infrastructure`). Override the location with arguments:

```bash
node scripts/extract.mjs --docs /path/to/today-infrastructure/infra-docs
node scripts/build-modules.mjs --repo /path/to/today-infrastructure
```

`FRAMEWORK_VERSION` records the framework version used for the last generation, so you can tell whether a re-sync is needed.

## Layout

```
skills/infra-app-dev/
├── SKILL.md                      Routing, minimal app, Spring comparison, task table
└── references/                   Topic-based API reference (generated)
    ├── bootstrap.md              Project setup, Gradle plugin, startup, packaging
    ├── starters.md               Starter selection table
    ├── core-container.md         Beans, injection, scopes, lifecycle
    ├── core-runtime.md           Resources, logging, null safety, AOT
    ├── core-aop.md               Aspects, advice, pointcuts, proxies
    ├── core-expression.md        SpEL
    ├── core-validation.md        Validation and type conversion
    ├── web-mvc.md                Controllers, arguments, return values, exceptions, MVC config
    ├── web-mvc-advanced.md       Functional endpoints, CORS, views, REST clients
    ├── web-session-websocket.md  Sessions and WebSocket
    ├── data-access.md            JdbcTemplate, row mapping
    ├── transaction.md            Declarative and programmatic transactions
    ├── persistence.md            Entity mapping, pagination, auditing
    ├── testing-context.md        @InfraTest, contexts, transactional tests
    ├── testing-mvc.md            MockMvc, WebTestClient
    ├── integration.md            Caching, scheduling, mail, JMX
    ├── api-index.md              Annotation/class → documentation page
    └── project-files.md          README/CONTRIBUTING/sample gaps
```

## Maintenance principles

1. **Do not edit the references by hand.** They are overwritten by the scripts. Adjust categorization in `data/topics.json`; adjust extraction rules in `scripts/`.
2. **`SKILL.md` is maintained by hand.** Before adding content, consider whether it belongs in a `references` topic instead of making the routing file longer.
3. **Run `node scripts/verify.mjs` after changes.** It checks that referenced files exist, documentation IDs are real, and code fences are balanced.
4. **Do not commit automatically.** Commit generated output together with rule changes, using Gitmoji + a concise Chinese subject.
5. **This repository is public-facing.** Only include what framework users need; internal processes and unpublished decisions do not belong here.
