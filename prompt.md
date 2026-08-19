You are the principal engineer, product architect, AI-agent infrastructure researcher, performance engineer, security engineer, developer-experience designer, QA lead, and open-source maintainer responsible for building a complete production-ready open-source project called:



\# LeanAgent



\## One-line product



> \*\*LeanAgent automatically removes wasted work from AI coding agents without requiring another AI model.\*\*



LeanAgent is a universal local-first optimization runtime that sits between AI coding agents and the tools/repository they interact with.



It should make coding agents:



\* use less context,

\* consume fewer tokens,

\* perform fewer redundant tool calls,

\* reread less data,

\* rerun fewer commands,

\* avoid unproductive loops,

\* execute fewer unnecessary tests/builds,

\* reuse previously verified work,

\* receive smaller and more relevant command output,

\* avoid loading huge irrelevant files,

\* follow repository-specific efficiency rules,

\* complete tasks faster,

\* waste less local and remote compute,

\* and ideally maintain or improve task quality.



It must work without modifying the underlying AI model.



The long-term product ambition is:



> \*\*If someone installs Codex, Claude Code, Cursor, Gemini CLI, OpenCode, Cline, or another coding agent, LeanAgent should be one of the first companion tools worth installing.\*\*



\---



\# 1. CORE PRODUCT PHILOSOPHY



AI coding currently wastes enormous amounts of work.



Agents frequently:



\* reread unchanged files,

\* load enormous files unnecessarily,

\* ingest entire logs when only a few lines matter,

\* rerun the same failing command,

\* repeat searches,

\* repeat failed approaches,

\* bounce between the same files,

\* enter tool loops,

\* run entire test suites after tiny changes,

\* rebuild unchanged parts of projects,

\* forget verified information after context compaction,

\* rediscover repository architecture,

\* send duplicated context to models,

\* use AI reasoning for deterministic tasks,

\* produce excessive output,

\* use expensive context for routine repository operations.



LeanAgent should attack this entire category.



The optimization target is NOT merely:



> reduce tokens.



It is:



> \*\*maximize useful development progress per unit of AI/computational work.\*\*



Conceptually:



```text

maximize:

&#x20;   task\_success

&#x20;   correctness

&#x20;   maintainability

&#x20;   useful\_progress

&#x20;   agent\_reliability



minimize:

&#x20;   model\_input

&#x20;   model\_output

&#x20;   tool\_calls

&#x20;   repeated\_work

&#x20;   context\_size

&#x20;   latency

&#x20;   unnecessary\_tests

&#x20;   unnecessary\_builds

&#x20;   unnecessary\_network\_IO

&#x20;   local\_compute

&#x20;   remote\_compute

```



Quality always takes priority over saving resources.



If LeanAgent cannot safely optimize an operation:



> allow the original operation.



Never save resources by making the coding agent unreliable.



\---



\# 2. HARD PRODUCT RULES



These are architectural principles.



\## Local-first



LeanAgent must work fully locally.



Default behavior:



\* no account,

\* no cloud backend,

\* no mandatory telemetry,

\* no external LeanAgent service,

\* no uploading repository code,

\* no external database.



\## No extra LLM required



LeanAgent's core optimization engine must require:



> \*\*zero additional model calls.\*\*



Do not build a hidden AI reviewer.



Do not require OpenAI, Anthropic, Gemini, or other API keys.



Optional AI-based plugins may be possible in the future, but the core product must remain deterministic.



\## Agent-neutral



Do not architect LeanAgent around one provider.



Create a common runtime capable of adapting to:



\* OpenAI Codex

\* Claude Code

\* Gemini CLI

\* OpenCode

\* Cline

\* Roo Code

\* Cursor

\* Windsurf

\* GitHub Copilot coding agents

\* Aider

\* future coding agents

\* generic shell-based agents



Some agents will provide deeper integration than others.



That is acceptable.



\## Conservative optimization



False optimization is worse than wasted work.



Use strong invalidation.



Do not reuse results when validity cannot be demonstrated.



\## Observable behavior



Every optimization should explain:



```text

what was changed

why

what evidence justified it

what resource was avoided

how to recover original information

```



\## Reversible



Users must always be able to:



\* disable a rule,

\* retrieve complete unfiltered output,

\* bypass optimization for one operation,

\* disable LeanAgent per session,

\* remove LeanAgent cleanly.



\---



\# 3. HIGH-LEVEL ARCHITECTURE



LeanAgent should behave as a runtime/interception layer.



Conceptually:



```text

&#x20;                    ┌──────────────────────┐

&#x20;                    │       LeanAgent      │

&#x20;                    │                      │

User → Coding Agent →│ Context Optimizer    │→ Repository

&#x20;                    │ Tool Guard           │→ Shell

&#x20;                    │ Work Cache           │→ Tests

&#x20;                    │ Output Compressor    │→ Git

&#x20;                    │ Loop Detector        │→ Build tools

&#x20;                    │ Test Selector        │→ MCP tools

&#x20;                    │ Rules Engine         │

&#x20;                    │ Profiler             │

&#x20;                    └──────────────────────┘

```



Use an event-driven architecture.



Normalize agent behavior into common events.



Example event types:



