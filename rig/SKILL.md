---
name: icm-kit-rig
description: "Audit, init and sanitize ICM workspaces with a real rule model - audit checks a workspace against the ICM failure modes (W1-W7, F1-F9), init scaffolds an audit-green workspace, and sanitize projects a private workspace into a shareable form with fail-closed secret handling. Use when asked to 'audit this ICM workspace', 'init an ICM workspace', 'sanitize this workspace for sharing', or 'what ICM rules is this breaking'. RIG layer over usebessemer/icm-kit."
---

# icm-kit (RIG layer over usebessemer/icm-kit)

Three commands sharing a single rule model, backed by a formal `SPEC.md` (v1.5).

| Command | What it does |
|---------|--------------|
| `audit` | Check an existing workspace against the rule model and report violations of the ICM failure modes |
| `init` | Scaffold a new ICM-compliant workspace that audits green. `--role <name>` scaffolds a minimal L1 role workspace; `--class devlead` scaffolds a delegating-lead binder |
| `sanitize` | Project a private workspace into a shareable form. `--mode support` makes a whole-workspace remote-support bundle; `--mode extract --include <paths...>` makes a scoped capability harvest |

Upstream's code and spec are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/icm-kit` (fork of `usebessemer/icm-kit`, MIT)
- Upstream pinned: `c0833dd`
- Upstream spec: `SPEC.md` — the formal model (v1.5), the §2.5 file classifier, the W1-W7
  and F1-F9 rule set, the §7 generation contract, the §8 projection/sanitize contract

## Why this one matters

It is the only ICM tool on this estate that **has a rule model and a checker**. The
momentrix kit checks a workspace against its own conventions; icm-kit checks against a
published formal spec with named rules and failure modes, and can also **init a
workspace that audits green by construction**.

## The leak-check invariant

Upstream is unusually explicit here, and it is worth keeping verbatim in your head:

> The leak-check is a required stage, not an option.

`sanitize` mechanizes the redaction **rules**; it does not verify the **outcome**. For any
public-destined output, **an independent adversarial leak-check is a required pipeline
stage.** The tool redacts the homes where private instance concentrates and emits
`pass_through` targets (a skill's `SKILL.md`, a shared reference) verbatim; it does not
scan those for arbitrary names.

The precedent is on record: a self-run sanitization pass on public material missed a
live email address, a raw internal spec, and real customer names, all caught by
independent eyes before the push.

**The invariant: the machine pass feeds the adversarial pass; it never substitutes for
it.**

This is the same discipline RIG already holds — a single-tool validator is never the
verdict.

## When to reach for it

- A workspace exists and you want it checked against a formal rule model.
- You need a new workspace that is green by construction.
- A private workspace needs to become shareable, and the redaction must fail closed on
  anything it cannot home.

## When not to

- You need to **build** a multi-stage workspace from a workflow description. That is
  `/icm-workspace-builder-rig` or `/icm-skills-rig`.
- You need a **non-destructive retrofit with rollback**. That is `/icm-retrofit`.
- The workspace does not exist yet and you do not want the init template's opinions.

## RIG gates (binding)

- **Gate-D.** Auditing and init are internal. `sanitize` produces a bundle that may be
  **published** — that is outward and stays `DRAFT_ONLY_AWAITING_MIKE` with
  `send_executed=false` until Mike approves the exact bundle. Source:
  `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in the repo or in any published bundle.** The tool fails closed; you must
  not weaken that. Keychain names only. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** The audit output is the proof. Read it back through a
  different path than the one that produced it. Source: `~/.aside/u/0/AGENTS.md`,
  "Done is proven by output/path/read-back".

## RIG traps

- **`sanitize` is not a leak-check.** Upstream says it plainly. A `pass_through` file is
  emitted verbatim and is **not** scanned for names, emails or specs. Always run an
  independent adversarial pass on any public-destined output.
- **`audit` findings are not all equal.** W-rules and F-rules are named; read which
  category a finding falls in before reacting.
- **`init --role` and `--class` are mutually exclusive.** Passing both is an error, not
  a merge.
- **`init --class devlead` emits exactly two files** under `workspaces/<class>/` and
  nothing else. It never mutates `registry.md`; adding the registry row is a documented
  one-line operator action.
- **The upstream spec is v1.5.** Rules and thresholds are calibration targets, not
  scripture. A finding is a signal to look, not a verdict to obey blindly.

## Files

| Path | What it is |
|------|------------|
| `SPEC.md` | The formal model: well-formedness rules, failure modes, stage-contract requirements, the generation contract (§7), the projection/sanitize contract (§8) |
| `src/audit.ts` | The audit command |
| `src/init*` | The init command, including `--role` and `--class devlead` |
| `src/sanitize*` | The sanitize command, `support` and `extract` modes |
| `src/classify.ts` | The §2.5 file classifier |
| `src/templates/` | The byte tree of the audit-green golden template |
| `rig/SKILL.md` | This layer |

## Terms

- **Rule model** — the W1-W7 well-formedness and F1-F9 failure-mode set.
- **Audit green** — a workspace with zero findings against the rule model.
- **Golden template** — the `src/templates/` byte tree `init` emits.
- **Delegating-lead binder** — the `(Lead, Standing)` L1 workspace `init --class devlead`
  stamps, with routing depth 2.
- **`pass_through`** — a file `sanitize` emits verbatim instead of redacting.
- **Projection** — `sanitize`'s transformation of a private workspace into a shareable
  form.
- **Fail closed** — refuse on anything the tool cannot home, rather than guessing.

## Limits

- `audit` reports violations. It does not repair them.
- `sanitize` applies rules, not judgement. The adversarial pass after it is not optional.
- The rule set is calibrated against a real production workspace, and upstream lists
  F1/F5 threshold calibration as still-open work.
- `init` generates a workspace that is green against **this** spec. Green against
  another tool's rules is a different question.
- This layer documents and installs the tool. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `README.md` — the three commands, the leak-check invariant and its recorded
  precedent, the delegating-lead binder, the v1.5 status and roadmap
- `SPEC.md` — the formal model (§2.5 classifier, W1-W7/F1-F9, §7 generation contract,
  §8 projection/sanitize contract)
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- The "no fake clean" doctrine this mirrors | `~/.aside/u/0/doctrine/no-fake-clean.md`
- Fork provenance | <https://github.com/mrodgersjs-web/icm-kit> at `c0833dd`; upstream
  <https://github.com/usebessemer/icm-kit> at `c0833dd`; both MIT
