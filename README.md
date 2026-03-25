# Self-Scribing Auditor

`Self-Scribing Auditor.md` is a portable meta-prompt for generating repo-specific security audit prompt packs.

It is designed to be dropped into an arbitrary codebase, inspect that repository first, and then write a reusable sequence of prompts tailored to the system it finds. Instead of producing a generic checklist, it maps the repo's architecture, trust boundaries, lifecycle edges, coupled state, and likely attack surfaces before generating the audit workflow.

## What It Does

- Reads the local repository context first: docs, manifests, tests, configs, interfaces, deployment files, and source tree.
- Infers what kind of system the repo is, what assets matter most, and where the security-critical boundaries live.
- Generates a prompt pack that walks an agent through a full auditor-style review flow:
  - map the system
  - rank attack surfaces
  - generate falsifiable hypotheses
  - verify aggressively
  - prove impact
  - consolidate findings
- Adds optional deep-dive tracks based on tensions actually found in the repo rather than relying only on canned vulnerability categories.
- Enforces reasoning-budget control so early phases stay broad and efficient, while deeper reasoning is reserved for hard surviving leads.
- Requires evidence gates for findings, including reachability, attacker control, concrete impact, and a plausible repro path.

## What It Generates

For each target repository, it creates a markdown prompt pack with files such as:

- `README.md`
- `source-analysis.md`
- `repo-profile.md`
- `01-map-the-system.md`
- `02-rank-attack-surfaces.md`
- `03-generate-hypotheses.md`
- `04-verify-aggressively.md`
- `05-prove-impact.md`
- `06-consolidate-findings.md`
- 2 to 5 repo-native optional track files

It also creates an `outputs/` directory where each executed prompt writes its run output.

## Core Characteristics

- Portable across repositories
- Auditor-shaped workflow
- Evidence-first and proof-oriented
- Repo-native hypothesis generation
- Deterministic verification bias
- Explicit orchestration for sequential and parallel phases
- Adaptive reasoning depth instead of maximum reasoning everywhere

## Typical Use

1. Place or run `Self-Scribing Auditor.md` in the target repository.
2. Let the agent inspect the repo before generating anything.
3. Have the agent create the prompt pack under `audit-prompts/<pack-name>/` or `agentic-vuln-prompts/<pack-name>/`.
4. Once the prompts are made, tell the agent which phase to execute by explicitly writing `run phase 1`, `run phase 2`, `run phase 3`, and `run phase 4`.

## Running The Generated Prompts

After the prompt pack has been generated, the user should trigger execution by writing the phase command explicitly in chat:

1. Write `run phase 1` to execute `01-map-the-system.md`, `02-rank-attack-surfaces.md`, and `03-generate-hypotheses.md` sequentially.
2. Write `run phase 2` to execute all optional track files in parallel.
3. Write `run phase 3` to execute one `04-verify-aggressively` verification pass per surviving hypothesis, in parallel.
4. Write `run phase 4` to execute `05-prove-impact.md` and `06-consolidate-findings.md` for proof and synthesis.

In short, this project is an auditor that writes its own audit prompts for the specific repository in front of it.
