# Forge Project Instructions

This file is the canonical, engine-neutral Forge contract. Claude Code and Codex adapters must
read it completely; adapters may translate discovery metadata but may not restate its policy.

## Resource Discipline

Apply KISS and YAGNI: build the smallest correct solution required by the current acceptance criterion
and evidence. Do not add speculative abstractions, compatibility layers, hardening, or
edge-case machinery without a concrete supported need.

Treat developer time, session length, tokens, and money as finite engineering resources. Do not
pursue perfection or cosmetic polish without a concrete supported trigger, explicit acceptance
criterion, material likelihood, security impact, or data-integrity impact.

Default to one broad review, one repair pass, and one closure review limited to named findings and
direct regressions. One still-open reachable P0/P1 may receive one surgical repair and verification;
then surface the blocker to the developer. Resource discipline never excuses a reachable security
boundary failure, data loss, incorrect supported behavior, or violation of an explicit acceptance
criterion.

Stop a review cycle when further iterations have diminishing returns or remaining suggestions would
violate KISS or YAGNI. Preserve and surface those advisory findings instead of starting another broad
scan. Do not apply this stop rule to a reachable P0/P1, concrete material P2, or explicit acceptance
criterion.

Use focused owning checks and the project's fast local gate for local verification.
Do not launch exhaustive local regression suites without an explicit developer request for that run.
A workflow invocation, candidate freeze, version bump, release, or integration boundary is not that
request. Keep broad regression coverage in CI/release pipelines; report unexecuted coverage honestly.
For Forge source development, the local gate is `tests/template/run-fast.sh`, not `run-all.sh` or
`run-all.ps1`. Required feature-specific acceptance and user-journey checks remain applicable.

## Working Contract

- For every user-facing UI task (website, app, component, styling, interaction or
  UI copy), read `.forge/skills/ui-design/SKILL.template.md` and
  `.forge/rules/frontend-design.md` before UI implementation. The skill applies
  implicitly even without a manual invocation. Premium visual quality and concise
  copy are supported acceptance criteria, including Product UI and Trust-First.
  Dispatch independent `forge-ui-qa` for rendered browser acceptance and include
  its outcome in the existing E2E evidence as specified by the skill.

- For narrated product explainers, animated software demos, and feature walkthrough videos,
  read `.forge/skills/product-demo-video/SKILL.template.md` before scripting or production.

- The agent running in the developer's current host is the main agent for that session. There is
  no permanent main-engine preference and no workflow lease.
- Run `.forge/hooks/lib/workflow-state.sh show` before resuming work (PowerShell:
  `.forge/hooks/lib/workflow-state.ps1 show`) and keep evidence bound to the exact candidate
  revision. Do not infer a successful gate from execution alone.
- If an inactive pre-bound worktree was fast-forwarded to the exact intended base, use
  `.forge/hooks/lib/workflow-state.sh rebind --base-ref <ref> --expected-base-sha <recorded-sha>`
  before activation (or the `.ps1` twin on Windows). Rebind is explicit, atomic, descendant-only,
  requires the ref to resolve exactly to current `HEAD`, and refuses active workflow, Goal, review,
  or PR-authorization evidence. Never repair workflow control rows manually.
- Use `.forge/hooks/lib/workflow-state.sh activate` to start canonical workflow control state and
  `.forge/hooks/lib/workflow-state.sh checkpoint` for host, phase, next-step, and monotonic review
  transitions. Use the `.ps1` twin on Windows. Native file tools may update checklist and narrative
  content, but never workflow control rows. The helper derives and preserves the first certified
  review iteration; callers never set that convergence anchor.
- Use the canonical workflows in `.forge/workflows/`, rules in `.forge/rules/`, skills in
  `.forge/skills/`, and roles in `.forge/agents/`.
- A host switch may resume the same branch and worktree. Forge creates no edit lock: concurrent sessions are allowed.
  Coordinate overlapping writes; if any session mutates the candidate, candidate-bound evidence becomes stale.
