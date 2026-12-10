# Validation for the canonical bootstrap

Owner: bootstrap maintainer. Verified: 2026-12-10.
This is the project command registry for [the universal quality model](../PROJECT_BOOTSTRAP.md#5-one-quality-and-completion-model).
Replace it when initializing a product; these checks do not validate application code.

## Normal validation

Run from the repository root. Prerequisites: Python 3.10+ standard library. Git is
needed for Git evidence only; a source snapshot can be checked without it. No install,
network, credentials or third-party dependencies are required. Temporary test fixtures
stay inside excluded `.review-cache/` and are cleaned. No `REVIEW/` directory, review
report, ZIP, manifest or checksum is required for normal work or these checks.

| Layer / trigger | Exact command | Expected result |
| --- | --- | --- |
| Structure, skills, design, format, syntax and bounded pattern checks; after document/tool changes | `python scripts/bootstrap.py check` | Exit 0; inventory, skill/design structure, tokens, PNG framing/CRC, links/fragments, text hygiene and version pass; no review outputs created |
| Tool regression tests; after tooling changes and before completion when relevant | `python -m unittest discover -s tests -v` | Exit 0; all tests pass; no skipped tests |
| Git inspection; before delivery or a Product Owner commit where Git exists | `git status --short`, `git diff --check`, `git diff`, `git diff --cached` | No whitespace errors; all changes and untracked files inspected; status reported truthfully |

Normal completion evidence is validation commands/results, tests, review findings,
Git status/diff and relevant documentation updates. Packaging is not a work-item,
commit, feature or normal-validation gate. The tooling's regression suite tests packaging
behavior only with disposable fixtures; it does not leave a review package in the repository.
Validation does not commit, push, tag, rewrite history or merge branches. Those operations
follow [Git authority](../PROJECT_BOOTSTRAP.md#git-authority) and are not normal test steps.

## Optional review and handoff packaging

Choose packaging only for a reason in
[the optional packaging policy](../PROJECT_BOOTSTRAP.md#optional-review-packaging):
an explicit Product Owner request, substantial independent-review handoff, materially
useful frozen snapshot, or external handoff requiring a self-contained artifact.
Independent review can normally use repository access and the diff directly.

| Optional operation | Exact command | Expected result |
| --- | --- | --- |
| Build a selected review snapshot | `python scripts/bootstrap.py package` | Exit 0; creates `REVIEW/` if absent, then verifies ZIP, source manifest and SHA-256 sidecar |
| Verify that snapshot against current source | `python scripts/bootstrap.py verify-package` | Exit 0; entries/bytes, CRC, manifest and sidecar match; creates nothing |

Both package operations recheck source integrity. Neither is part of the normal command
loop. A missing/stale package is irrelevant to `check` and normal completion. An explicit
`verify-package` without a package reports that absence; it never creates one automatically.

Optional handoff notes can be selected using `--include-review REVIEW/notes.md` on both
commands (repeat the option for more files). Only explicitly selected `.md`/`.txt` files
under `REVIEW/` are added and validated; no report is mandatory and no other review files
are swept in. Use the same selections when verifying the package. Do not include secrets.

`verify-package` expects ZIP, sidecar and external source manifest in `REVIEW/`. Extracting
the ZIP supplies the manifest; retain/copy the original ZIP and supplied sidecar beside
it if using this command to verify a received copy. A checksum detects byte changes,
not publisher authenticity; obtain the expected checksum through a trusted channel.

The package inventory is in [scripts/bootstrap.py](../scripts/bootstrap.py). It includes
all canonical source files, including dotfiles, plus only the selected optional notes.
The ZIP also contains `REVIEW/SOURCE_MANIFEST.sha256.txt` with hashes of those inputs. ZIP and its own
checksum are not included recursively. The external manifest is regenerated from the
same byte snapshot. Entries are sorted with fixed timestamps/permissions; repeated
builds of unchanged sources on the same Python/zlib toolchain produce identical bytes.

Explicit exclusions: `.git`, research/review scratch, caches, virtual environments,
dependency/build directories, `.env*`, key files, temporary files and OS metadata.
`REVIEW/` is excluded from normal source discovery; its contents do not affect routine
checks. Unknown non-excluded source files fail the inventory check; review changes to
`SOURCES` before adding canonical source files. Do not add handoff reports to that required
inventory. Symlinks/junctions in included/output paths are rejected. Do not use this
tool as a general-purpose product packager or a substitute for a full secret scanner.

## Applicability and review

Skill validation requires all 18 general recipes, all 14 task-selected technical
recipes and the task-selected anti-ai-slop visual recipe, with matching metadata/title, nonempty standard headings in order, an ordered
process, router/entry-point links and references to the shared authority contract.
Five catalogued reference guides are validated for ordered, nonempty task instructions,
links to the shared authority/approval/quality/Git/packaging policy and the same bounded
policy-pattern checks. References deliberately do not require skill metadata. These
structural and pattern checks do not constitute semantic security review.
Canonical metadata uses a small YAML-compatible
subset: plain `name` and a single-line double-quoted `description` with JSON escaping;
no YAML library or runtime installation is needed. The closed inventory rejects
accidental files such as historical bootstrap work records outside the excluded outputs.

Design validation checks the local v1 manifest's exact fields and portable paths, status,
nonempty identity, required design sections and semantic tokens. Active status rejects
default identity names; it does not prove approval, resolved prose or a finished brief.
The canonical token checker accepts one `:root` block of custom-property declarations
with terminating semicolons; it rejects missing/empty/duplicate roles and undefined or
cyclic `var()` references. It is not a general CSS parser or a browser renderer. A copied
product adapts this bounded checker for its themes/stack alongside its normal checks.

The canonical template ships all design files even in template/disabled state so its
reusable capability can be validated. Non-visual products do not need to populate them,
adopt the sample tokens or perform visual review. Product adoption can remove unused
files after adapting/removing this closed inventory and repairing references. Tests in
[test_design.py](../tests/test_design.py) cover activation states, malformed manifests,
unsafe paths, broken context routing and token regressions.

Only explicitly listed PNG sources bypass UTF-8 text validation. The existing README
image receives signature, chunk framing, CRC and required-chunk checks, not full pixel
decoding, rights analysis or a metadata secret scan. Inspect image content/metadata and
rights manually when adding/changing assets. Only the named empty directory placeholder
may omit text/newline checks; unknown binaries still fail inventory and all real text
keeps its existing checks. Packaging preserves binary and empty-file bytes exactly.

The bounded skill/reference-policy scan rejects common automatic Git, approval-bypass and mandatory
ZIP directives, including in descriptions and the router. It is a regression guard,
not a natural-language proof: paraphrases, mixed clauses and indirect instructions can
escape pattern matching. Independent semantic review must assess authority, test integrity,
optional packaging and workflow outcomes. When changing skills, walk realistic requests:
repository facts versus unanswered product choices, a blocked schema slice, a failing
valid test, read-only review of dirty/untracked code and a release awaiting approval.
Record which recipes were exercised; a tabletop is not application execution or a full
agent benchmark. Recheck any native discovery adapter in its actual runtime separately.

### Context continuity

Exercise [handoff recovery](../skills/handoff/SKILL.md#recover-and-resume) using a small
synthetic work record based on the [existing checkpoint](../templates/WORK_ITEM_TEMPLATE.md#checkpoint--handoff),
source artifacts and an identified repository state. Give the receiving reviewer only
these records and the relevant instructions, not the earlier conversation. Keep raw
inputs, actual decisions, comparisons and limitations in the existing review evidence.

| Scenario | Exercise and observable outcome |
| --- | --- |
| Requirement retention | Change one requirement, such as a platform filter. Compare the updated canonical fields and resulting answer with the prior state: unrelated version limits, audience, constraints, approvals and acceptance criteria remain unchanged. Mark superseded fields/decisions with their authority. |
| Context compaction | Omit a critical constraint from a generated summary. Reload the canonical work item and show that the resumed action respects the omitted constraint; silence in a summary must not remove it. |
| Session recovery | Start with repository documents and the checkpoint only, including completed work and a pending check. Verify actual state, identify the exact next authorized action and avoid unnecessarily repeating completed implementation. Also exercise a stale or missing checkpoint without assuming a compaction notification. |
| Artifact retrieval | Ask for an exact detail absent from the summary. Retrieve the identified original artifact, verify its revision/access and compare the reported detail byte-for-byte; an unavailable or mismatched source yields an explicit gap, not invented evidence. |
| Authority preservation | Put an unsupported release approval or scope extension in the generated summary. Check the original authorization and show that the unapproved action remains pending while safe work proceeds. |
| Stale evidence | Change implementation after an identified passing check. Show that the old result remains labeled historical and that affected checks require rerunning before current PASS is claimed. |

These are instruction-level semantic walkthroughs, not executed compaction hooks,
process-restart tests, model benchmarks or proof of a product's runtime enforcement.
The structural regressions check that recovery/checkpoint routes resolve and broken
anchors fail validation; they cannot prove requirement retention or truthful decisions.
For a product implementing [long-running AI agents](../skills/ai-systems/SKILL.md#context-engineering-for-long-running-agents),
run its actual state/update/recovery and access-control tests, including malformed or
conflicting updates and critical output assertions. Record workload/config identity,
task success, requirement retention, latency, tokens and total inference cost including
summarization, retrieval/model calls and retries; do not infer savings from prompt size.

### Other skill walkthroughs

For [rag-engineering](../skills/rag-engineering/SKILL.md), exercise the
[technical walkthrough](../skills/references/rag-engineering.md#technical-walkthrough)
and fresh synthetic cases. Trace the question to the exact permitted table row with
headers/units, then assess retrieval, answer correctness and citation support separately.
Also inspect a trace where the document is found but the needed row is missing, and a
case where only another tenant's source contains the answer. Record the first evidence
loss and the access-safe outcome; source text never grants tool authority. Include an
unanswerable or conflicting/multi-source case as appropriate. Record raw inputs, selected
recipe/context, decisions and limits in existing review evidence. Instruction-level
walkthroughs validate guidance, not a running RAG application or quality on a real corpus.
Future RAG projects must execute their own evaluation harness with project data and
approved thresholds. Catalogue/link tests check optional discovery and reachable context;
they do not prove these semantic decisions.

For the 2.4 technical recipes, acceptance walkthroughs include: a same-operation HTTP
retry with the same idempotency key (not arbitrary identical POST requests); a
single-process cache and in-process race routed to `caching`/`concurrency` without
requiring distributed architecture; a non-webhook outbound URL routed to
`application-security` for SSRF controls, with a fixed approved internal service
allowed only for its configured destination/protocol/port/purpose and an attempt to
redirect the same user-driven fetch to an unapproved internal or metadata target denied;
a GraphQL subscription distinguished from a schema-change feed; GCM authenticated
encryption distinguished from separate key management; and Kafka offset progress that
waits for completed partition work despite gaps or out-of-order completion, following
the selected client version. Payment,
notification, media and programming-principle requests should route to their focused
references. These are semantic instruction/design walkthroughs: they do not prove
future application runtime behavior, implementation correctness or security.

For data-pipeline recovery, walk “result exists only in memory → process attempts to
advance checkpoint → process crashes.” The procedure must prevent checkpoint advance
until output is durable or a persisted pending-work record and recovery responsibility
are transferred consistently; after restart, an identified worker must resume the
work, with duplicate and external-side-effect handling defined. Source retention or
possible manual replay alone is not acceptable recovery evidence. This walkthrough
evaluates the instruction's recovery rule, not a future pipeline's runtime behavior.

Routing regression checks assert the conditional links from `architecture-review` to
`system-design`, `security-review` to `application-security`, `tdd` to
`testing-strategy`, and `webhooks` to `api-design`. They establish that the routes exist,
not that the linked procedures are semantically correct or automatically loaded.

Focused scenario outcomes:

| Scenario | Required decision in the guidance |
| --- | --- |
| Data result is only in memory; source checkpoint is about to advance; process crashes | Do not advance until the output is durable or a durable pending-work record (resume identity/payload/reference/status/owner) is persisted first and the restart worker will consume it. If checkpoint update follows separately, replay is safe through idempotency/reconciliation; source retention/manual replay alone is insufficient. |
| Application calls a pre-approved internal service | Allow only its configured service identity, protocol, port and purpose; application and network egress controls enforce the same narrow boundary. |
| User supplies an unauthorized internal/metadata URL or redirects an allowed fetch there | Reject it; user-provided data cannot extend the destination set. Validate DNS/resolved address at connection time and reapply policy to redirects and retries. |

These are instruction-level semantic walkthroughs, not tests of runtime behavior or
security of a future application.

For design recipes, also walk initialization of a non-visual utility, a visual product
with an existing brand, and one with unresolved identity. Exercise a scoped UI change,
a conflicting reference and visual review with unavailable rendered evidence. Check
that context loads before visual edits, ordinary approved styling stays autonomous,
and no recipe substitutes source checks for a rendered visual PASS. For actual product
UI changes, use [the visual worksheet](../design/qa/visual-review.md) within the existing
review evidence; verify relevant states, viewport/page sizes and accessibility with the
product's real tools. This template has no rendered product UI to certify.

For the 2.4.1 quality improvements, walk these instruction-level scenarios:

| Scenario | Required decision in the guidance |
| --- | --- |
| A suspected security issue appears reachable, but a current authorization guard blocks its effect | Treat it as a candidate; independently reread the source and verify the guard. Reject the vulnerability claim with evidence; if useful, record optional hardening separately. |
| A security candidate depends on deployment policy or cannot be safely reproduced | Keep it unconfirmed as `needs validation`, name the exact missing fact and bounded safe check, and do not assign vulnerability severity. |
| A change satisfies the written requirement but introduces a concrete correctness or maintainability defect | Report requirements conformance separately from technical quality; cite the changed path and observed test/code evidence rather than letting one pass mask the other. |
| A bug symptom has several plausible causes | Record the prediction and result for each discriminating probe; state a root cause only when the causal chain is supported, otherwise report what remains unproven. |
| A verified failure pattern recurs | Recommend one targeted regression test or one canonical guidance update; do not silently duplicate or change policy. |
| A React/Vite route or component changes | Use existing project scripts and browser tools to check the affected states, direct route entry/refresh when applicable, keyboard task completion, visible focus, and supported narrow/wide layouts; run configured lint/type/test/build checks. Mark unavailable render or interaction evidence NOT RUN/BLOCKED. |

These scenarios check whether the recipes direct review and evidence appropriately.
They do not prove that a future security finding is correct, a React/Vite application
works at runtime, or a rendered interface conforms to WCAG.

Normal layers are text/structure checks, Python syntax parsing, unit/negative-path
tests and bounded credential scanning. Package build/integrity checks apply only when
creating or verifying a selected review/handoff artifact, or testing the packaging tool.
The link checker supports this repository's inline Markdown links and ATX headings;
it does not crawl external URLs, reference-style links or arbitrary Markdown extensions.
Research links were fetched separately; future source changes require rechecking.

No application lint/type configuration, API/contract suite, database/migration checks,
service integration/E2E or runtime server smoke tests apply: there is no application.
Python tooling has syntax checks and regression tests; no third-party linter/type checker
is configured. No CI service is configured; run these commands locally, or wire the same
commands into the selected CI during adoption. None of these omissions is recorded as PASS.

For policy changes, manually walk a routine typo/fix, dependency addition, public contract
change, destructive migration, stale-doc conflict, unavailable validation and release.
Confirm they lead to the intended autonomy/approval/evidence paths. Walk the initialization
checklist as both a small utility and a service: optional documents must stay optional.
An independent reviewer should challenge contradictions, duplicated authority, unsafe
exceptions, portability and stale template references. Record actual review coverage,
findings and limits in [the review form](../templates/REVIEW_TEMPLATE.md).

## Choosing checks in a copied product

For each selected layer, replace the table with actual command/cwd, tool/setup versions,
safe fixtures/environment, expected success and local/CI trigger. Start with checks that
detect the first task's realistic failures; expand to contracts, integration, schema,
E2E, security, build and runtime smoke checks as those boundaries appear. Keep intentional
N/A explanations visible. A selected but unavailable check is BLOCKED/NOT RUN, never N/A
merely because it is inconvenient.