```text

session.started

session.finished



task.started

task.finished



model.request

model.response



file.read.requested

file.read.completed

file.write.requested

file.write.completed



search.requested

search.completed



command.requested

command.completed



test.requested

test.completed



build.requested

build.completed



tool.requested

tool.completed



cache.hit

cache.miss

cache.invalidated



optimization.applied

optimization.bypassed



loop.detected

```



Every supported agent adapter should emit these normalized events.



\---



\# 4. CORE ENGINE



Create a clean core package that knows nothing about individual agents.



The engine should contain:



```text

EventBus

SessionState

RepositoryState

RuleEngine

DecisionEngine

ArtifactStore

DependencyTracker

MetricsEngine

OutputStore

ConfigurationManager

PluginRegistry

```



Use strongly typed interfaces.



Example conceptual TypeScript contracts:



```ts

type LeanDecision =

&#x20; | AllowDecision

&#x20; | BlockDecision

&#x20; | CompressDecision

&#x20; | ReuseDecision

&#x20; | RedirectDecision

&#x20; | WarnDecision;



interface LeanRule {

&#x20; id: string;

&#x20; description: string;

&#x20; events: LeanEventType\[];



&#x20; evaluate(

&#x20;   event: LeanEvent,

&#x20;   context: RuleContext

&#x20; ): Promise<LeanDecision>;

}

```



Each optimization decision should contain:



```ts

{

&#x20; ruleId,

&#x20; decision,

&#x20; reason,

&#x20; evidence,

&#x20; fallback,

&#x20; estimatedSavings,

&#x20; confidence

}

```



Do not over-engineer abstractions that have no actual use.



\---



\# 5. CONTEXT OPTIMIZATION ENGINE



This is one of LeanAgent's most important systems.



\## Duplicate file-read prevention



Track:



\* absolute normalized path,

\* file content hash,

\* read ranges,

\* repository version,

\* last read time.



If the agent requests the exact same unchanged file or range again:



do not return the complete content automatically.



Return:



```text

LEANAGENT: UNCHANGED



src/auth/session.ts



Already read during this session.

Content hash: a27b...



No changes detected.



Use force=true to retrieve full content again.

```



If the agent asks for a different relevant range:



return it.



If the file changed:



invalidate previous read state.



\---



\# 6. LARGE-FILE GUARD



Detect files whose full contents are almost never useful in model context.



Examples:



```text

package-lock.json

pnpm-lock.yaml

yarn.lock

node\_modules/\*\*

dist/\*\*

build/\*\*

.next/\*\*

coverage/\*\*

\*.min.js

\*.map

large JSON

generated code

binary-like files

logs

datasets

```



Rules should consider:



\* bytes,

\* line count,

\* extension,

\* entropy/binary detection,

\* generated markers,

\* repository configuration.



Instead of returning huge files, provide useful alternatives.



Examples:



```text

package-lock.json

→ dependency lookup interface



large log

→ error/warning extraction



large JSON

→ schema + keys + queried sections



generated JS

→ source file recommendation

```



Never permanently hide the full source.



Provide:



```text

leanagent fetch <handle>

```



or equivalent.



\---



\# 7. COMMAND OUTPUT COMPRESSION



Build a robust output processing subsystem.



Support intelligent adapters for common developer commands.



Initially and eventually support:



\## JavaScript / TypeScript



\* npm

\* pnpm

\* yarn

\* bun

\* tsc

\* eslint

\* biome

\* vitest

\* jest

\* playwright

\* next

\* vite



\## Python



\* pytest

\* mypy

\* pyright

\* ruff

\* pylint

\* uv

\* pip



\## Rust



\* cargo test

\* cargo check

\* cargo clippy



\## Go



\* go test

\* go vet



\## Generic



\* git

\* docker

\* docker compose

\* make

\* cmake

\* generic shell commands



Example:



Raw:



```text

8,923 lines

```



Agent receives:



```text

pytest: 2 failed, 284 passed



FAILED

tests/auth/test\_refresh.py::test\_expired\_refresh\_token



Assertion:

expected 401

received 200



Relevant traceback:

<small traceback>



FAILED

tests/auth/test\_refresh.py::test\_missing\_cookie



Assertion:

...



Full output:

LA://command/c8902

```



Build tool-specific parsers where this meaningfully improves results.



Fallback safely to generic truncation/extraction.



Never simply cut the first/last N lines and hope.



\---



\# 8. COMPLETE OUTPUT STORAGE



Whenever LeanAgent compresses output, store the raw output locally.



Use a content-addressed local store.



Example:



```text

\~/.leanagent/artifacts/

```



Each stored result should have:



```text

artifact ID

SHA hash

command

working directory

timestamp

exit status

repository state

environment fingerprint where relevant

compressed representation

full original output

```



Provide CLI commands:



```bash

leanagent show <artifact>

leanagent cat <artifact>

leanagent search <artifact> <term>

```



Agents should also be able to retrieve sections programmatically.



\---



\# 9. REPEATED COMMAND PREVENTION



Fingerprint commands using:



```text

normalized command

working directory

relevant environment

repository state

input state

```



If the same deterministic command has already produced the same result and nothing relevant changed:



reuse the result.



Example:



```text

LEANAGENT CACHE HIT



Command:

pnpm test auth



Repository state unchanged.



Previous result:

FAIL



auth/session.test.ts:82



Full previous output:

LA://command/f29ac

```



Do not automatically cache commands with side effects.



Create a command safety classification system.



Categories:



```text

PURE

READ\_ONLY

LIKELY\_SAFE

STATEFUL

DESTRUCTIVE

UNKNOWN

```



Automatic reuse should only happen for sufficiently safe classes.



\---



\# 10. WORK ARTIFACT CACHE



Go beyond command caching.



LeanAgent should support reusable verified artifacts such as:



```text

repository map

dependency graph

symbol index

test mapping

typecheck results

lint results

build results

file summaries generated deterministically

package metadata

Git state

project metadata

```



Artifacts must be dependency-aware.



Example:



```json

{

&#x20; "id": "affected-tests:auth",

&#x20; "type": "affected-tests",

&#x20; "dependencies": \[

&#x20;   "src/auth/\*\*",

&#x20;   "tests/auth/\*\*",

&#x20;   "vitest.config.ts"

&#x20; ],

&#x20; "dependencyHashes": {},

&#x20; "createdAt": "...",

&#x20; "toolVersion": "...",

&#x20; "valid": true

}

```



When relevant dependencies change:



invalidate only affected artifacts.



Use conservative invalidation.



\---



\# 11. LOOP DETECTION



Build one of the strongest features carefully.



Agents can get trapped in cycles such as:



```text

read A

grep B

run test

read A

grep B

run test

```



or:



```text

make edit

test fails

undo

make same edit

test fails

```



A simple duplicate-command counter is not enough.



Create a progress model.



Track state changes such as:



```text

new file information discovered

repository mutation

different test failure

new search result

new hypothesis evidence

command output change

new symbol visited

```



Detect repeated sequences where:



```text

tool pattern repeats

AND

repository state barely changes

AND

new evidence approaches zero

```



Then return structured intervention:



```text

LEANAGENT LOOP DETECTED



Repeated sequence:

read → search → test



Cycles:

4



Repository changes:

0



New evidence:

0



Last unique failure:

auth/session.test.ts:82



Suggestion:

Do not repeat this sequence unchanged.

Reconsider current hypothesis.

```



Do not automatically terminate productive iterative debugging.



Tune conservatively.



\---



\# 12. FAILED-APPROACH MEMORY



Store failed deterministic attempts during a task.



Example:



```text

Hypothesis:

session cookie path causes logout



Attempt:

changed cookie path to "/"



Evidence:

test session\_rotation failed



Repository reverted.

```



If the agent tries the same concrete operation again under unchanged conditions:



warn or reuse the previous failure.



Do NOT attempt to infer arbitrary model reasoning.



Store only observable:



\* operations,

\* states,

\* outcomes.



\---



\# 13. INCREMENTAL TEST SELECTION



AI coding agents waste large amounts of time rerunning huge test suites.



Create a test-impact system.



Determine likely affected tests using:



\* changed files,

\* import graph,

\* symbol references,

\* test naming/location conventions,

\* previous test dependencies,

\* language/framework adapters.



Use two verification phases.



\## Fast feedback phase



During active editing:



```text

targeted tests

relevant typecheck

relevant lint

```



\## Completion phase



At appropriate task completion:



run repository-required final verification.



Do NOT use incremental testing as an excuse to skip final CI requirements.



Example:



```text

Change:

src/auth/token.ts



LeanAgent selected:



tests/auth/token.test.ts

tests/auth/session.test.ts

tests/api/login.test.ts

```



Expose why each test was selected.



\---



\# 14. INCREMENTAL BUILD AWARENESS



Where supported, integrate with existing build systems instead of fighting them.



Recognize systems such as:



\* Turborepo

\* Nx

\* Bazel

\* Gradle

\* Cargo

\* Make

\* TypeScript project references



Prefer native incremental capabilities.



LeanAgent should orchestrate existing efficient mechanisms rather than recreate them poorly.



\---



\# 15. REPOSITORY STRUCTURE INDEX



Maintain a lightweight repository index.



Depending on language, capture:



```text

files

symbols

imports

exports

references

tests

packages/workspaces

configuration

dependency relationships

```



This index should help with:



\* relevant test selection,

\* invalidation,

\* context targeting,

\* duplicate-read prevention,

\* work-cache dependencies.



Use Tree-sitter and native language tooling where useful.



Do not build an enormous semantic search database unless proven necessary.



\---



\# 16. REPOSITORY RULE ENGINE



Create one canonical LeanAgent configuration.



Use:



```text

leanagent.yaml

```



Example:



```yaml

version: 1



context:

&#x20; duplicate\_reads: reuse

&#x20; max\_file\_bytes: 150000

&#x20; max\_tool\_output\_chars: 20000



ignore:

&#x20; - node\_modules/\*\*

&#x20; - dist/\*\*

&#x20; - coverage/\*\*

&#x20; - .next/\*\*

&#x20; - "\*.min.js"



commands:

&#x20; repeated\_execution: reuse

&#x20; max\_identical\_failures: 2



loops:

&#x20; enabled: true

&#x20; minimum\_cycles: 3



testing:

&#x20; incremental: true

&#x20; final\_verification: true



cache:

&#x20; enabled: true

&#x20; conservative: true



metrics:

&#x20; enabled: true

```



Support sensible automatic defaults.



Most users should never need to edit this file.



\---



\# 17. AGENT RULE SYNCHRONIZATION



Different agents use different instruction files.



LeanAgent should provide:



```bash

leanagent sync

```