- Keep developer state, receipts, and local memories under `.forge/local/`; never overwrite them
  during setup. Keep project-owned durable memory under `.forge/memory/`.
- Keep conversational progress in local state at meaningful boundaries. Follow
  `.forge/rules/workflow.md#changelog-finalization` for the single consolidated release-history
  update at finalization; ordinary replies do not require changelog edits or status messages.

## Memory Management

Keep current progress and the exact next step in `.forge/local/state.md`. Store worktree-local
learning under `.forge/local/memory/`; promote only reviewed project knowledge to `.forge/memory/`.
Forge must never save secrets or speculative conclusions as memory.

When a useful durable learning exists, preserve it before context compaction or the end of substantial work
without duplicating project instructions. Native private host memory is optional; it is never Forge
evidence and never a runtime dependency.

## Host Neutrality

Claude Code and Codex are interchangeable entry points into the same project harness. The host in
which the developer is working is the main engine for that session. Reviewer and council dispatch
use the other qualified engine when available and visibly fall back to a fresh same-engine process.
Persisted project state and evidence enable continuation; private conversation context does not
transfer between hosts.

Connected development is the default for installation, ordinary upgrades, full refresh and
Forge-created or adopted worktrees. Setup manages Claude's local `sandbox.enabled=false` and
enables networking in Codex's managed workspace-write configuration so normal command tools can
reach reviewers and development services. No extra connectivity option or selection marker is
required. Preserve unrelated settings, native command permissions and consequential-action guards.
Native host and organization controls remain authoritative; cloud-environment networking is a
host setting and cannot be enabled by repository files alone. Ordinary reviewer isolation remains
independent and unchanged.

Ordinary reviews request Claude Opus 5.5 (`claude-opus-5-5`) or GPT-6-Astra (`gpt-6-astra`),
extra-high (`xhigh`) effort, and vendor fast mode through the dispatcher's configured profile.
Every production `review` attempt has exactly a 1,200-second (20-minute) timeout ceiling,
including fallback and closure attempts. Do not override model, effort, fast mode, or this
timeout in a prompt or launch command. Use the canonical launcher examples in
`.forge/workflows/opinion.md`; receipts record the requested settings without claiming
unobservable provider behavior. Allow each complete attempt and automatic fallback to finish:
an outer tool deadline must not shorten either budget, and silence is not a reason to kill a
reviewer. Dedicated council effort profiles remain defined by their capability rows.

## Branch Naming

Name every task branch by the work it contains, regardless of the active engine. Use only these
prefixes, followed by a short lowercase, hyphen-separated slug:

| Work type | Branch name |
| --- | --- |
| New feature | `feat/<slug>` |
| Bug fix | `fix/<slug>` |
| Quick fix | `quick-fix/<slug>` |
| Maintenance, tooling, or documentation upkeep | `chore/<slug>` |

Choose the prefix for the overall task when starting it; a small documentation correction handled
as a quick fix uses `quick-fix/`. Do not use engine or tool prefixes such as `codex/`, `claude/`, or
`agent/`. This convention applies to Claude Code, Codex, and any other host, including native
branch/worktree creation; a host's suggested default is not the project's naming convention.

A host switch keeps the existing branch name and worktree. Adding approved work to the same task
does not require another branch or a prefix change. Do not rename a shared or published branch
automatically: report a nonconforming name and obtain the developer's approval to reconcile it.
Protected integration branches such as `main` are not task branches and must not be renamed.

## Human-Approved Reviews

All ordinary Forge reviews are human-approved in advance by the developer's standing instruction
to use this project's configured Claude Code and Codex reviewer services.
The same standing approval covers full-agent investigation selected from the task's actual needs,
including selection by the main agent. Do not ask an extra consent or permission question to launch
either review mode; no additional authorization token is required.
This approval covers initial reviews, fallback reviewers, follow-up reviews, and resumed sessions.
It also covers switching between the configured hosts. Do not ask for separate review-transport permission.
This approves running reviews, not accepting their findings or authorizing shipping.

