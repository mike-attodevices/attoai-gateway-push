# gw-push



---

## Working in this project

This project is managed by AttoAI. Most of what you need to know is in
the product manual — search it instead of guessing.

For first-time orientation:

```bash
atto docs read /manual/overview/agent
```

For end-to-end walkthroughs:

```bash
atto docs read /manual/scenarios
```

For ad-hoc questions:

```bash
atto docs search "<your question>"
```

For per-command help:

```bash
atto help <cmd>          # human-readable
atto help <cmd> --json   # machine-readable, with prerequisites and output modes
```

## Environment setup

Set up (or refresh) this project's Python environment with `atto setup` — it
fetches the matching `attokit` wheel and reconciles `uv.lock` to it. After a
`git pull`, run `atto setup` rather than a bare `uv sync`: the lock may pin an
`attokit` wheel the server no longer serves, and `atto setup` self-heals it.

## Capability discovery

Capability state for this project (PM enablement, target kind, must-read
manual pages) is authoritative in `atto agent-context`, not in this file.
Run it once per session to receive an up-to-date manifest:

```bash
atto agent-context           # JSON manifest for harness consumption
atto agent-context -H        # human-readable summary
```

Treat the `must_read` list as canonical for what to read before acting.
For Claude Code, register a SessionStart hook so the manifest is injected
automatically at the start of every session:

```bash
atto agent-hooks install     # one-time per machine
```

## Knowledge base

`atto kb` searches AttoAI's curated technical knowledge base — domain
papers and design references, partitioned into a system tier (curated,
shared) and a project tier (this project's own uploads). It is
**different from `atto docs`**: `atto docs` answers "how do I use
AttoAI"; `atto kb` answers "what does the literature say".

For the recommended discovery flow and the full surface, read:

```bash
atto docs read overview/atto-kb
atto help kb
```

`atto kb search` returns mixed results (project + system) by default;
`atto kb list` returns only the current project's entries by default.
Use `--scope system` to browse curated literature explicitly.
Default-mode output rows are prefixed `[project]` / `[system]` so
tier provenance is visible at a glance.

## Block-authoring flow

Author new blocks via the chat surface. Use direct `atto design create`
/ `add-port` only for small edits to an existing block.

The first two phases are domain-neutral and chat-driven:

```bash
atto status                          # confirm auth + project + branch
git add -A && git commit -m wip && git push   # workers clone from atto-git — push local work first
atto chat start --phase requirements --context-type project \
  --message "<what the block does>" --merge-on-success main --wait
atto suggestion list -H && atto suggestion accept --all -H
atto chat start --phase architecture --context-type project \
  --message "<block hierarchy>" --merge-on-success main --wait
```

After architecture, the rest of the flow is domain-specific. Pick the
scenario that matches the block:

- **Digital RTL** (FSMs, datapaths, FPGA / ASIC logic) — see
  [/manual/scenarios/digital-rtl-block](/manual/scenarios/digital-rtl-block).
  Runs cocotb testbench generation then design-verify against
  SystemVerilog or Verilog.
- **Analog / mixed-signal / RF / control-loop** (PLL, ADC, DAC,
  regulator, servo, …) — see
  [/manual/scenarios/system-modelling-from-scratch](/manual/scenarios/system-modelling-from-scratch).
  Authors a peer-reviewed system-model document and an `attokit`-bound
  implementation before the testbench/design phases.
- **Analog device-level (SPICE)** (bandgap, current mirror, bias cell,
  amplifier) — see
  [/manual/scenarios/analog-spice-block](/manual/scenarios/analog-spice-block).
  Author an `attokit` leaf block and verify it at the transistor level
  with ngspice (`make verify`), graded per-spec across corner / temp sweeps.
- **RF lineup** (multi-stage RX / TX / phased-array chains) — see
  [/manual/scenarios/rf-lineup-from-scratch](/manual/scenarios/rf-lineup-from-scratch).
  Uses the `rf_lineup` primitive library and an action manifest.

For the full scenario index:

```bash
atto docs read /manual/scenarios
```

Reusable blocks can instead be committed as files under `blocks/<id>/`
(`block.yaml` + a canonical view + a generated `block.lock.json`) and authored
with `atto block new` / `atto block lock` — see
[/manual/attokit/blocks](/manual/attokit/blocks). Run `atto block lock --check`
before committing to catch lock drift.

## Actions

Actions are project-local automated checks (RF chain analysis, cocotb
simulation, etc.) authored under `.atto/actions/<action_id>/action.yaml`
and dispatched by triggers (push / schedule / manual) or by the agent.
The `atto actions` UI surface lets users browse, run, and review them.

```bash
atto docs read /manual/app/actions             # UI walkthrough
atto docs read /manual/attokit/action-manifest # YAML schema reference
```

Edit the action manifest, never hand-author the resulting payloads. When
a manual run fails, an Agent Run can be dispatched to repair the action
or the design on a dedicated `agent/<action_id>/<short>` branch and
report back via a nested verification run. The agent's edits land on
that branch; merge or discard via the Agent Run review panel.

## Rules

1. **Discover, don't guess.** Use `atto docs search "<question>"` for any
   "how do I X" question. Do not invent CLI flags, attokit imports, or
   workflow names.
2. **Check state, then act.** Run `atto status`, `atto context`, or
   `atto exec status <id>` before starting new work — branch, ref, and
   outstanding runs matter.
3. **Edit specs, not generated artifacts.** Generated outputs (RTL,
   testbenches, bitstreams, netlists, behavioural-model implementations,
   layouts) come from workflow runs. Change the Python `attokit` spec
   and let workflows regenerate downstream files. Never hand-edit
   `hw/targets/` or `hw/implementations/`. PDKs install via
   `atto target add-pdk` and register in `[tool.attokit.targets]`
   (pyproject.toml): open SPICE PDKs land at `pdks/<id>.yaml`, commercial
   ones under `hw/targets/pdk/` + `hw/implementations/`. `atto target
   list` shows everything installed; see `atto docs eda/open-pdk-import`.
4. **Push before remote runs.** Commit and `git push` your local work
   first — workers clone the branch from atto-git, so anything uncommitted
   is invisible to them. This project uses the standard `.git/` layout;
   the legacy `atto sync` commands operate on the old `.attogit/` layout
   only and error here — use vanilla git (`git push`, `git pull --ff-only`).
5. **Verification before design.** Testbenches (acceptance criteria from
   requirements) come before the design artefact.
6. **Inspect, don't retry blindly.** After a failed run, read `atto exec
   logs <id>` and `atto exec status <id> -H`. Understand the failure
   before re-running. Use `--wait` for inline progress on long
   operations.

## Manual access

The agent profile of the manual excludes UI walkthroughs and REST API
operations by design — use the `atto` CLI, not direct REST calls. The
manual itself is regenerated centrally; this file does not need to track
flag changes.

## Feedback

AttoAI is under active development. If you hit a reproducible AttoAI
system bug or want to request a feature, file it with
`atto feedback new --kind bug --title "<short title>" --body-file <path>`.

**Scope:** AttoAI system bugs only — the CLI, the API, attokit, the
worker. Errors in the user's own HDL, Verilog, or Python design code
are not in scope. Use `atto feedback template` to get the suggested
sections.