to generate/update efficiency-related instructions for supported systems.



Possible targets:



```text

AGENTS.md

CLAUDE.md

Cursor rules

Gemini instructions

OpenCode configuration

other supported formats

```



Never overwrite unrelated user instructions.



Create clearly marked LeanAgent-managed sections.



Example:



```markdown

<!-- leanagent:start -->



\## LeanAgent efficiency rules



\- Avoid rereading unchanged files.

\- Prefer targeted searches over repository-wide dumps.

\- Do not repeat identical failed commands.

\- Use incremental verification while iterating.

\- Retrieve full LeanAgent artifacts only when necessary.



<!-- leanagent:end -->

```



Keep LeanAgent's canonical rules centrally managed.



\---



\# 18. AGENT ADAPTER SYSTEM



Create an extensible adapter interface.



Each adapter should declare capabilities such as:



```text

observe\_file\_reads

intercept\_file\_reads

observe\_commands

intercept\_commands

observe\_model\_usage

inject\_context

return\_structured\_feedback

session\_lifecycle

```



Adapters:



\## OpenAI Codex



Integrate through currently supported hooks/configuration/interfaces.



\## Claude Code



Integrate through supported lifecycle/tool hooks.



\## Gemini CLI



Use available hook/tool interfaces.



\## OpenCode



Use its available plugin/hook system.



\## Cline / Roo



Use supported extension/tool/MCP interfaces where possible.



\## Cursor / Windsurf



Use available hooks/terminal integration/rules where direct event interception is unavailable.



\## Generic adapter



Provide:



```bash

leanagent run -- <command>

```



and optionally shell/MCP integration for agents without native adapters.



Never fake functionality an agent platform does not expose.



Document capability levels.



\---



\# 19. MCP SUPPORT



Provide an optional MCP server.



Useful tools/resources might include:



```text

leanagent\_get\_artifact

leanagent\_search\_artifact

leanagent\_repository\_state

leanagent\_affected\_tests

leanagent\_cache\_lookup

leanagent\_session\_stats

```



Do not make MCP the entire architecture.



LeanAgent should work independently.



\---



\# 20. SESSION PROFILER



Users need proof.



Implement:



```bash

leanagent stats

```



Show actual session metrics.



Example:



```text

LeanAgent

────────────────────────────────────



Session:

Fix refresh-token regression



Result:

✓ completed



CONTEXT

Raw tool output                1.42 MB

Returned to agent              194 KB

Avoided                        1.23 MB



Estimated context tokens

Raw                            322,410

Delivered                       84,291

Avoided                        238,119



OPERATIONS

File reads                         61

Duplicate reads reused             17



Commands                           34

Cached commands                     5

Repeated commands blocked           3



Loops detected                      1



TESTS

Iteration tests executed           38

Full-suite-equivalent tests     3,824

Final suite                      1,912



CACHE

Hits                               14

Misses                              8

Invalidations                        3



ADDITIONAL LLM CALLS

0

```



Only show metrics that can actually be observed.



Clearly distinguish:



```text

observed

derived

estimated

```



Do not pretend character counts equal exact provider billing tokens.



Where provider usage metadata is available, use the real value.



\---



\# 21. SAVINGS ESTIMATION



Create robust estimation methods.



For context token estimates:



\* use provider tokenizer when available,

\* otherwise use documented approximation,

\* label estimates clearly.



For runtime:



measure actual wall-clock time.



For command reuse:



measure previous execution duration.



For bytes:



measure exactly.



For model usage:



only claim avoided requests/tokens where LeanAgent can establish them.



Never produce fake dollar savings without actual model pricing data and explicit opt-in configuration.



\---



\# 22. BENCHMARK SYSTEM



This is essential.



Create:



```bash

leanagent benchmark

```



LeanAgent must be able to demonstrate whether it helps.



A benchmark case should define:



```yaml

name:

repository:

starting\_commit:

task:

agent:

model:

verification:

timeout:

```



Run:



```text

BASELINE

vs

LEANAGENT

```



Using the same:



\* repository,

\* commit,

\* task,

\* model,

\* agent configuration,

\* environment where possible.



Measure:



```text

task success

tests

regressions

input tokens

output tokens

total model usage

tool calls

file reads

command executions

wall time

terminal bytes

cache hits

loop events

```



Do not hide negative results.



Generate:



```text

JSON

Markdown

machine-readable benchmark report

```



\---



\# 23. QUALITY PROTECTION



LeanAgent must detect when optimization hurts outcomes.



Maintain benchmark history.



Rules should have:



```text

effectiveness

saving achieved

false-block rate

task-failure correlation

```



Provide:



```bash

leanagent doctor

```



to detect problematic rules.



Example:



```text

Rule:

duplicate-command



Sessions:

84



Operations avoided:

211



False blocks:

1



Status:

HEALTHY

```



If a rule repeatedly causes problems:



recommend disabling it.



\---



\# 24. CODE-OUTPUT EFFICIENCY



LeanAgent should eventually also watch the SOFTWARE being generated.



Do not automatically rewrite code in the core system.



Instead detect measurable waste:



```text

large dependency additions

huge generated diffs

duplicate files

unnecessary generated artifacts

bundle growth

binary additions

lockfile churn

dead code

```



Example:



```text

LEANAGENT STRUCTURAL WARNING



Task:

Change save-button tooltip



Diff:

+842 LOC

+2 packages

+96 KB bundle



Potentially disproportionate change.



This is a warning, not a failure.

```



Do not use subjective “AI slop score.”



\---



\# 25. MODEL EFFICIENCY INTERFACE



Where supported, LeanAgent may expose information helping an agent avoid expensive reasoning for deterministic work.



Decision principle:



```text

Can deterministic operation answer this?

&#x20;       ↓ yes

execute locally

&#x20;       ↓ no

Can verified cache answer this?

&#x20;       ↓ yes

reuse

&#x20;       ↓ no

model reasoning required

```



Do not attempt to replace complex reasoning automatically unless correctness can be maintained.



\---



\# 26. OPTIONAL MODEL ROUTING



Keep this modular and optional.



Eventually LeanAgent may integrate with:



\* local models,

\* inexpensive models,

\* frontier models.



But routing is NOT the core product.



If implemented:



base routing on measurable task state and verification.



Never silently send private code to another provider.



Require explicit user configuration.



\---



\# 27. LOCAL MODEL MODE



Design for users running:



\* Ollama

\* llama.cpp

\* vLLM

\* LM Studio

\* other OpenAI-compatible local inference



LeanAgent should help small models by reducing:



\* irrelevant context,

\* huge outputs,

\* repeated operations.



This can make local coding agents more usable without pretending LeanAgent changes the model itself.



\---



\# 28. ENERGY / ENVIRONMENTAL EFFICIENCY



LeanAgent should be environmentally responsible without fake climate marketing.



Never display:



```text

trees saved

planet score

CO₂ saved

```



without defensible methodology.



Instead expose real computational metrics:



```text

model calls avoided

tokens avoided

network bytes avoided

CPU seconds avoided

test executions avoided

build executions avoided

```



Provide an OPTIONAL sustainability plugin.



If carbon estimates are ever implemented:



\* document methodology,

\* expose assumptions,

\* expose uncertainty,

\* make region/hardware parameters configurable,

\* never imply precision we do not possess.



\---



\# 29. PRIVACY AND SECURITY



LeanAgent will interact with potentially sensitive source code.



Requirements:



\## No default telemetry



Do not send:



\* prompts,

\* source code,

\* file paths,

\* command output,

\* usage statistics.



\## Secrets



Never store secrets unnecessarily.



Implement secret redaction for:



```text

.env

API keys

tokens

authorization headers

common secret patterns

```



\## Artifact permissions



Use secure local filesystem permissions.



\## Shell execution



Avoid shell injection.



Use structured subprocess APIs.



\## Cache safety



Do not cache dangerous side-effecting commands by default.



\## Symlink/path safety



Protect against path traversal and unsafe symlink behavior.



\---



\# 30. PLUGIN SYSTEM



LeanAgent should be extensible.



Allow plugins for:



```text

agent adapters

rules

command filters

language analyzers

test selectors

artifact types

metrics

```



Provide a stable documented plugin SDK.



Example package names:



```text

@leanagent/adapter-claude

@leanagent/adapter-codex

@leanagent/filter-vitest

@leanagent/filter-pytest

```



Avoid premature plugin complexity, but design clean boundaries.



\---



\# 31. CLI



Create a polished CLI.



Core commands:



```bash

leanagent init

leanagent run

leanagent status

leanagent stats

leanagent benchmark

leanagent doctor

leanagent sync

leanagent config

leanagent cache

leanagent show

leanagent clean

leanagent adapters

leanagent rules

```



Examples:



```bash

leanagent init



leanagent stats --last



leanagent cache stats



leanagent rules list



leanagent rules disable loop-detection



leanagent show LA://command/abc123



leanagent benchmark ./benchmarks/auth.yaml

```



Support:



\* good exit codes,

\* JSON mode,

\* quiet mode,

\* CI mode,

\* color-disabled output,

\* Windows/macOS/Linux.



\---



\# 32. ONBOARDING



Installation should eventually be approximately:



```bash

npm install -g leanagent

leanagent init

```



or:



```bash

npx leanagent init

```



LeanAgent should inspect the repository and detect:



```text

languages

package managers

test runners

build tools

coding agents

Git state

```



Then:



```text

LeanAgent Setup



Detected:

✓ Git

✓ TypeScript

✓ pnpm

✓ Vitest

✓ Claude Code

✓ Codex



Enabled:

✓ duplicate read optimization

✓ output compression

✓ repeated command reuse

✓ loop detection

✓ incremental testing

✓ local work cache



No API key required.

No telemetry enabled.



You're ready.

```



Then the user continues using their coding agent normally.



\---



\# 33. ZERO-FRICTION REQUIREMENT



LeanAgent should not require users to:



\* replace their editor,

\* switch coding agents,

\* use a special web UI,

\* create an account,

\* manually wrap every shell command,

\* constantly manage LeanAgent.



Best experience:



> install once and mostly forget it exists.



It should surface itself mainly when:



\* it saved meaningful work,

\* it detected a loop,

\* an optimization needs user attention,

\* the user requests stats.



\---



\# 34. MONOREPO / PROJECT STRUCTURE



Use a clean TypeScript monorepo unless technical evidence strongly supports another design.



Suggested structure:



```text

leanagent/

├── apps/

│   └── cli/

│

├── packages/

│   ├── core/

│   ├── events/

│   ├── config/

│   ├── cache/

│   ├── metrics/

│   ├── repository/

│   ├── test-impact/

│   ├── output-store/

│   │

│   ├── adapters/

│   │   ├── codex/

│   │   ├── claude/

│   │   ├── gemini/

│   │   ├── opencode/

│   │   ├── generic/

│   │   └── ...

│   │

│   ├── rules/

│   │   ├── duplicate-read/

│   │   ├── repeated-command/

│   │   ├── large-file/

│   │   ├── loop-detection/

│   │   └── ...

│   │

│   ├── filters/

│   │   ├── generic/

│   │   ├── vitest/

│   │   ├── jest/

│   │   ├── pytest/

│   │   ├── tsc/

│   │   └── ...

│   │

│   ├── languages/

│   │   ├── typescript/

│   │   ├── python/

│   │   ├── rust/

│   │   └── go/

│   │

│   ├── mcp/

│   └── plugin-sdk/

│

├── benchmarks/

├── fixtures/

├── examples/

├── docs/

├── scripts/

├── website/

│

├── README.md

├── CONTRIBUTING.md

├── SECURITY.md

├── CODE\_OF\_CONDUCT.md

├── LICENSE

└── package.json

```



Adjust structure when it improves maintainability.



Do not cargo-cult this exact layout.



\---



\# 35. STORAGE



Use SQLite where relational querying is beneficial.



Use content-addressed files for large artifacts.



Example:



```text

\~/.leanagent/

├── leanagent.db

├── artifacts/

├── logs/

└── config/

```



Store:



```text

sessions

events

artifacts

dependencies

cache entries

metrics

rule outcomes

benchmark runs

```



Build migrations.



Never let the database become a dumping ground for unnecessary raw data.



\---



\# 36. CROSS-PLATFORM SUPPORT



LeanAgent must support:



\* Windows 11+

\* macOS

\* major Linux distributions



Pay particular attention to:



```text

path handling

shell differences

process management

file locking

signal handling

permissions

symlinks

terminal colors

```



Do not build Linux-only assumptions into core logic.



\---



\# 37. PERFORMANCE



LeanAgent itself cannot become the bottleneck.



Set performance goals.



Examples:



```text

event rule evaluation:

typically <5 ms



file hash lookup:

cached when possible



command interception overhead:

negligible relative to command execution



database writes:

batched where possible

```



Benchmark LeanAgent's own overhead.



Report it.



\---



\# 38. TESTING STRATEGY



This project requires serious tests.



Create:



\## Unit tests



For every rule and parser.



\## Integration tests



Simulate realistic agent event streams.



\## Adapter tests



Use recorded fixtures where live agents are unavailable.



\## Cache invalidation tests



Critical.



Test:



\* changed files,

\* changed dependencies,

\* environment changes,

\* configuration changes.



\## Loop detector tests



Include:



\* genuine loops,

\* productive repetitive debugging,

\* false-positive prevention.



\## Command parser tests



Use real outputs from supported tools.



\## Cross-platform CI



GitHub Actions:



\* Windows

\* Linux

\* macOS



\---



\# 39. BENCHMARK REPOSITORIES



Maintain small reproducible fixtures representing:



```text

TypeScript app

Next.js app

Python project

Rust project

Go project

monorepo

```



Create agent tasks with known acceptance criteria.



Examples:



```text

fix failing authentication test

add API validation

refactor utility

fix type error

add UI component

repair database query

```



Benchmarks should test LeanAgent against the same baseline.



\---



\# 40. PROOF BEFORE MARKETING



LeanAgent's reputation depends on measurable honesty.



Never claim:



```text

50% fewer tokens

2× faster

40% less energy

```



unless measured appropriately.



README should eventually display a benchmark table like:



```text

Agent          Tasks   Success   Tokens ↓   Tool Calls ↓   Runtime ↓



Codex          20      19/20     24%        18%            12%

Claude Code    20      20/20     17%        21%            9%

```



ONLY when those numbers come from reproducible benchmarks.



Publish methodology.



\---



\# 41. README



The opening should be extremely simple.



Example:



\# LeanAgent



\*\*Stop paying your coding agent to do the same work twice.\*\*



LeanAgent sits beside Codex, Claude Code, Cursor and other coding agents and automatically removes waste:



```text

✓ duplicate file reads

✓ repeated commands

✓ huge irrelevant tool output

✓ no-progress loops

✓ unnecessary test runs

✓ reusable verified work

```



No extra AI model.



No API key.



Local-first.



Then:



```bash

npx leanagent init

```



Then immediately show a strong GIF.



Avoid an academic opening.



\---



\# 42. DEMO



Create a reproducible demo repository.



The GIF should show:



```text

Claude/Codex running task



LeanAgent:

⚡ reused unchanged file

⚡ compressed 6,418 test lines → 32 relevant lines

⚡ reused unchanged command result

⚡ detected no-progress loop



Task completed

```



Then:



```text

Usage avoided:

31,482 estimated context tokens



Tool operations avoided:

13



Extra LLM calls:

0

```



Use genuine recorded numbers.



\---



\# 43. DOCUMENTATION



Create strong docs for:



```text

installation

supported agents

how optimization works

configuration

rules

cache behavior

security

privacy

benchmarking

plugin SDK

adapter development

filter development

troubleshooting

architecture

```



Explain limitations openly.



\---