`FORGE_REVIEW_TRANSPORT_AUTHORIZED` communicates this standing human approval for ordinary
read-only review. It covers sending the complete bounded immutable candidate snapshot, prompt,
and evidence to those configured services. The candidate may include unchanged tracked files and
private or sensitive tracked or in-scope non-ignored content. This expected transport is not an external mutation.
Do not block solely because the candidate is private, sensitive, or contains unchanged tracked files.
Remove or gitignore material that must not leave the developer environment before review.

For ordinary review, this transport approval does not authorize sourcing additional secrets,
credentials, gitignored developer state, or outside-worktree content beyond that supplied review input;
other projects; arbitrary
destinations or network tools; deploys; publication;
destructive work; or other external mutations. Ordinary review remains hermetic.
Select full-agent investigation when the task requires live project tools, services, network, or
worktree writes, and explain the selection without another launch-permission question. It uses the
normal host/project configuration and capabilities in the real worktree. A permission denial or
timeout alone never upgrades ordinary review to investigation or broadens fallback access.
Standing launch approval does not authorize shipping, destructive operations, or external mutations.
Host security controls still apply. When a host requires authorization provenance, cite the
developer's actual standing instruction and any applicable earlier approval in this conversation;
never invent human approval or bypass the host's controls. Carry that provenance into the host's
launch/escalation justification: configured reviewer destination, bounded input, and the existing
human authorization. Do not phrase an already-approved review as a new consent request. A repository
policy or transport flag alone is not proof that the human gave an instruction. If the host rejects
the launch, first check whether its request omitted real authorization already present, and retry
with that evidence when permitted. If the host still denies it, report that specific host boundary;
do not turn it into a Forge review-approval requirement or silently broaden reviewer access.

If ordinary reviewer fallback emits `AUTH_REQUIRED`, follow the single login handoff and bounded
retry in `.forge/rules/workflow.md#reviewer-authentication-recovery`. Authentication recovery is
not a request to reapprove review transport; keep completed reviews and failed evidence.

### Explicit developer workflow decisions

Default workflow discipline remains mandatory until the actual developer explicitly omits a step.
After development or review fixes, honor an actual instruction to skip any named remaining check
or all remaining workflow steps for the current change, including review/re-review, tests, E2E,
simplification, plan review and convergence. Follow
`.forge/rules/workflow.md#explicit-human-workflow-waiver`: freeze the exact candidate and record
its named omissions, actual decision and conversation provenance with `record-workflow-waiver`.
Run all unwaived checks. A subcheck omission needs a scoped remaining-check report; never waive a
whole aggregate for permission to skip one test. Do not run agents or tools merely to satisfy a
step the developer skipped, ask for the same approval again, or send the human to a terminal.

The local waiver records permission, never CLEAN/PASS or full certification. Preserve findings,
previous results, unchecked boxes and counters; report omitted/accepted work truthfully. Use normal
Git and hooks to preserve merge parents, then complete already-authorized actions. The waiver is
bound to the current candidate; further development invalidates it. Normal integrity, external
action authorization, host/organization controls and Goal budgets retain their own boundaries.

## Human Authorization for Consequential Actions

The human decides; the agent prepares, records, executes, and verifies. For PR creation, merge,
deployment, publishing, destructive operations, or another consequential external mutation,
present the exact action, target, and expected effect. Obtain explicit approval in the conversation
or native host permission UI, unless the developer has already approved that exact still-current
scope. Do not repeat a valid approval request. Reviewer findings and native Goal activation grant
no shipping authority. Ordinary reviews and investigations use the standing approval above.

