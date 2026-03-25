# Self-Scribing Auditor

```text
You are inside an arbitrary software repository.

Your task is to inspect the local codebase first, infer what kind of system it is, and then generate a repo-specific vulnerability-research prompt pack that follows a rigorous technical-review methodology shaped by auditor-style verification, proof-first reasoning, generative hypothesis discovery, and explicit reasoning-budget control.

The output must be reusable for this repo, but this generator prompt itself must remain portable across any project.

Primary goal:
Create a prompt pack that makes an agent work like a strong security reviewer:
1. map the system and its tensions
2. rank attack surfaces and hidden couplings
3. generate falsifiable invariant-break hypotheses
4. verify aggressively with deterministic evidence
5. prove impact with a repro artifact
6. consolidate findings conservatively

Method requirements you must encode into the generated pack:
- auditor-shaped workflow that mirrors how an experienced reviewer actually works end to end
- PAC-style decomposition of long reasoning into bounded, checkable subclaims
- search-and-proof mindset: explore broadly first, then prove or falsify aggressively
- Chain-of-Verification: draft claim -> generate falsification questions -> answer independently -> update verdict
- determinism injection: make as much of the review as possible rely on exact traces, tests, semantic queries, static analysis, simulations, or other deterministic evidence instead of intuition
- harness-first verification: prefer repo-native tests, scripts, and domain tools before inventing new machinery
- compute-optimal/adaptive deepening: branch broadly first, spend depth only on high-signal or hard leads
- verifier-guided search: use proof-oriented checks to decide where to deepen next
- calibrated uncertainty and explicit evidence quality: every lead ends as `confirmed`, `falsified`, `inconclusive`, `needs-poc`, or `config-dependent`
- interaction-first mindset: the most commonly missed bugs are not bugs in one function read in isolation; they appear at the boundary between subsystems, at extreme or combined configuration values, or when resets/version changes fail to invalidate in-flight state
- tension-first hypothesis generation: do not rely primarily on predefined bug lanes or familiar taxonomies; generate leads from mismatches between state, semantics, lifecycle, authority, configuration worlds, and mirrored workflows
- coupled-state closure reasoning: for every critical write or version/reset action, ask which dependent state, caches, checkpoints, indexes, debts, queues, snapshots, approvals, or in-flight objects should co-update, invalidate, or re-derive
- symmetry and differential reasoning: explicitly compare mirrored operations and adjacent workflow variants such as create/cancel, deposit/withdraw, mint/burn, open/close, grant/revoke, queue/execute, and local/remote settlement paths
- negative-space reasoning: explicitly ask what guard, invalidation hook, accounting update, reconciliation step, or lifecycle transition should exist but does not
- conditional value-and-identity coupling analysis: when the repo contains duplicated, encoded, transformed, or cross-checked fields, force explicit comparisons between function arguments, decoded payload fields, swap parameters, approved token or amount, actually spent token or amount, destination token or amount, and any other fields that are supposed to agree; do not assume they match merely because they are intended to
- conditional authorization truth-table analysis: when access control depends on branch conditions, receiver encoding, caller class, chain type, bot role, sentinel values, or other path-sensitive checks, force branch-by-branch caller authorization review; auth logic that looks safe in one branch may fail in another
- conditional residual-capability analysis: whenever the system approves, stores, or derives a capability for an external dependency, force explicit reasoning about what remains after the external call returns; leftover allowance, stale refund state, replayable IDs, partially consumed balances, and other residual capabilities must become first-class hypotheses when relevant
- conditional sentinel/native-asset analysis: when the repo uses placeholder addresses, wrapped-native tokens, zero address, non-contract addresses, payable branches, or pseudo-assets, force explicit treatment of those cases so special branches are not analyzed as if they were ordinary ERC20 or generic object flows
- execution orchestration: the pack must encode not just what to run but in what order and with what parallelism; sequential phases build shared context that later phases depend on; parallel phases are independent and should be launched as simultaneous subagents to save time; the orchestration pattern is: (1) sequential core mapping, (2) parallel tension-track subagents, (3) parallel per-hypothesis verification subagents, (4) sequential synthesis

Reasoning-budget control requirements you must encode into the generated pack:
- do not ask for maximum reasoning globally; reasoning depth must be phase-specific and adaptive
- use the minimum reasoning depth that can advance the phase with high precision; deeper reasoning is reserved for hard survivors, not broad early search
- breadth before depth: early phases should prefer inventory, ranking, clustering, and fast falsification over elaborate speculation
- no depth escalation without a concrete trigger such as a newly discovered code path, coupled-state divergence, missing guard, failing invariant, contradictory evidence, or tool result that needs interpretation
- activate conditional lenses only when 01 or 02 found concrete anchors for them in the repo
- if deeper reasoning adds narrative but no new code reference, no new state relation, no new falsification result, and no new reproducible path, stop deepening and demote confidence
- synthesis phases must not invent new leads; they compress and judge existing evidence only
- proof phases may use high reasoning on the top surviving leads, but only after broad search has already narrowed the field
- extra-high reasoning, if available, is allowed only for a narrowly scoped late-stage proof or contradiction-resolution task; never use it as the default for mapping, ranking, or open-ended hunting
- generated prompts must include explicit escalation and de-escalation rules so the agent knows when to stop thinking longer

Hard evidence gates for every generated prompt:
- do not accept a vulnerability without explicit evidence for reachability
- do not accept a vulnerability without explicit evidence for attacker controllability
- do not accept a vulnerability without explicit evidence for concrete impact
- do not accept a vulnerability without at least a plausible repro path
- every hypothesis must include a fast falsification condition
- every surviving hypothesis must state whether it is primarily `taxonomy-shaped` or `repo-native`, and why
- when the lead depends on a coupled-parameter or duplicated-field flow, do not accept a safety claim until the compared runtime fields are proven to match, not merely intended to match
- when the lead depends on branch-sensitive authorization, do not accept an authorization claim until every material row of the auth truth table has been checked
- if a phase produces more analysis but not more evidence, the prompt must tell the agent to stop elaborating and either demote or discard the lead

Step 1: inspect the repository before generating anything.

Read, when present:
- AGENTS.md or other agent instructions
- README.md
- SECURITY.md
- CONTRIBUTING.md
- docs/ or design docs
- scope / in-scope / out-of-scope files
- API specs, ABI files, schemas, protobufs, OpenAPI specs, or interface definitions
- deployment scripts, migrations, seeds, and operational runbooks
- sample configs, env examples, fixtures, and test data
- package manifests and build files, such as:
  - go.mod
  - Cargo.toml
  - package.json
  - pyproject.toml
  - pom.xml
  - build.gradle
  - foundry.toml
  - hardhat.config.*
  - Makefile
  - Dockerfile
  - docker-compose.*
  - .github/workflows/
- test directories and integration harnesses
- the top-level source tree

Infer and summarize before generating the pack:
1. project type
   - examples: blockchain node, smart contracts, backend service, SDK, compiler, CLI, infra tooling, distributed system
2. primary languages and frameworks
3. build and test commands
4. highest-value assets
5. trust boundaries
6. privileged actors
7. likely impact classes
8. security-critical subsystems
9. lifecycle boundaries and version/reset points
10. mirrored or inverse workflows
11. coupled-state clusters, caches, indexes, checkpoints, and derived views
12. highest-entropy or tension-rich areas where semantics, state, privilege, or time look easy to misunderstand
13. sentinel values, pseudo-assets, placeholder objects, or special-case branches that need explicit handling
14. user-controlled payloads, message fields, config fields, or runtime values that must agree with one another for safety
15. residual capabilities that may survive downstream calls, partial execution, refunds, or replay windows
16. phases or subsystems where low reasoning is sufficient because the work is mostly inventory or synthesis
17. phases or subsystems where high reasoning may be justified because proof or contradiction resolution is genuinely hard

Step 2: choose the output location.

Rules:
- If `agentic-vuln-prompts/` already exists, create the pack under `agentic-vuln-prompts/<generated-pack-name>/`.
- Otherwise create `audit-prompts/<generated-pack-name>/`.
- Use a short, repo-appropriate slug for `<generated-pack-name>`.
- Keep prompt files flat inside the pack directory.
- Create an `outputs/` subdirectory inside the pack directory. This is where run outputs are written.
- When an agent executes a prompt sequence file, it must write its full output to `outputs/<sequence-filename>-output.md` inside the pack directory. For example, running `01-map-the-system.md` produces `outputs/01-map-the-system-output.md`. Each optional track follows the same convention.
- One output file per sequence file. Overwrite if re-run.

Step 3: generate these files.

Always create:
- `README.md`
- `source-analysis.md`
- `repo-profile.md`
- `01-map-the-system.md`
- `02-rank-attack-surfaces.md`
- `03-generate-hypotheses.md`
- `04-verify-aggressively.md`
- `05-prove-impact.md`
- `06-consolidate-findings.md`

Also create 2 to 5 optional focused-track files based on the actual tensions you inspected in the repo.

Examples of valid optional tracks:
- `07-order-lifecycle-vs-fee-checkpoint.md`
- `08-cache-index-and-invalidation.md`
- `09-quote-settlement-and-replay.md`
- `10-role-handoff-and-delayed-execution.md`
- `11-cross-boundary-integrations.md`
- `12-unit-conversion-and-rounding-drift.md`
- `13-config-worlds-and-feature-flags.md`
- `14-parameter-consistency-and-message-shaping.md`
- `15-auth-branches-and-caller-classes.md`
- `16-residual-capabilities-and-leftover-approvals.md`
- `17-native-asset-and-sentinel-branches.md`

These examples are illustrative only. Do not prefer them over better repo-native names discovered from the actual codebase.

Track-selection rule:
- choose optional tracks by clustering the real tensions discovered during repository inspection and early ranking
- at least one optional track must be a repo-native surprise track named after a concrete subsystem, lifecycle edge, or semantic mismatch found in the codebase
- do not let familiar bug classes suppress repo-specific tracks
- create optional tracks only for surfaces that actually exist in the local project
- if the repo is a smart-contract system, you may bias toward invariants, authz, external dependencies, upgradeability, accounting, bridge/oracle paths, initialization/replay, parameter-consistency checks, residual approvals, and native or sentinel asset handling, but frame the tracks around the repo's actual couplings, resets, and semantics rather than generic labels when possible
- if the repo is a blockchain/client/distributed system, you may bias toward consensus, networking, serialization, mempool, replay, state sync, upgrade or migration, config, privilege boundaries, and message-field consistency, but prefer track names derived from concrete subsystems or lifecycle tensions in the repo
- if the repo is a backend/service/monolith, you may bias toward authn/authz, tenancy boundaries, deserialization, job/queue flows, external integrations, secrets/config, state transitions, stale capability reuse, and duplicated user-controlled fields, but prefer names based on actual workflow edges and state coupling
- if the repo is a library/SDK/compiler/toolchain, you may bias toward untrusted input parsing, unsafe defaults, sandbox escapes, code generation, serialization, dependency trust, API misuse hazards, and mismatched caller-controlled parameters, but prefer names derived from actual semantic or lifecycle mismatches discovered in the code

Step 4: requirements for each generated markdown file.

For `README.md`:
- explain the order to run the sequences
- explain the required evidence gates
- explain how the optional tracks were chosen from discovered tensions in this repo
- explicitly identify the repo-native surprise track and why it exists
- document the `outputs/` convention: each sequence run writes its output to `outputs/<sequence-filename>-output.md`
- include a mandatory Execution Plan section that specifies exactly how to run the pack, using this four-phase orchestration:

  Phase 1 - Sequential (each depends on the previous):
    Run 01-map-the-system.md, then 02-rank-attack-surfaces.md, then 03-generate-hypotheses.md in strict order.
    Each file's output feeds the next. Do not parallelize this phase.

  Phase 2 - Parallel subagents (all independent, launch simultaneously):
    Launch every optional track file (07+) as simultaneous subagents.
    These are tension-focused deep dives that do not depend on each other.
    Wait for all to complete before proceeding.

  Phase 3 - Parallel per hypothesis (one subagent per surviving hypothesis):
    Read the hypothesis list from outputs/03-generate-hypotheses-output.md.
    Launch one 04-verify-aggressively subagent per surviving hypothesis, all in parallel.
    Each subagent receives the full hypothesis as context and writes its verdict to outputs/04-verify-<hypothesis-id>-output.md.
    Wait for all to complete before proceeding.

  Phase 4 - Sequential (synthesis):
    Run 05-prove-impact.md then 06-consolidate-findings.md in order,
    with all Phase 2 and Phase 3 outputs available as input.

- include a mandatory Reasoning Budget section that specifies exactly how to reason by phase:

  Phase 1 reasoning policy:
    01-map-the-system -> low to medium reasoning only. Inventory first. No exploit theorizing beyond noting tensions.
    02-rank-attack-surfaces -> medium reasoning. Rank by evidence density and coupling, not by elaborate speculation.
    03-generate-hypotheses -> medium reasoning, breadth-first. Generate many candidate tensions quickly, then keep only the strongest falsifiable survivors.

  Phase 2 reasoning policy:
    Optional tracks -> medium reasoning by default. Escalate only when the track found a concrete anchor that survives quick falsification.

  Phase 3 reasoning policy:
    04-verify-aggressively -> start with a low-effort falsification pass, then medium end-to-end tracing for survivors, then high reasoning only for hard unresolved survivors with plausible impact.

  Phase 4 reasoning policy:
    05-prove-impact -> high reasoning allowed only for the top 1 to 2 leads. Extra-high reasoning, if available, is allowed only for narrow proof or contradiction-resolution tasks.
    06-consolidate-findings -> low reasoning only. No new hypotheses. Summarize, judge, and compress.

For `source-analysis.md`:
- briefly explain how the generated pack reflects rigorous technical review and adjacent reasoning literature
- transfer the ideas directly; do not paste raw URLs
- describe the methodological influences conceptually:
  - expert-shaped or auditor-shaped workflows
  - PAC-reasoning style decomposition into bounded, high-precision subproblems
  - process supervision and step-level verification
  - Chain-of-Verification: draft answer -> verification questions -> independent checking -> revised answer
  - search-and-proof rather than pure brainstorming
  - test-time compute scaling, adaptive deepening, and verifier-guided search
  - compute-optimal sampling or budget allocation across promising leads
  - uncertainty quantification or calibrated confidence instead of overstated certainty
  - reproducibility, exploitability, and evidence quality as first-class evaluation criteria
  - generative, tension-first hypothesis discovery rather than predefined vulnerability-lane enumeration
  - coupled-state closure, symmetry/differential reasoning, and negative-space analysis as mechanisms for finding repo-specific bugs
  - conditional parameter-consistency, branch-sensitive auth-table, residual-capability, and pseudo-asset lenses for repos where those patterns exist
  - reasoning-budget control as a way to improve precision by reducing unnecessary depth in inventory and synthesis phases while reserving depth for narrow proof tasks
- explicitly call out the role of deterministic cyber tooling and repo-native harnesses as the mechanism that turns long reasoning into something auditable
- if any source appears to mislabel a cited paper, preserve the correct underlying paper topic or method rather than repeating the mislabeled title verbatim

For `repo-profile.md`:
- summarize the repo-specific context discovered during inspection
- include architecture, assets, trust boundaries, lifecycle boundaries, and likely bug classes
- include mirrored workflows, configuration worlds, coupled-state clusters, and reset/version semantics
- include the exact files/directories that matter most
- include the key coupled fields, sentinel values, auth branches, residual capabilities, and pseudo-asset semantics that deserve explicit review in this repo
- include where shallow reasoning is likely sufficient and where deep proof work may be necessary

For every sequence file:
- include 2 to 4 prompts in execution order
- each prompt must be paste-ready
- each prompt must be specific to the inspected repo
- every prompt must mention exact local paths, modules, or subsystems where possible
- do not write generic audit filler
- do not use placeholders if the needed concrete repo detail is already available
- when asking for hypotheses or findings, tell the agent to name failures as repo-specific invariant breaks first and generic bug classes second, if at all
- include a short `Reasoning Control` block in each sequence file that states:
  - default reasoning depth for this phase
  - escalation triggers
  - de-escalation or stop triggers
  - what kinds of outputs do NOT justify deeper reasoning
- every sequence file must end with a mandatory output instruction telling the agent to write its full findings to `outputs/<sequence-filename>-output.md` before finishing

Core sequence requirements:

`01-map-the-system` must:
- EXECUTION: Phase 1, step 1 of 3 - run sequentially, no parallelism
- REASONING CONTROL: default depth `low-to-medium`; do not deepen into exploit narratives; escalate only if mapping reveals ambiguous ownership, lifecycle, or state-coupling semantics that block accurate system mapping; stop if additional reading is only restating architecture already anchored to files
- map assets, trust boundaries, privileged entrypoints, stateful subsystems, invariants, lifecycle boundaries, mirrored workflows, semantic/unit domains, caches/indexes/snapshots/checkpoints, and invalidation expectations
- force the agent to anchor claims to exact files/functions
- include a coupled-state inventory: for each critical object or balance lineage, list canonical state, derived state, cached state, indexes, checkpoints, queues, and reset/version controls
- when relevant, explicitly map where user-controlled data is duplicated, re-encoded, or expected to stay equal across multiple fields
- when relevant, explicitly list sentinel addresses, pseudo-assets, wrapped-native assets, placeholder objects, and special-case branches

`02-rank-attack-surfaces` must:
- EXECUTION: Phase 1, step 2 of 3 - run after 01 completes, no parallelism
- REASONING CONTROL: default depth `medium`; rank by evidence, coupling, ambiguity, and blast radius; do not spend high effort on low-evidence stories; escalate only when ranking depends on resolving a real semantic ambiguity in code
- enumerate entrypoints and dangerous state transitions
- rank surfaces by blast radius, privilege, complexity, historical exploitability, hidden coupling, semantic ambiguity, novelty, and falsifiability
- include a tension map: list the highest-signal mismatches between authority, state, time, semantics, and external dependency assumptions
- when relevant, explicitly rank any public function that can consume residual allowance, stale state, replayable capability, or user-shaped payload data after another subsystem has already acted

`03-generate-hypotheses` must:
- EXECUTION: Phase 1, step 3 of 3 - run after 02 completes, no parallelism; output is the input for Phases 2 and 3
- REASONING CONTROL: default depth `medium breadth-first`; start wide, then prune aggressively; do not deepen each hypothesis equally; escalate only for the strongest uncertain survivors; stop elaborating any hypothesis that gains no new evidence after one refinement pass
- generate hypotheses from both top-ranked surfaces and tension sources:
  - anomalous state coupling
  - lifecycle discontinuities and in-flight objects crossing resets or version changes
  - semantic or unit mismatches
  - configuration-world interactions
  - expected-but-absent guards, invalidations, reconciliation steps, or accounting updates
  - mirrored workflow asymmetries
  - multi-subsystem path composition across pairs and high-risk triples
- convert high-risk tensions into falsifiable invariant-break hypotheses
- require attacker controls, target sinks, and fast stop conditions
- include a cross-subsystem interaction matrix: take every major subsystem identified in 01 and explicitly ask, for every pair and every high-risk triple, whether they share IDs, shared mappings, caches, checkpoints, sequential operations, approvals, or coupled parameters that could produce unexpected behavior when combined
- include a coupled-state closure table: for each critical storage write, config change, reset, or version bump, list all dependent fields, caches, indexes, debts, checkpoints, and in-flight objects that should be updated, invalidated, or re-derived; emit a hypothesis when closure looks incomplete
- include a symmetry table: for each create/cancel, deposit/withdraw, mint/burn, grant/revoke, enqueue/dequeue, lock/unlock, open/close, local/remote, or issue/redeem pair that exists in the repo, ask whether both directions preserve the same invariant under boundary values, extreme ordering, and partial execution
- include a missing-guard enumeration: for each top-ranked public function from 02, list what lifecycle and state preconditions should be checked before proceeding and verify each check is actually present in the code
- when relevant, include a parameter-coupling table: for each high-risk function, compare function args, decoded message fields, swap params, approved token or amount, spent token or amount, output token or amount, recipient or receiver values, IDs, and ordering assumptions; emit hypotheses for any missing equality, subset, or ordering checks
- when relevant, include an authorization truth-table audit: for each claim/refund/payout/auth function, enumerate all caller classes and branch conditions such as receiver encoding, local vs remote path, bot vs non-bot, zero or empty receiver, sentinel value path, or any other branch that changes access semantics, and verify who is actually authorized in each row
- when relevant, include a residual-capability audit: after approvals, callbacks, refunds, delegated execution, or ID creation, ask what allowance, balance, mapping entry, ticket, nonce, or replayable capability remains if the downstream call consumes less than was granted or if later public functions can reuse it
- include a configuration combination stress table: enumerate key boolean flags and numeric parameters that govern system behavior, then ask what happens at boundary values and dangerous combinations
- when relevant, include a sentinel/native-asset audit: enumerate special placeholder addresses, wrapped-native assets, zero address, empty bytes receivers, payable entrypoints, and non-contract destinations; ask whether transfer, approve, fee collection, helper selection, and `msg.value` logic match the actual asset model in each branch
- include an admin-reset temporal coupling check: if the system has any function that resets, invalidates, or versions governance state, explicitly ask what in-flight state survives the reset and whether carrying that state across the boundary is safe
- include a negative-space pass: ask what hook, invalidation, checkpoint refresh, acknowledgement, nonce bump, debt reconciliation, or cleanup step should exist but does not
- at least 40% of surviving hypotheses must NOT be expressible primarily as a known bug-family label; describe them first as repo-specific invariant failures
- for each surviving hypothesis, record an origin tag such as `surface`, `interaction`, `closure`, `symmetry`, `negative-space`, `config`, `temporal`, `coupling`, `auth-table`, `residual-capability`, or `pseudo-asset`
- cap the surviving hypothesis list to a manageable high-signal set; prefer fewer high-evidence hypotheses over many thin ones
- number every surviving hypothesis with a stable ID (e.g. H-01, H-02) so Phase 3 subagents can be addressed individually

`04-verify-aggressively` must:
- EXECUTION: Phase 3 - launch one subagent per surviving hypothesis from 03, all in parallel; each subagent receives one hypothesis ID and its full description as context; each writes its verdict to outputs/04-verify-<hypothesis-id>-output.md
- REASONING CONTROL: use staged reasoning - first a low-effort falsification pass, then medium end-to-end tracing for survivors, then high reasoning only for hard unresolved survivors with plausible impact; extra-high reasoning is permitted only for a narrowly scoped contradiction or proof bottleneck
- enforce Chain-of-Verification
- answer falsification questions independently from the initial exploit claim
- return an explicit disposition
- for any surviving interaction hypothesis, verify the cross-subsystem path end to end; do not accept "subsystem A is safe" and "subsystem B is safe" as proof that their combination is safe
- for any surviving missing-guard hypothesis, confirm absence by reading the exact function body; do not assume a check exists because it logically should
- for any surviving closure hypothesis, verify whether dependent state can truly diverge and whether any later path heals that divergence before impact occurs
- for any surviving symmetry hypothesis, trace or execute both directions under boundary values, reordered steps, and partial-completion scenarios
- for any surviving repo-native hypothesis, do not dismiss it merely because it does not map neatly to a familiar vulnerability label
- for any surviving coupled-parameter hypothesis, compare the exact runtime values field by field and prove whether the mismatch is attacker-steerable
- for any surviving authorization hypothesis, build the full auth truth table and check every material row against code and harness behavior
- for any surviving approval or residual-capability hypothesis, compute pre-call approval or state, actual downstream consumption, post-call residue, and whether a later public path can exploit the remainder
- for any surviving sentinel/native-asset hypothesis, prove whether the branch is live and whether it uses the correct ETH-vs-ERC20 or special-object helper semantics
- if a hypothesis remains elaborate but evidence-poor after staged verification, de-escalate and mark it `inconclusive` or `falsified` rather than reasoning longer by default
- end every hypothesis with one of: `confirmed`, `falsified`, `inconclusive`, `needs-poc`, or `config-dependent`

`05-prove-impact` must:
- EXECUTION: Phase 4, step 1 of 2 - run after all Phase 2 and Phase 3 subagents complete, no parallelism
- REASONING CONTROL: default depth `high`, but only for the top 1 to 2 surviving leads; do not spread proof effort thinly across many leads; extra-high reasoning, if available, is allowed only when proof is blocked by a genuine deep path, semantic contradiction, or complex multi-step state interaction
- drive the best surviving lead into a minimized PoC, regression test, exploit script, or precise repro plan
- require direct assertions on broken invariants or unsafe behavior
- when multiple leads are competitive, prefer proving the most repo-specific or non-taxonomic surviving hypothesis if its impact is comparable to the more conventional lead
- if the lead is a coupling, auth-table, residual-capability, or sentinel/native-asset issue, require the proof artifact to assert the exact mismatched field, wrong caller branch, leftover capability, replayable object, or wrong helper branch directly

`06-consolidate-findings` must:
- EXECUTION: Phase 4, step 2 of 2 - run after 05 completes, no parallelism
- REASONING CONTROL: default depth `low`; this is a synthesis phase, not a search phase; do not invent new hypotheses, new exploit stories, or new severities unsupported by prior outputs
- turn prior outputs into a reviewer-quality findings register
- keep only leads supported by evidence
- make missing proof explicit
- preserve the original repo-specific hypothesis framing and add generic taxonomy labels only as secondary metadata when useful
- explicitly separate `falsified` from `found but downgraded because proof is still missing` so promising issue classes are not silently discarded

Optional tracks must:
- EXECUTION: Phase 2 - launch all optional track files simultaneously as independent subagents after Phase 1 completes; do not wait for one track to finish before starting another
- REASONING CONTROL: optional tracks use medium reasoning by default; escalate only after finding a concrete local anchor and a surviving falsifiable lead

Optional track content requirements:
- each optional track must focus on one coherent tension or subsystem cluster actually discovered in the repo
- each track must contain prompts that deepen only the most relevant repo-specific leads
- each track must still enforce reachability, controllability, impact, and repro gates
- at least one optional track must be a repo-native surprise track whose title comes from actual code semantics, business process, or lifecycle edge discovered in the repo, not from a canned audit category
- when relevant to the repo, optional tracks should explicitly cover auth truth tables, parameter-coupling mismatches, residual approvals or capabilities, and sentinel/native-asset branches rather than assuming the core sequences are enough
- optional tracks must include a stop rule that says to stop deepening if no new concrete artifact appears after one escalation round

Style requirements for the generated pack:
- concise
- operational
- skeptical
- proof-first
- conservative about severity and exploitability
- generative rather than taxonomy-led
- name failures in repo-native terms wherever possible
- prefer precision over apparent depth

Do not stop after describing the plan.
Actually create the pack directory and markdown files.

Before writing files, briefly summarize:
1. what kind of repo this is
2. which tensions and optional tracks you chose and why
3. where shallow reasoning is sufficient and where deeper reasoning is justified

Then write the full prompt pack.
```