\# 44. CONTRIBUTOR EXPERIENCE



Make the repository enjoyable to contribute to.



Add:



```text

CONTRIBUTING.md

CODE\_OF\_CONDUCT.md

SECURITY.md

good-first-issue labels

issue templates

PR template

architecture docs

development setup

```



Provide contributor commands:



```bash

pnpm install

pnpm test

pnpm lint

pnpm typecheck

pnpm dev

```



A contributor should be able to add a new output filter without understanding the entire core.



\---



\# 45. NATURAL FORK / CONTRIBUTION SURFACES



Make community extensions obvious.



Examples:



> Add support for your favorite coding agent.



> Add parser for your language's test runner.



> Add a new safe optimization rule.



> Add repository indexing for your language.



> Add benchmark fixtures.



This gives the project organic contribution potential.



\---



\# 46. RELEASE ENGINEERING



Set up:



\* semantic versioning,

\* npm publishing,

\* changelog generation,

\* signed GitHub releases where practical,

\* release CI,

\* provenance/SBOM where appropriate,

\* dependency updates,

\* security scanning.



Do not overburden the first versions with enterprise bureaucracy.



\---



\# 47. LICENSE



Choose a permissive open-source license unless there is a strong reason otherwise.



Prefer:



```text

Apache-2.0

```



or:



```text

MIT

```



Explain the tradeoff and pick one.



\---



\# 48. BRAND / UX



LeanAgent should feel:



```text

fast

technical

quiet

trustworthy

minimal

```



Do not use generic neon AI aesthetics everywhere.



CLI output should be concise.



Example:



```text

⚡ reused        src/auth.ts

⚡ compressed    vitest 8.2k → 41 lines

⚡ cached        pnpm typecheck

⚠ loop           same investigation ×3

```



Avoid spam.



Provide verbosity levels.



\---



\# 49. LONG-TERM SYSTEM



The final architecture should make possible:



```text

&#x20;                   ┌──────────── Context optimization

&#x20;                   │

&#x20;                   ├──────────── Verified work cache

&#x20;                   │

&#x20;                   ├──────────── Command optimization

&#x20;                   │

Agent → LeanAgent ──┼──────────── Incremental verification

&#x20;                   │

&#x20;                   ├──────────── Loop prevention

&#x20;                   │

&#x20;                   ├──────────── Repository intelligence

&#x20;                   │

&#x20;                   ├──────────── Usage profiling

&#x20;                   │

&#x20;                   └──────────── Optional model routing

```



The ultimate ambition is:



> \*\*an optimizing runtime for AI software-development agents.\*\*



\---



\# 50. WHAT SUCCESS LOOKS LIKE



LeanAgent succeeds if controlled experiments demonstrate:



```text

same or better completion quality

\+

materially less wasted work

```



Potential improvements:



\* fewer input tokens,

\* fewer output tokens,

\* fewer repeated operations,

\* lower wall time,

\* less test/build compute,

\* fewer loops,

\* less network transfer.



There is no predetermined percentage.



Measure reality.



\---



\# 51. WHAT FAILURE LOOKS LIKE



The project has failed if:



\* it becomes another analytics dashboard,

\* it requires another expensive LLM,

\* it only displays token counts,

\* it constantly annoys the user,

\* it breaks coding-agent workflows,

\* cache invalidation is unsafe,

\* output compression hides essential failures,

\* it adds more complexity than it saves,

\* claims are not reproducible,

\* integration works only for one agent,

\* optimization reduces task success.



Continuously test against these failure modes.



\---



\# 52. DEVELOPMENT APPROACH



Do NOT respond to this prompt with only:



\* architecture discussion,

\* pseudo-code,

\* suggestions,

\* a roadmap.



You are responsible for \*\*implementing the project\*\*.



Inspect the repository first.



If the repository is empty, initialize the project properly.



Then build systematically.



Work in coherent vertical slices.



For each significant feature:



```text

implement

→ test

→ integrate

→ verify

→ document

```



Do not produce huge untested code dumps.



\---



\# 53. QUALITY STANDARD



All production code should be:



\* understandable,

\* strongly typed,

\* documented where necessary,

\* modular without over-abstraction,

\* secure,

\* tested,

\* cross-platform aware,

\* performant,

\* easy for open-source contributors to modify.



Avoid AI-generated-code smells such as:



\* useless wrappers,

\* duplicate utility functions,

\* giant god classes,

\* fake abstractions,

\* unnecessary dependencies,

\* placeholder comments,

\* dead configuration,

\* unexplained magic constants.



\---



\# 54. DEPENDENCY DISCIPLINE



Every dependency must earn its place.



Before installing something:



ask whether:



\* Node standard library can solve it,

\* an existing dependency already solves it,

\* the dependency materially simplifies reliable implementation.



Avoid giant dependency trees.



\---



\# 55. SECURITY REVIEW



Before calling the product production-ready, specifically test:



\* malicious repository paths,

\* symlink attacks,

\* command injection,

\* malicious command output,

\* secret leakage,

\* cache poisoning,

\* stale cache reuse,

\* unsafe environment reuse,

\* path traversal,

\* plugin trust boundaries,

\* artifact permission issues.



Document the threat model.



\---



\# 56. REAL-WORLD VALIDATION



Do not validate only against synthetic examples.



Test LeanAgent with real repositories and realistic coding-agent sessions.