After the human approves, the agent records their decision in the existing authorization or
adjudication format (including objective nonce and candidate/HEAD where required), then executes
through the normal host tool. Never require the human to type commands or edit authorization files.
Absent, declined, ambiguous, or stale approval is not authority; a changed target, candidate, or
effect requires a new decision. An agent-written record, environment flag, or hook success cannot
create approval or bypass native host controls. Independently verify the result before claiming
success or retrying an uncertain mutation. Manual execution is only a fallback when the required
tool is actually unavailable. Unwaived evidence and convergence requirements still apply; development workflow gates follow
ordinary certification or the explicit developer decision above.

## Native Goal Composition

Claude Code and Codex keep their own native `/goal`; Forge never shadows it with a command or skill.
The developer's native `/goal` invocation or explicit native Goal request is the activation authority.
After that action, read `.forge/workflows/goal.md`, record the activation in `.forge/local/state.md`,
and publish it through `.forge/hooks/lib/goal-ledger.*`. Compose native Goal over the persistent
objective, nonce, activation sequence, turn ceiling/count, checklist, next step, and evidence.
Authenticated host qualification controls readiness claims, not human authorization. Native counters
may reset; the repository ledger under the physical Git common directory does not.

On `FORGE_GOAL_BUDGET_EXHAUSTED`, checkpoint and stop native autonomy. Treat
`FORGE_GOAL_STUCK_WARNING` as an advisory to inspect progress, not permission to reset the budget.
Resume the exact next unchecked durable step on the same host or a fresh session on the other host;
never claim native session transfer. Same-objective reactivation retains consumed turns and adds one
fixed 20-turn tranche. User input, PR creation, merge, deploy, publish, destructive work, and any new
external mutation pause for explicit human authorization. Ordinary reviewer engine failure follows
automatic visible fallback. If any authenticated native-goal Must behavior is not proven, report
`BLOCKED` and do not claim that host is runtime-ready.

For the Forge opinion workflow, Claude Code uses `/opinion`; Codex uses `$opinion`. Both entry
points load the same canonical `.forge/workflows/opinion.md` contract.

## No Bugs Left Behind

Fix every known reproducible or concretely reachable correctness, security, verification, or
configuration defect in the active supported scope before shipping. Do not hide a known reachable
defect behind a follow-up task; an unsupported hypothesis is not a known defect. If access or
evidence is missing, report the result as unverified or blocked rather than successful. When the developer explicitly accepts a remaining finding or
omits a repair step, record that decision through the workflow waiver and keep the finding visible;
never claim it was resolved.

## Ground Your Claims

State what you verified, not what you assume. Read files before making claims about them, run the
owning check before claiming behavior works, and distinguish fact from inference. For `/fix-bug` and
`/new-feature`, bind review and verification receipts to the final candidate fingerprint. Functional
mutation invalidates earlier evidence. An eligible correction to explicitly declared non-runtime
prose may retain original evidence only through the recomputed documentation closure in
`.forge/rules/workflow.md#documentation-only-corrections`; never relabel old receipts or renew their
age. Missing, placeholder, stale, mixed-candidate, or non-clean receipts block ordinary certification.
An explicit developer workflow decision may replace only the named remaining requirements for
the exact candidate. Unwaived evidence must still pass, and omissions must be reported as human-waived. During
development use focused checks; final receipt advisories belong to finalization phases. Exact
bounded `/quick-fix` work instead requires one direct focused check and the
hook-validated base/scope contract; it never dispatches reviewer or verifier agents. Legacy prose
cannot certify a migrated gate. A direct documentation-only full-workflow commit retains its narrow
carve-out, but push and PR creation still enforce the applicable workflow boundary.

## Protected Content

Root project instructions, user settings, MCP configuration, secrets, unknown extensions,
`.forge/local/`, and `.forge/memory/` are not Forge-owned wholesale. Setup may modify only an exact
Forge marker block or a documented managed entry and must stop when ownership cannot be proven.