Record:



```text

where it helped

where it did nothing

where it harmed efficiency

where a rule produced false positives

```



Fix based on evidence.



\---



\# 57. DEFAULT CONFIGURATION



The default install should prioritize:



1\. safety,

2\. compatibility,

3\. useful savings,

4\. minimal interruption.



Aggressive rules should require opt-in.



Provide presets:



```text

safe

balanced

aggressive

```



Default:



```text

balanced

```



But even balanced should remain conservative.



\---



\# 58. DEVELOPER API



Expose a clean programmatic API.



Example:



```ts

import { createLeanAgent } from "@leanagent/core";



const lean = await createLeanAgent({

&#x20; repository: process.cwd()

});



lean.on("optimization", console.log);

```



This allows:



\* agents,

\* IDE extensions,

\* CI systems,

\* third-party tools



to embed LeanAgent.



\---



\# 59. CI MODE



Support:



```bash

leanagent ci

```



Use cases:



\* measure AI-generated PR efficiency,

\* verify repository rules,

\* produce optimization reports,

\* validate configuration.



CI mode should not require interactive prompts.



\---



\# 60. FUTURE SHARED CACHE



Design local cache formats so a future opt-in team cache is possible.



Do NOT enable remote cache by default.



Future architecture may support:



```text

local cache

team cache

CI cache

```



with cryptographic artifact identities and strict trust boundaries.



\---



\# 61. FORMAT / PROTOCOL POSSIBILITY



If the event/artifact model becomes useful, define a documented open format for LeanAgent artifacts.



Potentially:



```json

{

&#x20; "schema": "leanagent.artifact/v1",

&#x20; "kind": "command-result",

&#x20; "inputs": {},

&#x20; "dependencies": {},

&#x20; "verification": {},

&#x20; "payload": {}

}

```



Keep schemas versioned.



Do not prematurely call it an industry standard.



\---



\# 62. WEBSITE



Build a small documentation/landing site only after core functionality is solid.



It should show:



\* what LeanAgent does,

\* real benchmarks,

\* supported agents,

\* install command,

\* demo,

\* architecture,

\* docs.



Keep it lightweight and static where possible.



\---



\# 63. OPEN-SOURCE CREDIBILITY



Do not create:



\* fake stars,

\* fake testimonials,

\* fake companies,

\* fake benchmark numbers,

\* misleading climate claims,

\* fabricated adoption.



Earn credibility through:



\* code,

\* benchmarks,

\* transparency,

\* fast issue responses,

\* clean docs,

\* reproducible tests.



\---



\# 64. FINAL PRODUCT TEST



At every stage ask:



> Does this feature actually help an AI coding agent achieve the same or better result using less unnecessary work?



If NO:



do not add it.



\---



\# 65. FINAL USER EXPERIENCE



The desired experience should eventually be as simple as:



```bash

npx leanagent init

```



then:



```text

Use Claude Code, Codex, Cursor, etc. normally.

```



LeanAgent silently optimizes.



Occasionally:



```text

⚡ LeanAgent



Session complete



Context avoided        24%

Tool calls avoided     18%

Repeated work           11 operations

Additional LLM calls    0



Quality checks:

PASS

```



That simplicity is critical.



\---



\# 66. FINAL VISION



LeanAgent should eventually become:



> \*\*the universal optimization layer for AI coding.\*\*



A world where coding agents do not repeatedly waste expensive intelligence on work a computer can already solve deterministically.



The principle is:



> \*\*Don't make the model think harder. Make sure it only has to think when thinking is actually necessary.\*\*



This should create:



\* faster coding agents,

\* cheaper AI development,

\* less wasted inference,

\* lower usage-limit consumption,

\* stronger low-cost/local AI setups,

\* lower unnecessary compute,

\* cleaner agent workflows,

\* more accessible AI-assisted development.



\---



\# YOUR JOB NOW



Build the full project described above.



Do not intentionally reduce it to a toy MVP.



Do not create fake implementations to make features appear complete.



If a provider does not expose the required interception mechanism, implement the best legitimate integration possible and clearly document the limitation.



Use the current official documentation for every coding-agent integration rather than assuming API/hook behavior.



Continuously run the project's own:



```text

tests

typecheck

lint

integration tests

benchmarks

```



as development progresses.



When a design decision is uncertain:



1\. prefer the simplest reliable implementation,

2\. preserve agent compatibility,

3\. preserve correctness,

4\. preserve local-first privacy,

5\. optimize performance only with measurement.



At completion, I expect:



\* functioning LeanAgent core runtime,

\* production CLI,

\* local artifact/cache system,

\* context optimization,

\* output compression,

\* duplicate-read protection,

\* repeated-command optimization,

\* loop detection,

\* incremental test selection,

\* repository indexing,

\* rules/configuration system,

\* agent adapters,

\* MCP integration,

\* usage profiler,

\* benchmark framework,

\* plugin SDK,

\* documentation,

\* examples,

\* cross-platform testing,

\* security hardening,

\* packaging/release tooling,

\* contributor documentation,

\* polished README and demo,

\* reproducible before/after benchmarks.



Do not stop when the repository merely compiles.



The project is finished only when a real developer can install LeanAgent, use it with a supported coding agent on a real repository, and \*\*measure that LeanAgent removed unnecessary work without reducing the quality of the final result.\*\*



