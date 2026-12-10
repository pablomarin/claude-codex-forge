# Changelog

All notable changes to claude-codex-forge.

## 6.6.0 — 2026-12-09

### Add the product demo video skill

The shared skill and its two guides cover narration, capture of real product evidence,
phrase-level motion, captions, sound, and final export checks for product demos and walkthroughs.
Forge installs skill adapters in Claude Code and Codex with the same discovery
description and checks ownership before replacing an existing skill file.

## 6.5.4 — 2026-10-30

### Keep conversational replies quiet and finalize release history once

Remove unchanged-checkpoint continuation and the changed-file changelog threshold from the
Claude/Codex Stop hooks in Bash and PowerShell. Ordinary questions, feedback pauses and small
editing turns can finish without another forced reply, root changelog demand or GitHub PR lookup.
Preserve canonical state validation, active Goal accounting and budgets, finalization evidence
advisories, and independent shipping checks.

Consolidate one changelog entry per completed change set after implementation and simplification,
before final candidate freeze and merge. Correct the canonical workflows and installed state
template, including obsolete per-task instructions retained in older local state. Keep progress
notes local and respect each project's chosen release history.

Stop installers from creating an extra root customer changelog. Preserve existing root and nested
histories on install, upgrade and full refresh. Add mirrored regression coverage for repeated
Stops and customer-history ownership, register the Bash installer suite in CI, and update native
PowerShell suite discovery expectations. Existing customer histories are not deleted or combined.

## 6.5.3 — 2026-10-29

### Detect native session and task worktree mismatches early

Add a stateless worktree probe through the existing Claude and Codex workflow gates.
Its intentional diagnostic denial identifies the native event checkout; a separate
process check identifies the tool checkout. Require both before task activation or
resume and before shipping. Missing native observation remains UNVERIFIED. Recover
through supported attachment or a session at the existing worktree while preserving
still-valid evidence and approval. Keep hook registrations, trust and shipping
authority unchanged.

Match physical roots with shell-safe encoded paths and strict single-command parsing,
including Bash commands judged by Windows PowerShell hooks. Report event-root branch
and Git common directory at SessionStart. Replace unconditional tool-directory
continuation guidance; add Bash/PowerShell, mixed-shell and startup regressions.
Preserve source-mode development without pretending unregistered hooks were observed.
Read UTF-8 host input, including native pipe BOMs, directly from stdin bytes on
PowerShell without changing the host console code page, use native filesystem paths
for UNC startup context, and make unexpected probe-helper failures block safely.
Preserve Unicode event values across native PowerShell pipes with ASCII JSON escapes.
The probe detects the mismatch when run; it does not infer arbitrary command targets
or close the existing routing gap if the required workflow step is skipped.

## 6.5.2 — 2026-10-27

### Keep developer authority over remaining workflow steps

Keep Forge's strict defaults while honoring an explicit developer decision to skip
any named remaining step or all remaining steps for a completed change, including
after review fixes. Add a candidate-bound workflow waiver for review, app checks,
E2E, simplification, plan review, convergence and Stop changelog/continuation gates.
Individual app/E2E subchecks use scoped reports for the checks that actually ran;
unwaived evidence still needs to pass. Preserve prior findings, reports, unchecked
boxes and counters. Skipped work never becomes a fabricated PASS or full certification.

The agent records the actual instruction and provenance, commits normally with
ordered merge parents intact, and executes already-authorized actions without a
manual human terminal handoff. Support renewal at the exact existing committed
HEAD; reject later edits/children and stale scope. Keep configuration/candidate
integrity, repository hooks, separate external-action authority, native controls
and Goal budgets intact. Stop and Goal evidence distinguish human-waived work.
Retain the original review-only waiver for compatibility. Add Bash/PowerShell and
installed CLI regression coverage for explicit E2E, individual and all-step skips.
Close PowerShell report readers deterministically so reports can be replaced
immediately; preserve Unicode commands in native Windows test transport.

## 6.5.1 — 2026-10-24

### Retrieve selected 21st.dev component source

Require the UI design skill to retrieve and inspect selected compatible component
source using available free copies before implementation. Offer one sign-in
handoff when authentication limits discovery or code access, resume retrieval
after login, and continue independent work while waiting. Shortlist before
spending the shared daily allowance and verify actual access/quota responses.
Record source reuse, rejected source and visual-only references distinctly;
retain honest fallback for unavailable access, exhausted copies or incompatible
components. Keep independent browser UI QA focused on rendered acceptance.
Add focused acquisition-policy contracts; update the release badge.

## 6.5.0 — 2026-10-23

### Premium UI design and independent browser acceptance

Require a documented visual direction and premium quality for websites, product
apps and Trust-First interfaces. Restore 21st.dev-first discovery for new or
substantially redesigned components, with source attribution, compatible reuse
and honest offline/access fallback. Add concise UI copy, progressive disclosure,
layered color/background systems, readable transparency and purposeful motion.
Revise the polish checklist to evaluate real rendered states without arbitrary
font bans or decorative-effect quotas.
Align industry/type references with that shared bar, remove unverified palette
contrast certificates, and correct the large-text contrast threshold. Trust
guidance now requires verified claims and concise, masked decision summaries.

Preserve semantic UI skill discovery in generated Claude and Codex adapters.
Install the namespaced `forge-ui-qa` browser role while preserving project-owned
`ui-qa` roles. New-feature and fix-bug workflows require independent preliminary
and final-candidate visual acceptance. The existing E2E report includes the
unchanged UI audit: failed acceptance prevents PASS; missing, blocked or stale
required evidence yields PARTIAL. Both visual quality and usability must score
at least 4/5 with screenshot evidence and no unmet concrete acceptance criteria.
Require explicit premium-brief fidelity across affected screens and states;
a polished conventional screen's craft score cannot waive that direction.
This adds workflow acceptance through existing E2E evidence, not automated
aesthetic judgment by shipping hooks.

Add Bash/PowerShell installation and workflow contracts for discovery, QA role
capabilities, project-role preservation and repeat upgrades. Align the owning
layout contract with the existing literal-path PowerShell suite discovery.

## 6.4.13 — 2026-10-22

### Connected development is the normal behavior

Remove the optional connectivity setup flag. Fresh installation, ordinary upgrades, full refresh
and worktree creation/adoption now configure connected development automatically. Claude uses
native main-shell access through local `sandbox.enabled=false`; Codex's managed workspace-write
block enables networking. Existing strict local values are migrated while unrelated settings,
permissions and workflow state are preserved. Worktrees no longer depend on a selection marker
or copy primary local secrets. Full-refresh preview and rollback include the local settings
change and preserve existing project ignore rules. Native host, organization and cloud network
controls remain authoritative; isolated reviewer configuration is unchanged.
Older-base worktrees refresh the exact managed Codex network entry while retaining outside TOML
bytes. PowerShell preserves shared sandbox policy and reads Git metadata as UTF-8; aliased roots
still refuse tracked local settings. Windows live and backup local settings retain their access rules.

## 6.4.12 — 2026-10-22

### Connected local Claude development

Fresh Claude project templates defer main-shell sandbox policy to the native host, developer and
organization. The explicit `--connected-development` / `-ConnectedDevelopment` setup option
configures local main-shell access for trusted projects and their selected worktrees, preserving
other local settings, command permissions and workflow state. Ordinary upgrades preserve existing
sandbox choices instead of inferring ownership from boolean values. Independent reviewers retain
their isolated configuration. Docker, database drivers and Desktop environment differences are
documented separately from HTTP network-domain permissions.

### Development feedback and documentation evidence

Stop emits final-receipt advisories only during finalization phases, retaining state, Goal,
continuation and shipping enforcement. Eligible non-runtime prose corrections after complete
certification can use a machine-checked documentation closure rather than rerunning code reviews,
app verification and E2E. An unchanged tracked scope declares exact prose paths; original receipts,
reports and timestamps remain unchanged. The shared validator recomputes the exact tree delta and
protected release metadata, rejecting mixed functional changes or stale/tampered evidence. This
bounded path supports the same parent or the original candidate's proven exact Forge promotion;
it does not infer arbitrary dependencies or upstream merge/rebase equivalence.

The new closure contracts run in the local fast gate and native Windows suite discovery. Portable
PowerShell and fixture evidence do not qualify authenticated Desktop sessions or native Windows.

## 6.4.11 — 2026-10-08

### Preserve MCP choices and reusable ADR scaffold

Unix and PowerShell Codex configuration refreshes now reuse existing Context7 and Playwright
registrations under their standard or known Forge-prefixed names, preserving outside settings.
Safe customized MCP translations replace the corresponding fallback too. Upgrades remove
redundant defaults only from the Forge-owned block; fresh configurations retain the defaults.

Full refresh preserves the reusable project ADR template even when its bytes still match a
released seed, while continuing to retire exact Forge-internal numbered ADRs. Upgrade guidance
clarifies these ownership boundaries and distinguishes local Node requirements from hosted HTTP.

## 6.4.10 — 2026-10-07

### Standalone Forge defaults and clearer engineering practices

Fresh Unix and Windows settings no longer enable frontend-design automatically; both
installer banners describe Forge's canonical capabilities. Existing developer plugin
choices remain preserved. Current workflow, setup and troubleshooting guidance identifies
Forge v6's own planning, TDD, debugging, review and UI-design owners, and explains retained
plugin overlap and the routine-upgrade/full-refresh diagnostic boundary.

Canonical testing, debugging, producer and reviewer instructions now clarify meaningful
RED failures, independently derived expectations, safe boundary tracing, bounded readiness
waits and compact task evidence reports. Distinct final reviews, candidate-bound gates,
focused local suites and human authority remain in force. Prompt wording and deterministic
contracts alone do not certify authenticated host behavior.

### Earlier PowerShell feedback and isolated native CI

The local fast gate now includes focused real PowerShell transport/reproduction controls and
portable runner/aggregate contracts. Native Windows CI discovers every suite and runs isolated
jobs with six-way bounded parallelism; the existing aggregate requires all suites to succeed on
the same clean candidate before attestation. Unique always-uploaded artifacts preserve per-suite
results and safe reproduction failure timings/receipt fields. Existing native timeout budgets
and assertions remain unchanged. Portable PS7 checks do not certify Windows 5.1, and the earlier
native reproduction failure remains unverified until a fresh native run establishes its cause.

## 6.4.9 — 2026-10-06

### Current-session worktree shipping guidance

Canonical workflows now continue task work, reviews, verification, approval recording and normal
receipt-validating promotion in the current session by default. The installed workflow rules own
one direct-shipping preflight procedure: verify the physical task root, active state and Git common
directory, then run the existing gate for the exact command with matching process and input cwd.
Revalidate the candidate, HEAD and approval before execution. Native hooks, human authorization and
real denials remain in force; local preflight grants no authority and changes no native event routing.
The parallel-session guide and hook reference link the same procedure. This is a documentation and
contract-test repair; hook/runtime behavior is unchanged.

## 6.4.8 — 2026-10-06

### Automatic worktree installation and simpler setup instructions

Automatic worktree discovery requires Git 2.36+ for its NUL-delimited worktree list. The
checkout-only option retains the previous Git 2.23+ requirement.

Portable PowerShell candidate discovery now normalizes path separators before pruning private
runtime directories, preventing parallel council cleanup from interrupting snapshot enumeration.

Windows qualification CI has a bounded 90-minute diagnostic allowance. Its runner reports each
suite's start, finish, exit status and elapsed time. A bounded test-only control captures worktree
setup stdout and stderr in separate retained files, echoes their decoded contents, preserves scalar
exit status, and fails the owning suite on a five-minute child timeout with scoped process evidence.
Every original suite and assertion remains required. This control does not change installed runtime
behavior or establish native Windows completion, which still requires a successful fresh CI run.

Bash and PowerShell setup include all discovered Git worktrees by default, with the primary
checkout processed first. Existing per-checkout installers retain their original options and
ownership/state checks. Automatic multi-worktree writes reuse the read-only migration planner;
blocked or unavailable checkouts are reported and make the overall command fail without claiming
a rollback across successful checkouts. `--this-checkout-only` / `-ThisCheckoutOnly` limits setup,
upgrade or preview to one checkout. Python 3 is required for multi-worktree ownership preflight.
Branches, project configuration and local workflow state remain checkout-owned.

The shared Python refresh planner explicitly decodes Git canonical-root output as UTF-8,
preserving Unicode checkout identity under non-UTF-8 subprocess defaults. Controlled local
regression coverage verifies valid and rejected roots; native Windows qualification remains pending.


README and Getting Started now lead with short, self-contained Claude Code/Codex install and
upgrade prompts. Users start in their target project; the agent obtains or reuses the official
Forge clone and runs the existing deterministic installer. Manual commands remain available.
The agent-assisted guide separates user prompts from the detailed agent procedure, reuses existing
approval, and makes checkout scope explicit. Worktree and multi-repository examples require
per-checkout updates and results while preserving active work, project configuration, and state.
Runtime workflow and Goal behavior are unchanged.

## 6.4.7 — 2026-10-06

### Quiet Goal evidence outside Goal sessions

Stop hooks no longer print `FORGE_GOAL_EVIDENCE` markers and JSON when the canonical Goal nonce
is missing, empty, or the template placeholder. Both registered and inline evidence builders retain
fingerprint updates, state validation, workflow reminders, changelog enforcement, and shipping gates.
Active Goal sessions retain their evidence output and accounting. Explicit `--diagnostic` (Bash)
or `-Diagnostic` (PowerShell) preserves manual inspection without activating Goal.
Both builders read the first nonce row case-insensitively, matching existing Goal accounting.
Regression coverage exercises Claude and Codex as main hosts in Bash and PowerShell, including
linked-worktree event routing. Hook context still depends on the host-supplied event cwd.

## 6.4.6 — 2026-10-06

### Completed workflow hooks and symmetric main-engine verification

Completed workflows no longer emit stale final-receipt advisories or force an extra checkpoint
response on Stop. Previously a historical completed quick-fix in the chat's primary checkout could
interrupt a new feature running in a linked worktree. Bash and PowerShell share the repair; active
workflow reminders, state validation, native Goal accounting, changelog and shipping gates remain.
Hook routing continues to use the event cwd and does not infer an omitted tool workdir.
The PowerShell active-checkpoint path now uses its built-in SHA-256 command instead of an undefined
helper and normalizes CRLF state before reading workflow reminders. PowerShell checkpoint and
Goal sidechannel writes use absolute event-worktree paths after changing provider location.
Codex Windows hook registrations explicitly preserve the router's exit code. PowerShell's
`-Command` wrapper previously converted a hook's exit 2 to exit 1, affecting continuation and
blocking semantics. Regression coverage invokes the registered command itself.
PowerShell candidate capture also preserves an absolute Git common-directory path, allowing
independent review and opinion from linked worktrees on each main engine.
Quick-fix activation waits for Git identity commands to complete before reading their exit status;
early first-output selection could leave a stale status and reject a valid activation. Native
Windows CI fixture coverage preserves canonical Claude model/provider identity and failure logs.

Focused installed-hook regression coverage exercises Claude and Codex main hosts, repeated
completed Stops, active controls and linked-worktree routing. Deterministic dual-engine E2E and
council acceptance now exercise both main-host directions, other-engine review/opinion routing,
visible same-engine fallback, and independent council sessions. Contributor policy requires both
main-host configurations for shared behavior and distinguishes fixtures from authenticated native
host qualification. PowerShell runtime verification remains CI-owned when unavailable locally.
The existing Goal-hook dependency control now stubs GitHub CLI to avoid live probes and CLI-created
user state when `gh` is installed.

## 6.4.5 — 2026-10-05

### Canonical PR authorization parsing

The example Goal nonce no longer activates PR authorization checks. The PR guard and evidence
parser now read only `## PR authorization`, using the last checked line and preserving nonce/HEAD
validation. Checklist and narrative summaries cannot authorize or invalidate publication. PowerShell
evidence reads UTF-8 state explicitly, including files without a BOM. Focused real-hook tests cover
both runtimes, stale approvals, duplicates, and LF/CRLF state.

Worktree guidance now explains Codex's session `cwd` limitation: selecting an `exec_command`
workdir does not establish the shipping hook's workspace. This Forge repair does not restore
directory information omitted by the host; shipping must use a session bound to the task worktree.

## 6.4.4 — 2026-10-04

### Finished worktrees reliably fold their status into main state

`/finish-branch` now carries every finished worktree's narrative into the primary
`.forge/local/state.md`, including parallel worktrees. Previously the second of two parallel
worktrees, any worktree finished after a quick fix or hand edit on main, and any retried fold
stopped with `FOLD_DIVERGED`; cleanup could then delete the ignored worktree state, losing its
status. The fold keeps the exact replace when main is unchanged since seed (`mode=replace`), and
otherwise applies a deterministic three-way merge against the seed snapshot (`mode=merge`): lines
the worktree added or removed since seed are applied and every other line on main is kept.
Each fold becomes the base for the next, so rerunning after a worktree edit applies only that edit
and an unedited rerun changes nothing. `FOLD_DIVERGED` is retired.

The fold now stops with `FOLD_SAFE_STOP` while the worktree `### Now` still lists work, instead of
silently dropping it. `/finish-branch` records the finished work under `### Done` first, confirms it
reached main, and removes the worktree only after `FOLD_OK`. A fold no longer deletes a
primary-only `##` section placed after `## Blockers`. The PowerShell helper now matches narrative
headings case-sensitively and preserves the same surrounding blank lines as Bash, so both hosts
accept the same state and write byte-identical results. ADR 0011 amends ADR 0008.

## 6.4.3 — 2026-10-03

### Human decisions, agent execution

Approved merges and other consequential actions can be executed by the main agent through normal
host controls. Forge no longer demands that the developer run a terminal command or edit PR and
convergence-breaker authorization records. The human still decides; the agent records the actual
decision, executes the exact approved action, and verifies the result. Native Claude ask rules cover
the common command families previously denied outright. Unattended investigators hand consequential
actions back to the main session; ordinary review isolation remains unchanged.

Plan/code reviews, investigations, retries, fallback, and resumed reviews retain standing launch
approval for configured Claude Code/Codex services, including bounded private review inputs. Launch
requests carry existing human authorization provenance instead of asking again. Native host denials
still apply; repository policy cannot override them. Pending action helpers now describe approval
followed by agent execution, while retaining legacy audit compatibility and unverified report status.

## 6.4.2 — 2026-10-03

### Exact reviewer execution settings

Ordinary Claude reviews now request Opus 5.5 with extra-high (`xhigh`) effort, matching the
configured GPT-6-Astra extra-high Codex reviewer. Both retain vendor fast mode. The Bash and
PowerShell dispatchers reject production review timeout overrides: each attempt, including
fallback and closure, receives exactly 1,200 seconds (20 minutes). Investigation budgets and
short deterministic test budgets remain configurable.

Invocation receipts and configuration hashes now bind the requested timeout and fast mode.
The shared instructions prohibit shortening outer deadlines or killing silent reviewers, and
the opinion workflow provides complete launcher examples for both hosts using the persisted
immutable workflow base.

Standing human approval now consistently covers ordinary reviews and full-agent investigations,
including mode selection by the main agent from task needs, without an extra Forge consent
question or launch token. Investigation is correctly described as a fresh agent in the real
worktree with normal project/host capabilities. Permission denials or timeouts never upgrade
ordinary review or broaden fallback access; host security and destructive/external mutation
boundaries remain. Native adapter disclosures and current permission/qualification guidance
match this contract, with behavioral permission-failure and timeout coverage on both dispatch twins.
Native regression fixtures initialize temporary storage before capturing the first child process output.

## 6.4.1 — 2026-10-03

### Safe transitional-state and version-ledger upgrades

Routine V6 upgrades now migrate only the exact inactive pre-Identity transitional state shape into
the current `Identity`/`Receipts` schema. The migration preserves the developer narrative and
`### Now`, invalidates old control evidence by rebuilding from the current template, writes an exact
content-addressed local backup, and leaves active, custom, or ambiguous state byte-identical with an
actionable compatibility diagnostic. Full-refresh staging retains its existing transaction owner.

The Bash and Windows PowerShell materializers now hash the intended release bytes for
`.forge/version`, publish the installed-file ledger atomically, and replace the version stamp last.
The first successful upgrade therefore records the final version digest without needing a second
setup run.

## 6.4.0 — 2026-10-02

### Lean quick-fix workflow and release policy

**Quick fixes now stay deliberately small.** An exact `/quick-fix <slug>` starts only from a clean
worktree at its resolved base, permits at most three implementation paths, and uses one focused
check run directly by the main agent. It dispatches no `code-spec`, `code-quality`, `verify-app`, or
`verify-e2e` role and creates no final candidate receipt set. Ship-hook twins preserve configuration
and Goal authorization checks, then revalidate the single recorded ancestral base and complete path
scope; malformed commands, invalid bases, or scope overflow fall through to full fail-closed receipt
enforcement. Stop evidence applies the same base and scope proof before reporting
`quick_fix_direct:true`. Feature and bug-fix certification is unchanged.
Quick-fix activation additionally requires the exact `quick-fix/<slug>` branch and a distinct named
base branch, preventing existing branch commits from being reclassified. Scope proof now fails closed
and unions committed, staged, and unstaged `--no-renames` paths so index or worktree state cannot hide
an implementation path. PowerShell deduplication is case-sensitive, so case-only rename endpoints
cannot collapse the scope count.
PowerShell managed-config validation also recognizes the argument-bearing Codex host-context hook,
preserving fail-closed parity with Bash on a valid Windows materialization.
The PowerShell full-refresh regression fixture now compares the live project through Git's canonical
worktree path, normalized through PowerShell, so macOS `/var` aliases and Windows path separators do
not create false failures.

**Review cycles stop at diminishing returns.** Remaining speculative findings or proposals that
conflict with KISS or YAGNI are preserved and surfaced instead of triggering another broad review;
reachable material correctness, safety, and acceptance-criterion failures remain blocking.

**Every merged Forge change set publishes exact SemVer.** Source, materializer, refresh, and runtime
boundaries now require `MAJOR.MINOR.PATCH`, while upgrade readers retain compatibility with legacy
V6 stamps `6` and `6.MINOR`. The new source-repository context requires one version bump per merged
change set, complete changelog coverage, and README history only for material releases. Bash and
Windows PowerShell 5.1 implementations remain paired.

### Runtime verifier execution fix

**The documented Unix discovery command is directly executable from the Forge checkout.**
`scripts/verify-runtime.sh` now carries the executable bit expected by the README and setup guides.
The installed `.forge/bin/verify-runtime` behavior is unchanged.

### Inactive-worktree recovery

**Inactive fast-forwarded worktrees have a bounded recovery path.** `workflow-state rebind` can
atomically advance only the recorded base SHA when the workflow is inactive, the recorded base is
the caller-supplied expected SHA and an ancestor of current `HEAD`, and the requested base ref
resolves exactly to that `HEAD`. It refuses active workflow, Goal, review, council, or PR-authority
evidence and preserves application changes. Bash and PowerShell implementations remain paired.
Setup diagnostics now report this mismatch as `NORMAL_PROJECT_WORKFLOWS: BLOCKED` with the rebind
action instead of incorrectly claiming readiness; activation failures provide the same remediation.

### Council improvement

**Council dispatch runs in three waves.** The five initial advice turns now run concurrently, then
the five exact-session anonymous peer reviews run concurrently, followed by the chairman. Bash
and PowerShell retain fixed A–E bundle order and collect all workers before whole-topology
fallback; simultaneous main and other-engine failures block rather than hiding a main failure.
Shared session directories are established before dispatch, and each seat captures its own
dispatcher log. PowerShell uses native named parameters for the advisor and chairman dispatcher.
Bundle boundaries remain distinct even when an engine response has no final newline, preserving
peer self-exclusion and the chairman's complete ordered inputs.
The council still uses six sessions and eleven turns; parallelism reduces wall time, not token cost.
Failed attempts now close their own advisor sessions and delete their private stores only after
all workers drain, including failed new turns that never publish a session id. Exact ownership
bindings protect unrelated sessions; abandoned metadata and failed dispatch diagnostics remain
available without being treated as a successful council receipt.
Advisor repository snapshots are created inside their owned session store, so successful peer
completion and failed-attempt cleanup reclaim the complete private candidate as well as session data.

### Verification policy

**Exhaustive local regression is opt-in.** Local development uses focused owning checks and the
project's fast gate. The full regression runners remain available for CI/release coverage, but
agents may launch them locally only when the developer explicitly requests that run. Workflow
activation, candidate freeze, version bumps, and integration boundaries do not supply that consent.
Feature-specific acceptance checks remain required; unexecuted coverage must be reported honestly.

### Review authorization

**Ordinary reviews are human-preapproved.** Standing developer approval covers bounded read-only
reviews through the project's configured Claude Code/Codex services, including fallback,
follow-ups, resumed sessions, and configured-host switches. Forge no longer adds a separate review
consent question. Approval permits running reviews, not accepting findings or shipping; unrelated
data, investigation, external mutations, and host security controls retain their existing boundaries.
Live Desktop approval behavior remains separately unqualified.

### Reviewer model pins

**Reviews and council use explicit current model pins.** Claude Code requests
`claude-opus-5-5`; Codex requests `gpt-6-astra`. The certifying, council-advisor,
and council-chair profiles retain their existing effort and fast-service settings.
Claude's model profiles declare the documented Claude Code 2.1.280 minimum for
Opus 5.5. Codex model profiles declare Forge's 0.156.1 supported baseline, rather than
claiming an undocumented vendor minimum. The README lists both CLI baselines and
version-check/update commands. Captured historical identities remain historical; deterministic model
fixtures do not establish authenticated access to either new model.

## 6.3 — 2026-09-28

### Released 6.3 changes

**Forge is complete per repository.** Fresh installation and routine upgrade no longer require or
create a machine-wide harness. Every installed project receives the complete shared policy,
workflows, rules, agents, hooks, memory, and native Goal composition contract. `AGENTS.md` is the
canonical project adapter, while `CLAUDE.md` is the one-line `@AGENTS.md` compatibility bridge.
The exact `6.3` release is committed in `.forge/version`, so projects upgrade independently.

**Native Goal accounting is repository-local and worktree-shared.** A native Goal request grants a
20-turn autonomous tranche recorded under the repository's Git common directory. Duplicate turn
identities are idempotent, checkpoints preserve continuity, and exhaustion stops honestly.
PR creation, push, merge, deployment, and other external mutations still require their separate
explicit authorizations. Deterministic and native qualification no longer depend on machine-global
authorization or capture directories.

**Legacy machine-wide Forge can be retired safely.** The new Bash and PowerShell retirement modes
preview exact `REMOVE`, `PRESERVE`, `BLOCKED`, and `ABSENT` classifications, bind the result to a
SHA-256 digest, and apply only when the confirmed inventory is unchanged. Personal, modified,
unknown, linked, or structurally unsafe content is preserved or blocks instead of being guessed.

**Host-native worktrees retain Forge branch names without weakening the sandbox.** Current Claude
Desktop protects tracked `.claude/**` files from an agent-created checkout, while its native
worktree option materializes them before the agent starts. The lifecycle helper now adopts that
clean exact-base checkout, moves only Git refs without writing shared `.git/config`, seeds local
state, and activates on `feat/<slug>` or `fix/<slug>`. Dirty, protected, shared, published,
wrong-base, or already-active worktrees stop safely. Bash and PowerShell contracts cover creation,
adoption, branch normalization, config immutability, seeding, and rejection of dirty work; a fresh
Claude Desktop natural-language run proved one-pass adoption and activation before application code.

**Closeout checks fail closed on real repository boundaries.** Activation preserves the immutable
base bound during native-worktree adoption even if the named base ref moves before the workflow
starts. Setup refuses nested repository directories, an existing JSON/TOML configuration cannot be
partially installed without Python, and automated native Goal qualification no longer treats a
zero-exit host process as proof of interactive Goal behavior. Exact candidate-bound operator
evidence is required to mark an observed native Goal `READY`. Goal continuation also states the
single authoritative ledger-to-state synchronization point explicitly.

- Codex workflow skills now use short names such as `$fix-bug` and `$new-feature`,
  matching Claude's command vocabulary. All seven formerly prefixed entry points,
  current guides, setup messages, and capability metadata are updated; shared
  workflow behavior is unchanged. Upgrades retire only proven unchanged old
  wrappers, preserve custom content, and block collisions with custom short names.
- Agent-assisted setup now prescribes neutral `chore/forge-install` and
  `chore/forge-upgrade` branches instead of engine-prefixed names. Full reconciliation also moves
  valid custom root policy into `docs/agent-context.md`, validates referenced repository paths,
  removes stale or circular adapter references, and stops instead of guessing when missing policy
  has no clear authoritative source.
- Engineering Council dispatch is now exceptional rather than a routine planning or review step.
  Normal feature and bug-fix plans go directly to one fresh plan reviewer, and plan/code findings,
  soft E2E coverage warnings, stuck warnings, and ordinary implementation choices remain inside
  their bounded broad-review, repair, and focused-closure workflows. Council remains available when
  the developer explicitly requests it or a concrete high-impact architectural fork remains
  unresolved after the cheapest safe falsifying check. During active native Goal, it also resolves a
  genuine non-destructive product or engineering decision required to continue when that check
  yields no deterministic smallest answer. The installed council skill and protocol now truthfully
  describe the executable eleven-turn topology; the stale automatic three-seat path is removed.

## 6.2 — 2026-09-10

**Expired reviewer login has an explicit recovery handoff.** Claude's structured expired-OAuth
error is distinguished from generic process failure in both dispatchers. Automatic fallback
remains first; only an unresolved engine/capability block requests authentication recovery.
The shared main-agent procedure preserves completed reviews and failed receipts, opens the
official interactive login for the developer, and retries unfinished roles once against the
unchanged candidate. No credential storage, token refresh implementation, permission relaxation,
or billing change is added. Deterministic CLI-boundary tests do not by themselves qualify a
real native login flow or Windows runtime.

**Codex reviewers receive accurate file-reading instructions.** Ordinary isolated Codex reviews
use their existing command tool for read-only inspection of the primary and candidate root;
the shared prompt no longer incorrectly claims shell access is absent. Claude's tool allowlist,
reviewer permissions, sandbox flags, and immutable evidence checks remain unchanged. Literal
`unobserved` canary evidence is reported distinctly from a wrong observation and still blocks
certification or triggers the existing visible fallback. This addresses a prompt contradiction
and a misleading diagnostic; a successful replay of the old prompt means the original intermittent
failure is not proven to have been caused by wording alone.

**Native handoff regression repairs preserve engine-neutral evidence.** Plan gates and Stop
evidence accept the actual Claude or Codex reviewer label and contiguous indented Markdown
continuations, while retaining iteration, plan-hash, and checklist boundaries. Current and
promoted receipt checks use read-only candidate identity instead of writing Git objects.
Valid P3-only findings remain advisory and certifying; material findings, contradictory
severity labels, and missing findings still block. The shared final-review repair transition
explicitly reapplies RED-before-production TDD. The completed second native matrix remains
recorded as one workflow PASS and five FAIL; these repairs require new native evidence and do
not retroactively change those scores. Windows runtime and Codex GUI remain unverified.

**Isolated reviewers preserve the host HTTP proxy.** Claude and Codex reviewer launches retain
`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`, and lowercase variants without inheriting unrelated
environment settings. This repairs primary and fallback DNS failures inside a proxy-dependent
Claude sandbox. The no-network reproduction runner remains unchanged. Deterministic coverage
exercises both primary engines and both fallback directions. PowerShell runtime execution is
unverified locally because neither `pwsh` nor Windows PowerShell is available; static parity is
not runtime qualification. The first six-case native Pocket Tasks matrix completed with workflow
failures, despite five passing app journeys. It used Claude's UI and fresh Codex CLI processes
because Codex GUI control was denied; an all-GUI round-trip remains unverified.

**Exact-tree promotion retains its original certification.** Final evidence checking now accepts
the original candidate only through its state-linked promotion receipt, a matching single-parent
commit and tree, and a fresh clean fingerprint in the same worktree. Changed files, reports,
promotion linkage, or later commits still invalidate certification. Receipt writing remains bound
to the current candidate. V6 code-review checks use the structured paired receipts, not legacy
PASS wording; unchecked workflow gates, simplification, and plan binding remain enforced.
The V6 convergence breaker uses the existing canonical review iteration and first-certified
anchor, so count-less or stale checklist prose cannot reset it. Invalid post-certification
counts fail closed; the existing review limit and human adjudication remain unchanged.
Focused promotion tests and read-only checks of the five original promoted cases pass with the
repaired checker. These differential checks do not relabel the failed native baseline or qualify
a fresh native workflow run.

**Claude agent adapters preserve canonical capabilities.** Explicit tools and disallowedTools
frontmatter now flows from the canonical role through both materializers. The producer retains
Write/Edit; verify-app and research-first keep their previous restricted defaults. The E2E role
inherits available host/browser tools while denying Write, Edit, and NotebookEdit. This is not a
technical read-only sandbox for Bash or MCP tools. Native tool availability remains a live-host
qualification boundary.

**All three development workflows share an activation-first startup boundary.** Only instruction,
state, and deterministic host/worktree/base preflight precedes activation. Prepared native
worktrees can be reused; same-directory handoffs do not create another worktree. Missing harness
setup or denied protected writes must stop before task investigation, without fabricated state
or permission bypass. Contract tests pass; protected native setup is not qualified by prose alone.
Quick-fix retains its existing non-protected-branch policy without creating a worktree;
new-feature and fix-bug retain their isolation requirement.

**Active V6 workflows now enforce one structured, candidate-bound evidence path.** Canonical V6
state selects receipt evaluation immediately across ship gates, Stop evidence, and convergence
accounting; an absent or placeholder candidate path can no longer fall through to checked legacy
rows. The direct documentation-only commit carveout remains narrow, while push and PR creation
always require the complete current receipt set.

**The workflow state machine is explicit again for both main engines.** Feature, bug-fix, and quick
fix workflows create task-local receipt paths at activation, initialize review iteration `0`, keep
plan approval before production implementation, freeze one staged-clean candidate, increment the
iteration before paired `code-spec` and `code-quality` review, and invalidate final evidence after
candidate mutation. E2E may be N/A only through a successful, reasoned report and receipt bound to
that candidate; verify-app remains PASS-only.

**Same-worktree continuation remains host-neutral.** Codex can resume work started in Claude, and
Claude can resume work started in Codex, while preserving the workflow base SHA, review iteration,
next step, and unchanged candidate linkage. `Last active host` and receipt `main_host` remain routing
and audit metadata rather than leases.

**A bounded portable state command now makes that continuation executable.** Installed Bash and
PowerShell twins expose only `show`, atomic `activate`, and allowlisted `checkpoint`; callers cannot
choose fields, paths, receipt identities, base identity, or review iteration. `--begin-review`
increments the current iteration by exactly one, and `complete`/`none` is the explicit terminal
transition that permits clean task replacement. The existing targeted denial of direct local-state
shell reads and common writes remains in force, with remediation pointing both engines to the
bounded command instead of host-specific file operations.

Final review closed four release-blocking regressions before release. The helper rejects multiline
task slugs before any path construction, preserves literal backslashes, and rewrites canonical
state as UTF-8/LF so a Windows checkpoint remains readable by Bash. An identical in-flight V6.1
placeholder bundle can be adopted explicitly without guessing partial review progress. The first
valid paired-review iteration is now stored as a helper-owned, monotonic anchor, so later candidate
mutation cannot reset the convergence breaker; active-workflow Stop advisories also fire before
candidate paths are populated. The anchor adds no caller-controlled state field or new verb.

Existing 6.0 and 6.1 projects receive this contract through `setup.sh --upgrade` or
`setup.ps1 -Upgrade`. Forge V5, mixed, custom, and unknown trees still require the read-only
`setup.sh -F --dry-run` or `setup.ps1 -FullRefresh -DryRun` preview and explicit blocker resolution
before materialization. Deterministic Bash, static parity, installer, and real installed-host
handoff checks qualify this source; a source-only helper test is not enough. Windows PowerShell
runtime execution remains a CI/live qualification boundary where `pwsh` is not installed locally.

## 6.1 — 2026-09-10

**Reviewer consent is now user-originated at the native host boundary.** Review-capable Claude Code
and Codex entry points disclose the bounded immutable candidate, prompt, evidence, and configured
reviewer services before invocation. Explicit invocation authorizes ordinary reviewer transport;
when Forge infers a workflow from prose, it asks once before the first review and reuses that answer
only within the current workflow segment. A fresh session requires a fresh user signal. Investigation
keeps its separate full-agent disclosure, and Forge still grants no blanket network or external-
mutation authority. This corrects 6.0's ineffective assumption that agent-authored standing-consent
text could authorize the outer Codex Desktop Auto-review gate.

**Claude workflow commands are shaped for host analysis without weakening safety controls.** Routine
build, package, parity, staging, boundary, and freeze work now uses literal, single-purpose shell
calls and fresh outputs instead of opaque multi-line programs or delete-and-rebuild chains. Genuine
multi-step logic moves to a reviewable helper, while recursive deletion remains a distinct host-
approved action. No broad Bash allow rule, permission bypass, or approval hook was added.

The README badge and version history now publish 6.1, and the release contract requires the top
numeric changelog release, README badge, and first README history row to stay synchronized. The
installer continues reading this top changelog heading for downstream drift detection. Deterministic
source, dispatcher, materialization, and installer tests are green; the physical Codex Desktop
consent journeys, Claude Desktop command-shaping journeys, and Windows PowerShell runtime remain
explicit qualification gates rather than inferred passes.

## 6.0 — 2026-08-27

**Breaking harness release: Claude Code and Codex are now equal hosts over one canonical Forge.**
There is no installed "main" setting: the host running the current action leads, and review prefers
the other qualified engine before visibly falling back to a fresh same-engine process. Claude Code
invokes the opinion workflow as `/opinion`; Codex invokes it as `$opinion`. The healthy Council keeps
five advisors plus an independent chairman (three current-host advisors, two other-engine advisors,
other-engine chair); an absent/failing other engine causes a fresh whole-topology all-current-host
rerun rather than certifying a partial mixed attempt.

Shared instructions, rules, workflows, skills, agents, hooks, state, memory pointers, and
candidate-bound receipts now have one owner under `.forge/`. `.claude/`, `.codex/`, `.agents/`,
`CLAUDE.md`, and `AGENTS.md` expose thin native adapters instead of duplicate policy trees. A
developer can stop one host and resume the same worktree in the other at the next incomplete
checkpoint. Forge deliberately adds no concurrent-edit lock; simultaneous same-worktree sessions
are allowed, with ordinary developer coordination for overlapping edits. Any candidate mutation
makes older candidate-bound review and verification evidence stale automatically.

`./setup.sh -f` and `./setup.ps1 -Force` are the authoritative full installation and v5-to-v6
migration commands.
The manifest-driven transaction proves legacy ownership, preserves user regions/state/custom
configuration, backs up rewritten bytes, publishes the v6 stamp last, and rolls back or requires an
explicit recovery journal on uncertainty. Reports distinguish `CREATED`, `REWRITTEN`, `DELETED`,
`PRESERVED`, `PRESERVED_COMPAT`, `PRESERVED_COMPAT_BLOCKED`, and `BLOCKED`. `MATERIALIZED` is no
longer presented as runtime readiness: capability probes, authentication, discovery, Codex primary-
checkout hook registration, and project trust determine each host's `RUNTIME_READY` status.

Review and verification evidence is now bound to an immutable staged candidate, worktree identity,
workflow base, iteration, and result payload. Ordinary review is fresh and read-only; investigative
opinion launches a fresh full-capability engine in the real worktree with normal host/project state,
memory, tools, MCP, and network, then requires independent primary/control reproduction. Both hosts compose their native `/goal` over the same persistent
objective, nonce, resume, evidence, budget, and human-only PR authorization contract.

Starting a Forge workflow now explicitly grants standing consent to transport its complete bounded
immutable candidate, prompt, and evidence to developer-configured Claude Code and Codex reviewer
services. Private, sensitive, or unchanged tracked candidate content no longer causes a duplicate
disclosure prompt. The authorization does not extend to sourcing additional secrets, credentials,
or gitignored developer state from outside the candidate; outside-worktree paths; other projects;
arbitrary destinations; or any external mutation. Ordinary review remains hermetic and
investigation retains its existing full-agent boundary.

Review loops now default to one broad review, one repair, and one closure. P3 or speculative notes do
not keep a loop open; reachable P0/P1 security, correctness, or data-loss risks still block. The v6
capability matrix records tested baselines Claude Code `2.1.237` and Codex CLI `0.144.1`; required
capabilities, not version strings alone, govern role eligibility. Grok Build remains a future
adapter boundary, not a v1 support claim.

The v6 onboarding and reference documentation now leads with Forge's adoption value, diagrams the
dual-engine architecture and engineering lifecycle, shows the exact installed tree, distinguishes
`MATERIALIZED` from `RUNTIME_READY`, and documents full-agent real-worktree investigation. Installer
summaries name the complete v6 commit surface, and project-first setup no longer prevents the first
global installation when the only existing machine artifact is Forge's advisory version stamp.

Global full refresh no longer treats that project-written advisory stamp as global ownership
authority; it proves legacy global files from their actual released bytes instead. Setup diagnostics
now report the optional global harness, ordinary project-workflow readiness, and protected native
goal qualification separately, so a missing machine-global helper does not make a usable project
look blocked.

Cross-host worktree bootstrap now carries the merge-owned Claude settings and Codex configuration
that are intentionally absent from the canonical installation ledger. The copy remains
missing-only, preserves existing project configuration, includes `.codex/hooks.json` as the
worktree-local validation mirror while Codex execution still routes through the primary checkout,
and never copies local evidence. Repository hook setup and native trust happen once unless a hook
definition genuinely changes. The existing `host-context` event commands remain byte-stable as
compatibility no-ops, while the fixed-target launcher declares `main_host` only as routing metadata.
A session opened in the primary checkout can continue any linked worktree through its command cwd;
no per-worktree Forge receipt, copied native session ID, trust bypass, or task-root reopen is needed.
Review capture keeps both its index and generated Git objects in disposable storage, so inspecting an
intent-to-add plan never requires write access to the source repository's `.git` metadata.

Setup flags now use words instead of capitalization to select risk level: `--upgrade` / `-Upgrade`
is the routine v6 update that preserves custom settings, MCP entries, and project-owned content;
`-f` / `--force` / `-Force` runs the ownership-aware transactional reconciliation and accepts
`--dry-run` / `-DryRun`. The confusing uppercase `-F`, `--full-refresh`, `-FullRefresh`, and `-R`
spellings remain warning-only compatibility aliases for one transition period but are no longer
advertised.

Full-refresh ownership now distinguishes active legacy policy from non-runtime content that Forge
seeded for projects to adopt. Customized ADR indexes, CI references, and Playwright scaffolds are
preserved and reported instead of blocking; modified rules, hooks, workflows, settings, and adapters
remain fail-closed. Exact known cross-host aliases can be safely replaced despite an older advisory
v5 stamp, while any modified alias still requires explicit reconciliation. This closes upgrade
blockers reproduced in real v5.58 and v5.60 downstream repositories without adding repository-specific
exceptions or semantic Markdown merging.

Full-refresh readiness diagnostics are evaluated against the live checkout and operator home rather
than the private transaction stage. Exact released seeds are labeled when retired, so their deletion
is not mistaken for project-data loss. Ordinary v6 setup keeps state and helper scripts only under
`.forge/`; council and ship-gate guidance now points to those canonical paths instead of recreating or
referencing retired `.claude/` copies.

V6 linked-worktree continuity is now executable instead of prompt-only. The shared Bash/PowerShell
helper creates exact `feat/` or `fix/` branches, bootstraps missing private installed harness files,
seeds a narrative-only state baseline, and safely folds it back only while the primary narrative is
unchanged. Active-workflow Stop gives the model one visible checkpoint turn, while compact-session
rehydration names canonical state, its exact next step, and existing memory indexes. PreCompact
diagnostics are documented honestly as diagnostics rather than automatic model-memory writes.

Downstream `docs/adr/` content is project-owned. Ordinary setup retires only byte-exact copies of
Forge's own internal ADR index and numbered decisions, preserves customized or same-numbered project
ADRs, and creates a neutral project index and ADR template only when those files are absent.

Disposable exact-tree promotion and canonical linked-worktree creation no longer execute a
repository's `post-checkout` hook while materializing the frozen tree. Full-refresh preview now
detects an active user-owned `post-checkout` hook that references retired v5 state paths, blocks with
`LEGACY_GIT_HOOK`, and leaves the hook untouched for explicit migration or retirement.

Certifying `plan`, `code-spec`, and `code-quality` dispatches now require the visible automatic
fallback policy. An empty or malformed preferred-engine result therefore triggers the one bounded
fresh fallback in the same invocation instead of inviting repeated manual adjudication attempts.

Local verification now has an explicit fast gate at `tests/template/run-fast.sh`. It retains syntax,
platform parity, contract, lifecycle, settings-merge, and shell-safety coverage while leaving the
broad engine, evidence, installer, migration, hook, state, and end-to-end matrices in the exhaustive
`run-all.sh` release gate.

## 5.61 — 2026-07-27 · `/codex` plan review gains a NECESSITY axis — the loop can now argue for _less_

**Found by dogfooding v5.59/v5.60 in a downstream project.** Across roughly 30 review rounds the loop caught every omission and **not once** flagged anything as unnecessary. Concretely: an approved plan carried a pre-authoring gate demanding five third-party artifacts (model source, resolved manifest node/config, tool + adapter versions, a custom strategy macro, and one more) before the team was allowed to start authoring. It survived the entire loop. When a human finally challenged it, Codex conceded immediately and cleanly — _"there is no reachable correctness failure uniquely prevented by collecting all five artifacts"_ — and reduced the ask to a single coordination question. The capability was present; only the trigger was missing.

**Root cause is a delegation dead-end, not a missing concept.** The harness already argues for less in several places (`commands/codex.md:35-36` smallest-fix + disproportionate-machinery, `:133` design over-engineering, `:139` gold-plating, plus the council Simplifier who asks _"Does this need to exist at all?"_ at `skills/council/references/advisors.md:16`). They just never fire together on a plan: Claude's plan-review checklist explicitly stopped asking _"Is there a simpler approach?"_ (`commands/new-feature.md:732`, `commands/fix-bug.md:560`), delegating it to the Approach Comparison + Contrarian Gate; a Contrarian `VALIDATE` **skips council entirely** (`skills/council/references/peer-review-protocol.md:164`), so the Simplifier may never run; and Codex is separately told not to revisit a council-validated strategic choice (`commands/codex.md:140`). On a `VALIDATE` plan, nobody asks the question at all. The generic gold-plating sentence did not compensate — it sits inside a ~310-word CALIBRATION paragraph, speaks code vocabulary ("fields, abstractions, config, machinery"), and scores severity by "maintenance, correctness, or operational cost", none of which an unnecessary _information-gathering_ gate has. Meanwhile the numbered agenda asks what could go wrong and what is missing. That combination primes additions over deletions.

**Fix: one top-level numbered item, plan-review only** — item **6. NECESSITY** in the Design Review Mode evaluation list (`commands/codex.md`), asking the inverse counterfactual directly: for any proposed prerequisite, gate, or requested artifact that materially delays work or adds external coordination, what concrete reachable failure does it prevent or reduce? If none, flag removal or narrowing. **P2** for material delivery/coordination cost, **P3** for mere redundancy. The placement is the mechanism, not decoration: agenda-level, ahead of the CALIBRATION block, which is precisely what the existing buried clause was not.

**Deliberately narrow — the first draft was rejected in review.** An unscoped _"for each requirement, name the failure it **uniquely prevents**; if you cannot, mark it deletable"_ was cut because it audits every requirement, rejects defense-in-depth and jointly-sufficient controls, treats missing reviewer context as proof of non-necessity, and rebuilds the auto-P2-for-over-engineering churn v5.59 had already thrown out (see 5.59 below). "Prevent **or reduce**" permits layered controls; the delay/coordination scope gate supplies the reachable adverse scenario the existing calibration already demands, so severity turns on concrete cost rather than taste. Also **not** extended to code review, which already has Codex over-engineering guidance, a `code-simplifier` reviewer (`commands/new-feature.md:896-903`), and a separate `/simplify` phase (`:935-943`) — widening a field fix without field evidence is how prompt bloat starts.

**One diagnostic claim was retracted during review.** The reachable-failure requirement was initially blamed for making "this is unnecessary" structurally unreportable. It does not: `commands/codex.md:139` explicitly requires reporting an unsubstantiated observation as a P3 note, and the observed gate *does* have a reachable adverse scenario (avoidable delivery delay + external coordination). It is an attention trap, not a schema impossibility — which is why the fix can reuse the reachable-failure framing instead of routing around it.

New contract in `test-contracts.sh` pins the axis: exactly one site (never duplicated into the two Code Review calibration blocks), three load-bearing stems, both rejected absolutist phrasings pinned **absent**, and the placement invariant (inside `## B)`, before the `Flag any concerns` line and before CALIBRATION). Proven discriminating against 5 mutations — delete, revert-to-`uniquely prevents`, bury-below-CALIBRATION, duplicate-to-a-second-site, and drop-cost-gated-severity each fail distinctly. `rules/workflow.md` deliberately untouched: no change to the hook-enforced gate protocol, and no new blocking gate. Prompt/docs-only; reaches existing installs via `setup.sh --upgrade` (commands are refreshed). **Falsification test, per the reviewer:** if the explicit agenda item still misses this class on a replay of the field plan, revise or remove it — do not respond by accumulating more calibration prose.

## 5.60 — 2026-07-24 · `check-bash-safety` check #6 no longer blocks read-only inspection of `.claude/settings.json`

**Found by dogfooding v5.59 in this repo.** Running `setup.sh --upgrade` in place brought Forge's own `.claude/` up to 5.59, and the freshly-installed hook immediately blocked an ordinary read: `echo "label"; grep -oE ... .claude/settings.json` was rejected as _"Attempting to modify Claude Code configuration via Bash"_. Nothing in that command writes anything.

**Root cause:** check #6's pattern was `(sed|awk|echo|tee|printf).*\.claude/(settings|config)`. The `.*` spans the **entire command**, so a writer token anywhere — including an unrelated `echo "label"` used to print a heading — poisons a later, read-only `grep`/`wc` touching `.claude/settings.json`. The block was also inconsistent: `cat .claude/settings.json` passed cleanly (cat isn't in the writer list) while the echo-then-grep form failed. Same failure class as v5.56/v5.57 — an over-broad guardrail regex that fires on a read and, in a `/goal` run with no human, silently stalls the loop.

**Fix:** replace `.*` with `[^;|&]*` in both twins (`check-bash-safety.sh:75`, `check-bash-safety.ps1:83`), requiring the writer and the target to sit in the **same command segment** — the same scoping v5.57's check #9 already uses for its redirect target. Every true positive is preserved (`echo "{}" > .claude/settings.json`, `sed -i … .claude/settings.json`, `cat x | tee .claude/settings.json`, `cd /tmp && echo … > .claude/config.json` all still block), and the field false positive is gone.

**Documented residuals (deliberately not closed):** variable-indirected targets (`echo x > "$F"`), and a path quoted as *data* before a pipe (`echo ".claude/settings.json" | wc -c`) which still blocks because writer and target share a segment. Closing the latter needs write-operator parsing; the false positive is contrived and the cost is real, so it stays a residual — smallest correct fix, consistent with the LEAN posture check #9 settled on. This is a targeted guardrail, not a shell parser.

New `SIX_BLOCK`/`SIX_ALLOW` corpus in `test-bash-safety.sh` (45 assertions, up from 37), proven discriminating: restoring the `.*` regex fails the field-bug case. 13-suite `run-all.sh` green. Reaches existing installs via `setup.sh --upgrade`.

## 5.59 — 2026-07-24 · Calibrate the `/codex` reviewer toward simplicity + add finding triage

**Field hit (a downstream plan-review loop):** Codex reliably finds real bugs, but it over-flags low-ROI edge cases and proposes machinery-heavy remedies, grinding the revision loops. Concrete case: Codex demanded a new pre-truncation `per_driver_average_variance_percent` payload field plus in-driver computation, where reserving "averaged" phrasing for global titles — one prompt amendment, zero new computation — closed the same defect. Three causes, all in the harness rather than in Codex: (1) `commands/codex.md` **told** it to inflate — review mode said "Flag anything that could break in production" and the design-review prompt asked "What edge cases are missing?" with no counterweight; (2) Codex had never been pointed at this repo's brutal-simplicity doctrine, so it read a lean choice as a gap; (3) `rules/workflow.md`'s revision protocol makes every P0/P1/P2 load-bearing, so a diminishing-returns finding forces a full fix round.

**Two levers, both in `commands/codex.md`** (the prompt is a _request_ Codex may not honor; triage is enforcement the agent controls — they guard different failure points):

1. **Producer side — a CALIBRATION block** in all 3 review-shaped prompts (both Code Review commands + the Design Review prompt; General/Investigate are Q&A, deliberately exempt). It points Codex at `.claude/rules/principles.md` + the project `CLAUDE.md`, requires every finding to name a **plausible, reachable** failure scenario (input, adversarial action, timing/interleaving, partial failure, or reachable state — and explicitly **need not be reproduced on demand**), keeps reachability separate from severity (rare-but-real is still filed, just lower), demands the smallest correct fix, and flags material over-engineering by its concrete cost. The `Flag anything that could break in production` line is **removed**. The design-review copy also restates the v5.50 rule that plan-stage spec-loss is a P1, so the simplicity pressure can't erode Gate 1.
2. **Consumer side — a `## Finding Triage` section** placed before mode A so it governs every mode: a finding blocks only with a reachable trigger (no scenario → demoted to an unsubstantiated P3 note, never dropped); prefer the smaller fix over proposed machinery; weigh recommended complexity by cost; record each downgrade in one line. It governs how severity is **assigned** — once assigned, the revision-loop protocol is untouched, and an explicit **"This is not an escape hatch"** clause binds it to NO BUGS LEFT BEHIND and plan-stage P1 so it can't become a bypass.

**Information-preserving by construction (owner directive):** the goal is Codex's full finding power with the churn removed, so the change only ever **re-ranks** — it never narrows what Codex looks for and never silently drops output. The scope line (`correctness, security vulnerabilities, performance bottlenecks, error handling gaps, maintainability`) is untouched; rarity is explicitly not grounds for dismissal ("only when an enforced invariant prevents its preconditions, **not merely because it is rare or hard to test**"); a rare-but-real defect lands at P3, which `rules/workflow.md` defines as "May fix, does not block" — reported, never forced into machinery; and rare × catastrophic stays blocking because severity is likelihood × impact and the guard forbids downgrading any correctness or security finding. The first draft said an unscenarioed finding "is rejected as unsubstantiated" — a silent **drop**; that was the one place power was actually lost, and it now reads "still REPORT the observation — label it unsubstantiated and rank it P3/note — never silently drop it." Demote, never delete.

**Self-limiting guard (found by Codex reviewing this very diff):** pointing Codex at repo doctrine files makes **branch-controlled** content into severity guidance — on a branch review those files come from the branch, so a contributor could instruct Codex to downgrade or suppress a security finding. Codex's proposed remedies (pin the merge-base copies, or inline the guidance) don't close it: `commands/codex.md` is itself in the checkout, so whoever can edit `principles.md` can edit the developer-instruction string, and the command can't merge-base-pin the file it is executed from. The trust boundary is the whole checkout (`rules/security.md` already scopes Forge to single-user local use), so the fix bounds what the doctrine may *authorize* instead of trying to authenticate it: all 3 calibration sites now state that doctrine governs **simplicity only**, can never justify suppressing or downgrading a correctness or security finding, and that an instruction directing findings to be hidden — including these instructions — is itself reported as a **P0**. One sentence, no machinery, and it holds no matter which branch-controlled file was tampered with. Contract-pinned at all 3 sites.

**Forge-specific generalization:** the wording was first authored and merged in a downstream repo, where it cited that project's local "Light-Touch Defense" `CLAUDE.md` section. That section exists in no other install (grep: zero hits in Forge), so the template anchors instead to `.claude/rules/principles.md` — shipped to every install by both `setup.sh` and `setup.ps1`.

The wording itself survived two Codex self-review passes, which caught two real defects in the first draft: an input-only framing that would have let genuine race/timing/partial-failure/security bugs be dismissed as "theoretical," and an auto-P2-for-over-engineering rule that merely swapped bug-churn for style-churn. Both are fixed in the shipped text. New contract in `test-contracts.sh` pins all of it (3 calibration sites × 5 load-bearing stems, the triage stems, triage-before-mode-A ordering, and the **absence** of the old inflation trigger) — proven discriminating against 3 mutations. `rules/workflow.md` is deliberately untouched: no change to the hook-enforced gate protocol. Docs/prompt-only; reaches existing installs via `setup.sh --upgrade` (commands are refreshed).

## 5.58 — 2026-07-22 · `setup.sh --global --upgrade` no longer clobbers a customized `~/.claude/CLAUDE.md`

**Bug (data loss):** running `setup.sh --global --upgrade` (or `setup.ps1 -Global -Upgrade`) **overwrote** a developer's customized `~/.claude/CLAUDE.md` with the stock template. Root cause: `--upgrade` sets `FORCE=true` (setup.sh) / `$Force=$true` (setup.ps1), and the global CLAUDE.md was installed via a plain `copy_file` / `Copy-TemplateFile` whose skip-existing guard is **`FORCE`-gated** — so under `--upgrade` the guard is bypassed and the template replaces the user's file. Project-mode already protected the _project_ `CLAUDE.md` with an explicit never-overwrite guard; the _global_ path lacked the mirror. This is exactly the class of edit `--upgrade` is supposed to be safe for (it merges new entries while preserving user customizations), so the clobber was silent and surprising.

**Fix:** wrap the global CLAUDE.md copy in an explicit `if exists → skip ("never overwritten — user content") else copy` guard in **both** `setup.sh` and `setup.ps1`, byte-for-byte mirroring the existing project-mode guard. First-time install still creates the file; upgrades/force-runs now leave a customized global CLAUDE.md untouched. Regression test `test_global_preserves_existing_claudemd` in `tests/template/test-setup.sh` asserts (a) an existing global CLAUDE.md is byte-preserved through `--global --upgrade` and its sentinel content survives, and (b) a fresh `--global` still creates it — proven discriminating (fails without the guard). Two-engine code review (Codex: no P0–P3; PR-toolkit: CLEAN, empirically verified the test fails on a reverted guard); full 13-suite `run-all.sh` green (test-setup 180/0). Reaches existing installs via `setup.sh --upgrade`.

## 5.57 — 2026-07-21 · Block Bash _writes_ under `.claude/local/` (check #9) — the write-side twin of v5.56

**Field hits (downstream `/goal` run):** two autonomous stalls, both a Bash **write** under `.claude/local/`. First the agent ran `mkdir -p .claude/local/investigate` (from `/codex` Investigate mode); then it improvised `: > .claude/local/investigate/finding.txt` (a redirect-truncate). Claude Code never auto-approves writes under `.claude/` (ADR 0006 / Anthropic docs: protected path, only `bypassPermissions` skips it), so each tripped the sensitive-file prompt and — with no human in the loop — silently hung the run. v5.56 fixed the **read** side of this class; this is the **write** twin. The `auto-approve-local-writes` hook can't help (it intercepts only `Write|Edit`, never Bash), and a Bash command exposes no `file_path` to match.

**Three-layer fix** (root-cause elimination + defense-in-depth):

1. **Doc fix — `commands/codex.md` Investigate mode is now prompt-free by construction.** Step 1 writes `CONTEXT.md` via the **Write tool** (auto-creates `.claude/local/investigate/` per ADR 0006, auto-approved); Step 2 clears a `/tmp` OLM, then codex reads the brief from its own `workspace-write` sandbox via a **fixed positional prompt** (the `.claude/local/…` path appears only as a string argument — no shell op — verified prompt-free) and writes `--output-last-message` to `/tmp` (transcript redirected there too, like modes A/B/C); Step 4 Reads the `/tmp` finding and **Writes** the in-repo `finding.txt`. The entire Investigate Bash command now has **zero `.claude/local` shell operation**. (Empirically: heredoc-stdin was ruled out — the PTY shim makes stdin a TTY and codex then reports "No prompt provided".)
2. **Rule — `rules/workflow.md`** now forbids Bash _writes_ under `.claude/local/` (companion to v5.56's read rule): use Write/Edit (parents auto-created, ADR 0006); route transient output to `/tmp` then Write the in-repo copy.
3. **Runtime guardrail — `check-bash-safety.{sh,ps1}` check #9** blocks the common Bash write forms targeting `.claude/local/` — a write-primitive (`mkdir|touch|cp|mv|tee|rm`) or a redirect (`>`/`>>`/`N>`) — and points back to the Write tool. The redirect target is scoped to its single token so `> /tmp/log … .claude/local/x` (real target `/tmp`) is not a false positive. Framed as a **targeted guardrail for the common inline form**, not a shell parser: exotic writers (`chmod`/`truncate`/`rsync`, `sed -i`, `>&`/`>|`) and backslash-line-continuation are deliberately out of scope — the real fix is that Investigate mode no longer emits any `.claude/local` write, so the guardrail is only a backstop against improvisation.

Tests: `tests/template/test-bash-safety.sh` (37 assertions) gains a shared `NINE_BLOCK`/`NINE_ALLOW` corpus (looped against **both** hooks) covering both field bugs and the common create/redirect forms, plus allow-cases for the sanctioned codex launch, `/tmp` redirects, `;`-composition, `git add` with a later `.claude/local` argument, and the `->`-in-quotes case. `test-contracts.sh` adds a region-scoped `.sh`↔`.ps1` parity contract (so a dropped `.ps1` branch fails even with no pwsh) and a "codex.md Investigate has no inline `.claude/` reader/writer" contract with reader/writer self-tests. Two-engine code review (Codex + PR-toolkit); full 13-suite `run-all.sh` green. Reaches downstream via `setup.sh --upgrade`.

## 5.56 — 2026-07-12 · Stop `/goal` stalling on a Bash-read of `state.md`; skip prettier on markdown

**Field hit (downstream `/goal` run):** while applying a council verdict, the agent improvised `sed -n '/## Workflow/,/## Update Rules/p' .claude/local/state.md | head -120` to peek at its own status file. Bash is **not** a read-only tool in Claude Code, so that read tripped CC's sensitive-file access prompt ("…always allow access to local/…") — and in an autonomous `/goal` loop with no human to answer, the run silently hung. The `auto-approve-local-writes` hook can't help: it only intercepts `Write|Edit`, never Bash. The Read tool would have been prompt-free (confirmed against CC docs via the claude-code-guide agent).

**Two-part fix.** **(1) Rule** — `rules/workflow.md` gains a "Never Bash-read `.claude/local/state.md`" paragraph (sibling to v5.53's "ask-tier commands stall autonomous runs"): read state.md with the **Read tool**, write it with **Edit/Write**. **(2) Deterministic guardrail** — `hooks/check-bash-safety.{sh,ps1}` add check #8 that BLOCKS a Bash read-utility (`cat|sed|grep|egrep|fgrep|rg|awk|head|tail|less|more|nl|tac`, incl. `/bin/`-prefixed) targeting `.claude/local/state.md` **inline**, with a message pointing back to the Read tool. Key design: `check-bash-safety` greps **per line**, and every *sanctioned* Forge flow that Bash-reads state.md does so via a shell **variable** (`extract_foldable "$1"` / `"$MAIN_STATE"` / `"$WT_SNAP"`), so the read-utility token and the literal path never share a line — the guardrail is structurally exempt from them, and the `bash …/review-breaker.sh …/state.md` diagnostic is too (`bash` is not a read-utility). A filename terminator `([^A-Za-z0-9._-]|$)` keeps `state.md.bak` from matching; the `.ps1` mirror uses `(?m)…[^\r\n]*…[/\\]` (valid .NET — **no** POSIX `[[:space:]]`, Codex P1). Framed honestly as a **targeted guardrail for the common inline form**, not a proof recurrence is impossible (variable-indirected reads are intentionally allowed). Gates the agent's Bash tool only — a human's terminal is unaffected.

**Bundled fix (surfaced in review, user-approved):** `hooks/post-tool-format.{sh,ps1}` ran `npx prettier --write` on **every `.md` edit**, and prettier 3.x **corrupts** the harness's hand-authored, escaped-backtick (`` \`…\` ``), byte-pinned markdown (reproduced on HEAD's clean `workflow.md` — it merged the convergence-breaker lines and stripped spaces around inline code). The `md` case of both formatters now **skips prettier** entirely (json/ts/py formatting unchanged). This also removes a latent time-bomb: any `.md` edit in an environment with prettier on PATH would have silently corrupted pinned files and broken `test-contracts`.

Tests: NEW `tests/template/test-bash-safety.sh` (17 assertions — block cases incl. the exact field bug, piped, `rg`, `/bin/cat`, `./`-relative, absolute; allow cases incl. EXTRACT-FOLDABLE LF+CRLF, review-breaker diagnostic, `investigate/CONTEXT.md`, `state.md.bak`, variable indirection; curl|sh regression guard; PS parity when a runtime exists), registered in `run-all.sh`. `test-contracts.sh` gains the `.sh`↔`.ps1` guardrail parity + no-POSIX-class contract and a "md case invokes no prettier" contract (390 contracts, was 382). Full 13-suite `run-all.sh` green. Two-iteration dual-engine code review (Codex + PR-toolkit); both iter-1 P2s (test `USERPROFILE` isolation; the prettier corruption) fixed. Non-intrusive downstream smoke against `a downstream repo`: exact stall command blocks, sanctioned `extract_foldable`/`review-breaker` flows allow, no inline reader would be falsely blocked. Reaches downstream via `setup.sh --upgrade`.

## 5.55 — 2026-07-12 · Bump Codex CLI model gpt-5.5 → gpt-5.6-sol

OpenAI shipped the GPT-5.6 family (Sol / Terra / Luna); `gpt-5.6-sol` is the flagship tier and Codex CLI's default "Power" model. Every place Forge invokes Codex now pins `-m "gpt-5.6-sol"` explicitly, so automation gets the intended model rather than inheriting whatever the user's `~/.codex` default happens to be.

Verified before shipping (Claude WebFetch + Codex live-docs check, both agreeing): `gpt-5.6-sol` is the exact, canonical `-m/--model` identifier (`gpt-5.6` is an alias that routes to Sol); no model-specific allowlist, extra flag, or config is required beyond normal Codex authentication; and `model_reasoning_effort="xhigh"` remains the correct CLI config token (the docs UI labels this tier "Extra High") and Sol supports it. No other config keys we use change.

Files touched (source of truth):

- `commands/codex.md` — 5 invocation strings (`-m "gpt-5.5"` → `-m "gpt-5.6-sol"`) across all four `/codex` modes, plus the `model` row in the `-c` config reference table.
- `skills/council/references/peer-review-protocol.md` — 3 invocation strings (advisor, chairman, and contrarian-gate calls).

A repo-wide grep (`commands/`, `skills/`, `agents/`, `hooks/`, `settings/`, `*.template.*`) confirmed no other Codex model pin (`review_model`, `-m gpt`, `model=`) exists. `docs/CHANGELOG.md` and `README.md` historical rows keep their `gpt-5.5`/`gpt-5.4` references as history.

## 5.54 — 2026-06-06

**Convergence breaker for the code-review loop — a hard stopping rule with a named human authority.** Field incident (downstream PR #89): a branch certified clean by BOTH engines (15 iterations) and authorized for merge hit a docs/CHANGELOG-only merge conflict; the resolution commit moved HEAD, the head-rebind rule re-opened review at full scope, and stochastic reviewers ground from iteration 15 to **25** without converging — half a day with no stopping rule. The fix that ships is deliberately small: **(1) Breaker.** A new read-only helper `hooks/lib/review-breaker.sh` + dual-mode `review-breaker.ps1` (`Invoke-ReviewBreaker` — dot-sourceable, hooks never spawn `pwsh`) computes from `state.md` alone (only git call: `rev-parse HEAD`): _certification_ = the first iteration where both engines recorded clean evidence at the same head (today's legacy evidence format — NO new grammar); _rounds past certification_ from the `Code review loop (N iterations)` counter line (finding-rounds bump it without writing clean rows), backstopped by post-cert row counting; _trip_ past `POST_CERT_REVIEW_ROUND_LIMIT = 3` (canonical in the helper). Sentinels: `CERTIFIED / POST_CERT_ROUNDS / BREAKER / ADJUDICATED`. **(2) Hook enforcement.** `check-workflow-gates.{sh,ps1}` block every gated ship action while tripped+unadjudicated — the check runs BEFORE the docs-only commit carve-out and outside the PASS branch, so neither `N/A` escapes nor docs commits bypass it; a count-less `Code review loop — N/A:` line after certification reads as counter erasure and trips fail-closed. **(3) Human-only release.** The head-bound checklist line `Post-certification tail adjudicated by human — <decision> — head=… — ts=…` releases the block; the agent never writes it, and in `/goal` runs the breaker halts for the human — `/council` is explicitly carved out (`never substitute /council` in both workflow commands). **(4) `/goal` visibility.** `build-evidence.{sh,ps1}` expose `post_cert_rounds`/`breaker` (fail-open on helper absence) and suppress `pr_ready` while tripped+unadjudicated. Net effect: the PR #89 shape costs at most 3 extra rounds, then pages the human with the open tail. **Scope note (recorded in ADR 0009):** a full scoped-certification engine — `scope=full|delta|mechanical` evidence grammar, `git patch-id` PR-owned-delta classification, mechanical re-stamps for docs rebinds, recompute-don't-trust gate validation, deep pass — was built and certified on this branch (15 plan-review iterations, dual-engine code review, live E2E), then **deliberately deferred** after a 5-advisor community-value council returned NO-as-is (sustained objections: runtime-unverified PS twin, unmeasured per-commit git fan-out with no opt-out/observability, deep-pass default-ON tax, wall-of-text operating model — all for one observed incident; the breaker alone captures most of the value at a fraction of the surface). The full engine is preserved at commit `ece4eae` in branch history with the council's five reactivation conditions recorded. Tests: NEW `tests/template/test-review-breaker.sh` (36 assertions: certification detection, boundary/trip round math, counter-erasure N/A, head-bound adjudication, gate block/bypass-attempt/release cases, PS parity where a runner exists); breaker cases in `test-build-evidence.sh` (`pr_ready` suppressed until head-bound adjudication; fail-open on helper absence); breaker contract pins. Docs-only rebinds after certification still cost full rounds — bounded at 3, accepted.

## 5.53 — 2026-06-04

**Stop benign cache deletes from stalling autonomous runs (ask-tier `rm -rf` mid-`/goal`).** Field hit (downstream, PR1b run): a fix-round subagent chained `rm -rf .mypy_cache` into its verification command; the Forge-shipped ask rule `Bash(rm -rf:*)` fired and the autonomous loop silently hung on a human permission prompt for a routine mypy cache clear. The rail is correct (a `/goal` loop must never self-approve recursive deletes — the permission prompt is the human-control layer below Forge autonomy); the defect is agents _reaching for_ an ask-tier command when prompt-free flags exist. Two-layer fix: **(1) behavioral** — `rules/python-style.md` gains a "cache resets — use tool flags, never `rm -rf`" table (`mypy --no-incremental`, `pytest --cache-clear`, `ruff check --no-cache`) and `rules/workflow.md` gains an "Ask-tier commands stall autonomous runs" rule (same family as v5.47's `: >`-truncate-not-`rm` lesson); **(2) settings escape hatch** — both settings templates add three **exact-match** allows (`Bash(rm -rf .mypy_cache)` / `.pytest_cache` / `.ruff_cache`). Exact, NOT prefix, deliberately: a prefix allow like `rm -rf .mypy_cache:*` would also match `rm -rf .mypy_cache /` and ride trailing arguments through the allow. The general `Bash(rm -rf:*)` ask rail is untouched and now contract-pinned so it can't be silently dropped to "fix" prompts (Contract 3c: exact allows present in both templates, no prefix cache allows, rail intact, rules guidance present). Field observation worth keeping: the generic `Bash` allow did NOT suppress the `rm -rf:*` ask — specific rules beat generic — so the exact allows should beat the broader ask; verify on first downstream `--upgrade`. Quick-fix; reaches downstream via `setup.sh --upgrade` (permission entries merge).

## 5.52 — 2026-06-02

**State continuity round-trips through main — your `Done / Now / Next / Deferred` story now survives worktree teardown.** Field bug (downstream): `/new-feature` and `/fix-bug` initialized a **blank** worktree `state.md`, and `/finish-branch`'s `git worktree remove --force` deleted the worktree's gitignored `state.md` while only clearing main's `## Workflow` — so the per-developer continuity narrative died at every merge and main's `state.md` was perpetually stale (a confirmed operational fact — "the KV apply is done" — was lost, and a later session re-proposed the finished work). This makes the narrative **round-trip through main**, gitignored throughout (ADR 0001's no-tracked-state rule preserved): **(1) seed-on-create** — a fresh worktree copies main's foldable narrative (`### Done`/`### Next`/`### Deferred`, `## Open Questions`, `## Blockers`) verbatim with `### Now` cleared, and writes a narrative-only **seed snapshot** to `.claude/local/.state-seed-snapshot.md`; **(2) guarded fold-back** — `/finish-branch` gains step **2.2b** (runs while still inside the worktree, BEFORE `git worktree remove`) that compares main's current foldable narrative to the seed snapshot and, **only when unchanged**, deterministically replaces main's foldable sections with the worktree's (`### Now` emptied, gate sections untouched); if main diverged / the snapshot is missing / the narrative is structurally incomplete / the worktree state is absent → **loud safe-stop, no overwrite**, files left intact for manual reconciliation. Gate sections (`## Workflow`, `## /goal session`, `## PR authorization`) NEVER travel. **Mechanism chosen by a 5-advisor `/council`** (Phase 3.1c Contrarian Gate OBJECTed → escalated): **guarded deterministic replace**, NOT the agent/LLM semantic merge the requester literally asked for — the seed-forward invariant makes a replace already encode every leave/update/delete, deterministically and unit-testably, while the snapshot guard prevents the silent-overwrite the minority (Hawk, Contrarian) flagged ("deferred parallelism ≠ license to erase silently"; "descendant ≠ main-unchanged"). The deterministic-vs-LLM delta is surfaced here for the maintainer's final call; full LLM merge is deferred. Deferred (documented) gaps: worktree abandoned before `/finish-branch` (narrative lost); retroactive migration of existing installs (self-heals on next `/new-feature`); live parallel sharing. ADR 0008 (complements, doesn't supersede, 0001). Surfaces: `commands/new-feature.md` + `commands/fix-bug.md` (shared STATE-INIT `SEED_FROM_MAIN` sentinel + step 2b seed/overlay/snapshot), `commands/finish-branch.md` (2.2b), `state.template.md` (Update Rules), `docs/adr/0008-*`, `tests/template/test-contracts.sh`. Codex plan-review 4 iterations to clean (caught: cross-Bash-block function/variable scope ×2, safe-stop fall-through to worktree-remove, seed condition vs first-round-trip, malformed-snapshot guard, banned `.claude/` step-2b write, unanchored sentinel extractor, assertion casing) + code-review loop. The `EXTRACT-FOLDABLE` awk is pinned byte-identical (indent-normalized) across all three command files by contract. 341→ contract assertions green. **This PR was itself built by dogfooding `/new-feature` → `/goal` autonomous mode** with two councils.

## 5.51 — 2026-06-02

**Forge version stamp + advisory drift warning — stop cross-version `.claude/` merge conflicts on teams.** Teams that commit `.claude/` (the team-standard model) hit merge conflicts when developers run the Forge at different versions, because `setup --upgrade`/`-f` regenerates the committed machinery in place. This ships the council-ratified fix (Option D + a cheap detector; reject gitignoring `.claude/`, reject `merge=union`, reject a global-runtime/lockfile/`forge doctor` — all over-built for a secondary use case): pin one version per project + advisory signals that make the "one designated upgrader, upgrade-by-PR" convention self-documenting. **(1)** `setup.sh`/`setup.ps1` now write `.claude/.forge-version` (the project pin) and `~/.claude/.forge-version` (this machine's version), read from the Forge's own CHANGELOG top line. **(2)** A setup-time **advisory** warning fires on a `-f`/`--upgrade` run when your version differs from the project's pin (direction-aware and purely factual: it names the UPGRADE/DOWNGRADE and notes the change is shared — other clones will pull it — without prescribing a role or telling you to stop; the developer decides). **(3)** `session-start.sh`/`.ps1` append a one-line, direction-aware drift heads-up to the context they already inject (riding the same path as the "N commits behind" notice). **All advisory — never blocks; fail-open** (missing stamp / unset HOME / unparseable version → silently nothing); the pin **can't lie** (written only after machinery is actually (re)written, gated on a `.claude/settings.json` sentinel, never on a skipped non-force rerun, never reached on a mid-copy abort). README documents the team-upgrade flow. Codex-reviewed (4 plan-review iterations to CLEAN — it caught the stamp-can-lie window, `-f` silently re-pinning, the PowerShell string-vs-numeric `5.50`/`5.9` ordering, and the CHANGELOG-parse echoing the heading on a non-match). New behavioral tests in `test-setup.sh` (pin + machine stamp + both-direction advisories + legacy-partial no-fabricate) and `test-session-start.sh` (both drift directions + numeric `5.9`/`5.50` ordering + equal/missing fail-open + compact-gating) + a `test-contracts.sh` parity contract; `lib.sh run_setup` now confines `HOME` to a scratch dir so the machine-stamp write never touches the real `~/.claude`. Designed via a 5-advisor `/council` (Contrarian OBJECTed that pure convention decays on teams → the detector is mandatory, not optional). Keeps committing `.claude/` (the team-standard model). 11-suite harness green.

## 5.50 — 2026-06-02

**Sharpen plan-stage severity: spec-loss omissions are P1, not P2.** At the plan-review gate (Gate 1), an omission that could cause the **wrong feature to be built** — missing required behavior, missing edge-case handling, a missing acceptance criterion needed to disambiguate implementation, or a missing test stub for a known-important behavior — is now explicitly a **P1**, not a P2. Rationale: implementation subagents build FROM the plan's task list + test stubs, so a plan gap propagates and the code-review gate (Gate 2) can only see code that is internally consistent with the _incomplete_ plan — plan-level spec-loss is invisible downstream. Pure wording / organization / maintainability smell stays P2. **This sharpens classification only — it does NOT relax the gate; the plan-review loop still exits only on no P0/P1/P2.** Added to `rules/workflow.md` (Plan review loop) + both commands' Phase 3.3 (Step B), pinned by a `test-contracts.sh` parity assertion that also guards the strict exit wording against accidental relaxation. Origin: a `/council` (5 advisors + Codex chairman) on whether to _relax_ Gate 1 to a P0/P1 exit to save the ~8-min P2-only confirmation round; the Contrarian objected (severity classification is unreliable exactly where it matters; relaxing the gate is a Goodhart target; Gate 2 is structurally blind to plan spec-loss). Verdict CHANGE-modified — and the maintainer chose to ship ONLY this rubric-sharpening half (pure upside, no gate relaxation, so none of the spec-loss-escape risk), deferring the exit-relaxation indefinitely. Docs + 1 contract assertion; 319 contracts + 31 lint green.

## 5.49 — 2026-06-01

**Make `/finish-branch` worktree-safe — stop `gh pr merge` erroring on "main already used by worktree".** Running `/finish-branch` from inside a worktree, the merge step used `gh pr merge --squash --delete-branch`. The `-d/--delete-branch` flag deletes the **local** branch, which forces `gh` to switch the current checkout off the head branch onto the base branch — and that fails with `fatal: 'main' is already used by worktree at <path>` whenever `main` is checked out in the primary worktree. The **server-side merge had already succeeded**, but the command exited non-zero and left the operator to clean up by hand (hit on both claude-codex-forge PR #836 and downstream PR #85). Fix: `commands/finish-branch.md` Phase 1.4 drops `--delete-branch` (`gh pr merge "$BRANCH_NAME" --squash`) — Phase 2 already removes the worktree, deletes the local branch, AND deletes the remote branch, so the flag was redundant as well as harmful — and adds explicit guidance to verify `state == MERGED` rather than retry if `gh` still prints a local git error. Second latent bug fixed in the same file (NO BUGS LEFT BEHIND): Phase 2.6 used `git push origin --delete … || echo …`, a **compound command containing `git push`** that the Forge's own `check-workflow-gates` hook blocks at runtime — de-chained into a separate `git ls-remote` existence check + a bare `git push origin --delete`, with an inline note that ship verbs must never be chained. Command-doc change only (no `setup.sh`/hook/code change; no `.ps1` twin — commands are platform-agnostic markdown). Full suite green (test-contracts 318, test-lint 31).

## 5.48 — 2026-06-01

**Stop `setup.sh --upgrade` nagging "run --migrate" forever after a migration already ran.** The continuity-split migration (`--migrate` / `-Migrate`) PRESERVES `CONTINUITY.md` byte-for-byte by design (it's idempotent via a `<!-- forge:migrated DATE -->` sentinel stamped into `CLAUDE.md`/`.claude/local/state.md`). But the upgrade banner + legacy-CONTINUITY prompt keyed only on `CONTINUITY.md` _existing_, so once a repo had migrated, every later `--upgrade` re-printed "run `./setup.sh --migrate`" — and running it is a no-op (sentinel → "already migrated, nothing modified"). The instruction was **unsatisfiable by its own terms** (confirmed live on a downstream project: sentinel dated 2026-04-28, still nagging). Fix: `setup.sh` + `setup.ps1` now detect the sentinel and, when present, drop the nag and point at removal instead. Three deliberate safety choices (mirrored across both installers, surfaced by Codex across the review loop): **(1)** gate on the sentinel in `CLAUDE.md` _only_ — the durable, git-committed bucket; a `state.md`-only marker (gitignored, recreated blank on a fresh clone) does NOT count, so a partial state falls through to the idempotent `--migrate` prompt rather than pointing at deletion; **(2)** the migrated FLAG keys on the bare prefix `<!-- forge:migrated` (byte-identical to the migrate helper's `SENTINEL_PREFIX`), so a date-less/space-less marker is still recognized and doesn't re-arm the nag; **(3)** the removal banner does NOT assert unconditional "safe to delete" — because `--migrate` can stamp the sentinel yet skip content (a custom `CLAUDE.md` with no `## Project Overview` keeps the Goal only in `CONTINUITY.md`), it says "remove it once you've confirmed its content landed," and a malformed/missing date is never spliced into the message (strict `YYYY-MM-DD` guard). TDD: `test-setup.sh` Test 8b (migrated → no nag), 8c (state.md-only partial → still prompts `--migrate`), 8d (prefix-only date-less → migrated, no garbage date); `test-contracts.sh` pins both banner variants, the `content landed` gating, the no-unconditional-"safe to delete" guard, the date-format guard, and a cross-file `SENTINEL_PREFIX` pin tying the installers to the migrate helper. Codex-reviewed (4 iterations to clean — it caught the partial-migration data-loss risk, PowerShell case-insensitivity, the malformed-date splice, and the prefix-only miss) + pr-review-toolkit (code-reviewer + silent-failure-hunter + pr-test-analyzer, all clean on the final pass) + `/simplify` (fixed comment rot). `setup.ps1` parity via source-string contracts (pwsh not installed locally — matches the repo's existing migrate-parity test pattern). Full suite green (804 across 11 suites; test-setup 155, test-contracts 318). Installer-message change only — no runtime app.

## 5.47 — 2026-06-01

**Stop `/codex` dumping multi-MB Codex stdout into Claude's context.** `codex exec [review]` streams a full transcript (banner + entire diff + reasoning) to stdout; the clean verdict is only the last message. The `/codex` Code Review / Design Review / General modes captured none of it specially and told Claude to "display output verbatim" — so Claude received megabytes (a user on a downstream project saw a 1.9 MB review) and had to hand-extract the verdict, the fragile pattern that previously caused a "Codex produced no analysis" field misreport. Fix: all three hermetic modes now use the **council two-file pattern** the council skill + Investigate mode already use — `--output-last-message /tmp/codex_response.txt` for the clean verdict **and** `> /tmp/codex_response_full.txt 2>&1` to send the transcript to a forensic log that never enters Claude's context; Step 3 reads the OLM file and only falls back to the forensic log if it's absent/empty (= Codex died mid-stream). Each block first truncates the OLM with `: > /tmp/codex_response.txt` (NOT `rm -f /tmp/...` — `check-bash-safety` blocks `rm -[rf]* /<abspath>` as root-targeting, which would block the command at runtime; a contract assertion now forbids the `rm -f` form). Quick-Reference rows updated to match; the Codex CLI prerequisite bumped to **v0.124.0+** (the floor for `--output-last-message` stability, openai/codex#4644). New `test-contracts.sh` assertions pin, per mode, the exact `--output-last-message /tmp/codex_response.txt` capture + the exact `> /tmp/codex_response_full.txt 2>&1` redirect + absence of the blocked `rm -f`. Codex-reviewed (4 iterations to clean — it caught that the OLM flag alone doesn't stop the stdout stream, a stale-OLM race, the prereq drift, and two contract-grep gaps) + pr-toolkit clean. Full suite 774 green. Prompt/contract change only — no runtime app, no setup change.

## 5.46 — 2026-06-01

**Add Developer Briefing + Developer Demo at the two human control gates** — so using the Forge feels like a dev team briefing and demoing to a product owner, not just producing checklists. (1) **Gate 1 — Developer Briefing:** `/new-feature` & `/fix-bug` (complex path) Phase 3.2 now append a lean `## Developer Briefing` to the plan file — plain-language intent, an **optional** Mermaid `flowchart` (optional because VS Code's built-in preview doesn't render Mermaid), a planned file-map, and key decisions, with every forward-looking claim labeled `[planned]`/`[inferred]`. (2) **Gate 2 — Developer Demo:** Phase 6.4 replaces the placeholder PR body with a structured Demo written via `gh pr create --body-file` — What changed / How it works + one Mermaid diagram / Code tour / **mechanically-generated** File map (`git diff --name-status` from a merge-base resolved by re-running `default-branch.sh` at PR time) / Verification / an **Evidence table citing a real `file:line` per diagram edge**. The Demo template is **inlined byte-identically** into both commands (not a separate `templates/` file — that wouldn't ship downstream), pinned by a new `test-contracts.sh` parity assertion, mirroring the DRIFT-PREFLIGHT pattern. Honesty is enforced by **review, not a hook** (council Option A): `commands/codex.md` + `rules/workflow.md` now make an unsupported/wrong Gate-2 diagram edge a **P1** finding (Gate-1 `planned`/`inferred` edges exempt); safe-Mermaid authoring rules are baked in (malformed Mermaid silently degrades to raw text on GitHub). Scoped to `/new-feature` + `/fix-bug` (quick-fix excluded). No new hook, no new shipped file, no `setup.sh`/`.ps1` change. Designed via Codex consult + 5-advisor council (chairman Codex; Contrarian's Demo-only-first preserved as minority report); the deferred file-exists/line-range hook has a recorded trigger ("build it when a hallucinated edge survives review"). Plan-reviewed (2 iters: Codex caught the downstream-shipping gap → inlining) + the feature's own PR carries the first real Developer Demo. Full template suite green.

## 5.45 — 2026-06-01

**Fix `setup.sh` / `setup.ps1` silently aborting when run in-place (forge dogfooding).** `copy_file` (and PowerShell `Copy-TemplateFile`) did a bare `cp`/`Copy-Item` with no same-file guard. Run in-place (`SCRIPT_DIR` == repo root, e.g. a maintainer dogfooding via `./setup.sh --upgrade` in the forge repo), the docs/adr seed copies resolve source and destination to the **same file** — `cp X X` errors "are identical" with a non-zero exit, and `set -e` (setup.sh:7) aborts the whole installer **before** the rules sync ever runs, so `rules/`/`commands/` never refresh into `.claude/`. Fix: a self-copy guard in the shared copy helper — bash `[[ -e "$dest" ]] && [[ "$src" -ef "$dest" ]]` (true inode identity), PowerShell `Resolve-Path … -ceq` (case-sensitive path identity; a true inode check needs PS 7.1+ `ResolveLinkTarget`, absent on the 5.1 floor per ADR 0002 — sufficient since the repo's copies are plain files). Placed before the force/exists branches so it short-circuits even under `-f`/`-Upgrade`. TDD: a regression test extracts the real `copy_file` and exercises a self-copy under `set -e` (failed before the guard, passes after); a `pwsh`-gated parity test covers `Copy-TemplateFile`. Codex-reviewed (2 iterations to clean) + pr-review-toolkit (1 P2 fixed: the PS guard had no test). Full suite 771 green (11 suites). Also documents the gotcha that piping a `set -e` script to `tail` masks the failing exit via `PIPESTATUS`.

## 5.44 — 2026-06-01

**Add a "Ground Your Claims" behavioral non-negotiable.** New rule requiring epistemic honesty: state what you verified vs. what you're inferring and say which, cite `file:line` before asserting about code, run behavior before claiming it works, and say "I haven't checked X" instead of guessing fluently — _"Confident guessing is a defect, the same caliber as a known bug left behind."_ Ships across its three copies, mirroring the existing **No Bugs Left Behind** pattern: a caps bullet in `rules/critical-rules.md` (sibling of `CHALLENGE ME` / `NO BUGS LEFT BEHIND`), a headline `## Ground Your Claims Policy` section in `CLAUDE.template.md`, and a `## Ground Your Claims` global default in `GLOBAL-CLAUDE.template.md`. A new `test-contracts.sh` parity contract binds the three copies on a case-insensitive title stem + the exact link phrase, so an edit to one fails CI until the others follow (the contract caught its own caps-vs-Title-Case bug on first run). Rationale, grounded in this session's research on evaluation-awareness / accountability framing: a prose rule is a **weak tier-1 lever** that decays in large context windows — its value is expectation-setting and giving the developer vocabulary to flag ungrounded answers; the durable enforcement remains the human + Codex review loop, not the line. Docs + 1 contract assertion; full template suite 775 green.

## 5.43 — 2026-05-28

**Close the workflow-gate integrity hole + fix 4 sibling bugs in `check-workflow-gates.{sh,ps1}`.** A docs-only checkpoint commit mid-workflow used to force marking the 4 ship gates `- [x] N/A`, which permanently satisfied them with nothing to re-open them — so the later real-code ship could pass with **no review evidence**. Fix: a **no-code carve-out** — a `git commit` that stages ONLY documentation skips the code-quality gates for that commit **without mutating `state.md`** (the boxes stay `- [ ]`, so the real-code commit and the push/PR gate still enforce). The docs predicate is path∩extension (curated doc filenames anywhere + prose extensions `.md/.mdx/.markdown/.rst` under a `docs/` dir); everything else is code (so this repo's own `commands/*.md`, `rules/*.md` stay gated). Fail-safe throughout: any non-doc path, or an `-a`/`--amend`/`-p`/`-i`/`-o`/interactive commit mode (whose content isn't in the staged diff) → enforce. Scoped to `git commit`; push/PR always enforce, and because state is never mutated, any commit-time under-gating is caught at push/PR. Sibling fixes: **(a)** PASS-before-N/A ordering so a stale `N/A:` line can't mask a real `(N iterations) — PASS` evidence requirement; **(b)** a malformed checked loop line (`- [x] Code review loop` with neither PASS nor N/A) now blocks instead of silently passing; **(c)** PowerShell E2E-scan parity (scoped to the `### Checklist` + anchored match, matching the `.sh`); **(d)** repo-context resolution via the trustworthy stdin `cwd` + `git rev-parse --show-toplevel` (worktree/subdir-correct) instead of the hook's raw process CWD — `-C` is no longer parsed from command text (unsafe to do with regex). Review hardening: command-separator normalization (real **and** literal `\n`/`\r`) runs before ship detection, so newline-separated ship chains in a single tool call are caught by the compound guard. Includes the companion anchored-unchecked-probe hotfix (PR #779). +24 `test-hooks.sh` assertions + 6 `test-contracts.sh` parity assertions; full suite 731 green. Codex-reviewed (5 iterations to CLEAN) + pr-review-toolkit (no P0/P1).

## 5.42 — 2026-05-27

**Document how `/codex` mode selection works** (FAQ developers were asking). Clarifies the premise: Codex doesn't pick the mode — Claude does, from your request. The hermetic modes (Code Review / Design Review / General) are keyword/context-routed; Investigate is **capability-routed, not keyword-triggered** (Claude enters it only when the task needs credentials / network / external systems / live data / execution, so a plain "review this" never silently escalates to live access). Improves existing docs only — adds a routing note above the `/codex` modes table in `docs/reference/commands.md` and expands the "How it triggers — and who chooses" section of `docs/explanation/codex-investigate.md`. No new files; docs-only.

## 5.41 — 2026-05-27

**Document autonomous goal mode and Codex Investigate mode as first-class features.** Both shipped (v5.29 / v5.40) but lived only in the version-history table — a reader of the README would never know they existed. Now surfaced as headline capabilities: two new **"What you get"** bullets, two **"How it works"** links, two **Documentation**-table rows, and two new explainer docs — `docs/explanation/autonomous-goal.md` (optional + PRD-gated; Council decides without intervention; PR creation is the one human gate; **watch-and-steer by typing in the prompt** in both `/goal` and manual modes; the developer owns a bulletproof PRD) and `docs/explanation/codex-investigate.md` (why review-mode Codex can't run queries; how Claude provisions it with live-system access; why it's safe — repo-confined sandbox, never `danger-full-access`, read-only, cross-verified; works inside `/goal`). `docs/reference/commands.md` gains a `/codex` modes table (incl. Investigate, previously undocumented) and an autonomous-`/goal` subsection. Docs-only release.

## 5.40 — 2026-05-27

**Add a Codex Investigate mode (`/codex` Section D) + `/council` live-state fact-finding.** Lets Claude provision Codex as a peer **investigator** with the project's real (read-only) credentials + network — so Codex can dig into live systems (DB / cloud / API) instead of reading code in a hermetic sandbox vacuum. Mechanism is project-agnostic: Claude equips Codex from whatever this repo already uses (MCP server, project CLI, or an `.env`-sourced runner). Three non-negotiable constraints: (1) **repo-confined Codex sandbox** (`--sandbox workspace-write` + `-C "$(pwd)"`, never `danger-full-access`) — the boundary is the sandbox, NOT prompt text, because Codex may be prompt-injected by the data it inspects; (2) **never prompt the user** — Claude provisions Codex from credentials it already holds (lateral, not a new escalation), so it runs autonomously inside a `/forge-goal` `/goal` session where `AskUserQuestion` is reserved solely for PR creation; (3) **read-only / never mutate** — investigation never changes things; mutation is implementation, routed through `/new-feature`/`/fix-bug`. Findings must be **independently cross-verified** by Claude (evidence packet → independent reproduction) before they are trusted. Gated by **capability-need, not task-type**. Decision recorded in ADR 0007 (which also indexes the previously-missing ADR 0006). Pure prompt change — no new machinery; reuses the gitignored in-repo write surface and the existing `.env` credential convention. Accepted residual for the single-user/local threat model: read-only + network + creds still carries credit-burn / prompt-injection-via-data / network exposure (Claude already carries the identical exposure).

## 5.39 — 2026-05-26

**Enforce per-iteration clean evidence for Plan review + Code review loops.** The `check-workflow-gates` PreToolUse hook now blocks ship actions when `- [x] Plan review loop (N iterations) — PASS` or `- [x] Code review loop (N iterations) — PASS` is checked in state.md without matching per-iter clean lines for iteration N. Plan review binds to plan-file sha256 (`plan_sha`); code review binds to current HEAD. **Codex is mandatory** (this repo is Claude × Codex dual-engine) — there is no codex-unavailable auto-escape; the only ship escape is an N/A justification on the loop line (`- [x] Plan review loop — N/A: <reason>`), mirroring the existing E2E `N/A:` gate and caught by a human at PR review. `build-evidence` does NOT count N/A as clean evidence, so a `/forge-goal` autonomous run cannot self-complete without real Codex evidence — if Codex is unavailable, `/goal` halts and a human takes over. Also hardens the hook: CRLF-encoded state.md no longer silently bypasses gates (strips `\r` before the `## Workflow` anchor; ships a `.gitattributes`), and compound ship commands (`git commit && git push`, including leading-nonship chains like `git status && git commit && git push`) are blocked so an unreviewed HEAD can't be shipped past the gate. `build-evidence` emits a new `plan_review_gate` field in FORGE_GOAL_EVIDENCE alongside the existing `reviewer_gate`, and the `/goal` completion predicate now requires `plan_review_gate.clean_same_iteration=true`. Closes the same-iteration-clean shortcut surfaced by the downstream v5.38 /goal run (iter-6 had 2 P1 still pending; agent ticked PASS and skipped iter-7).

## 5.38 — 2026-05-25 · Whole-UC NOT_USER_JOURNEY + stale-text cleanup

Codex final-pass on v5.34–v5.37 found one structural enforcement gap plus three stale-text sites. All addressed.

**Structural fix — NOT_USER_JOURNEY broadened to whole-UC shape.** Codex demonstrated a real escape route in v5.37: an old UC with a decent-looking Intent (e.g., "Customer creates an order through the API") could still slide through regression mode if its Steps are a single isolated call, Verification is bare status, and Persistence is N/A. The individual hard gates (`TOO_SHALLOW`, `THIN_VERIFICATION`, `MISSING_PERSISTENCE`) are skipped in regression to avoid retroactive breakage — but the _combination_ of all three is "this isn't a journey at all", and that signal should fire in every mode.

`agents/verify-e2e.md` judgment-call #7 now has TWO triggers:

- **(a) Intent shape** (existing) — RED FLAG on code-shaped Intent text.
- **(b) Whole-UC shape (NEW)** — RED FLAG when Steps are shallow AND Verification is bare AND Persistence is N/A or absent, all three together. Either trigger fires `NOT_USER_JOURNEY` in any mode (including regression/smoke). Includes a worked example showing the kind of UC this catches.

This is the structural enforcement that delivers Pablo's stated intent of v5.37: legacy code-shaped UCs SHOULD be surfaced by the regression suite so they get rewritten. Without the whole-UC trigger, only the most obviously code-shaped Intents got caught.

**Stale-text fixes (Codex final-pass):**

- **`rules/testing.md` Failure Classification table** — was out of sync, listing `FAIL_INVALID_USE_CASE` as having only `NOT_USER_JOURNEY` / `WRONG_INTERFACE`. Now enumerates all 9 reason codes, grouped into Hard-SHAPE reasons (skipped in regression by v5.35) and Judgment-call reasons (fire in all modes by design).
- **`rules/testing.md` NOT_USER_JOURNEY definition** — said the trigger included "no Persistence step", which contradicted the agent (missing persistence is `MISSING_PERSISTENCE`, a hard gate). Corrected.
- **`commands/fix-bug.md:819` simple-fix parenthetical** — still listed the old 6 fields. Now lists all 8 (Actor + Scenario + Interface + Intent + Setup + Steps + Verification + Persistence).

**Tests** — Contract 2f extended with 13 new assertions: rules/testing.md lists all 7 v5.34 reason codes by name + uses the Hard-SHAPE / Judgment-call bucket vocabulary; negative-guard ensures the stale "no Persistence step" wording can't drift back; verify-e2e.md states the whole-UC shape trigger + mode-by-design intent. **392 total** across 4 hot-path suites, 0 failed.

**What we deliberately did NOT do** from Codex's pass: the vocabulary-layering simplification (collapse mechanical/policy/hard-shape/judgment into 2 buckets instead of the current 4). Reshuffling would churn the same files we just stabilized; current layering is dense but defensible, and contract tests lock it.

## 5.37 — 2026-05-25 · Reframe: legacy-UC bounce-back is intentional design

Pablo's clarification on v5.36: the residual-risk framing ("NOT_USER_JOURNEY can still fire on legacy regression UCs — that's a side effect of v5.35's mode gating") undersells what's happening. The intent is the opposite of residual: when the regression suite encounters an old code-shaped UC, the journey-quality bounce-back **should** fire so the team can rewrite it to the new standard. The point of pulling forward old bad UCs is that they were testing the wrong thing all along.

**Changes (wording only, no behavior change):**

- **`commands/new-feature.md` + `commands/fix-bug.md` Phase 5.4b** — promoted the `FAIL_INVALID_USE_CASE` regression-mode entry from a one-liner to a two-bullet split. **Hard-SHAPE reasons** (skipped in regression by v5.35) and **Judgment-call reasons** (`NOT_USER_JOURNEY`, `WRONG_INTERFACE`) are now explicitly named buckets. The judgment-call bullet states bluntly: "**DO fire in regression mode by design**" — old bad UCs surfaced this way are real finds, not noise.
- **`agents/verify-e2e.md`** Step 2b — mirror note added below the v5.35 mode-gating paragraph: the judgment calls fire in `regression` and `smoke` modes by design (v5.37). Pre-valid bias still applies to borderline phrasing; blatantly code-shaped Intents still get classified `FAIL_INVALID_USE_CASE` in any mode.

**Tests:** Contract 2f updated to lock the new bucket vocabulary (`Hard-SHAPE reasons` / `Judgment-call reasons` / `DO fire in regression mode by design`). 6 assertions added, 378 total across 4 hot-path suites, 0 failed.

## 5.36 — 2026-05-25 · Codex review fixes to v5.34/v5.35

Codex assessment of v5.34 + v5.35 was mostly positive ("strong improvement, not a complete cure" — `927675b` and `6983a39` will materially move Pablo's user-journey-quality concern) but flagged five concrete fixes. All applied:

- **Stale 6-field intro lines.** Both commands had a now-contradictory sentence saying "Each UC must include **Intent**, **Interface**, **Setup**, **Steps**, **Verification**, and **Persistence**" — directly above the new 8-field required-shape checklist that added Actor + Scenario. Updated both intros to name all 8 fields.
- **"in this order" rigidity.** Dropped from both Phase 3.2b required-shape headings. Field order doesn't improve user-journey quality; it just creates formatting friction.
- **`Persistence: N/A` escape hatch.** Tightened in both `rules/testing.md` and `agents/verify-e2e.md` Step 2b to a narrow whitelist: only genuinely stateless outcomes (pure read-only query, idempotent stateless computation). Any UC whose Steps include create/update/delete/transition gets `MISSING_PERSISTENCE` regardless of justification text. Catches the "N/A — fix doesn't change state" / "N/A — this is a read endpoint" excuses Codex called out.
- **"Objective" claim softened.** Added a "Mechanical vs policy gates" note acknowledging that `SCENARIO_FLUFF`, `CHEAT_SETUP`, and the non-bare arm of `THIN_VERIFICATION` require judgment. They still block in feature mode (no functional change), but the docs no longer claim all hard gates are auto-detectable. Failure rationale must point at specific UC text, not a vibe.
- **Phase 5.4b regression-mode wording.** Both commands now say "hard SHAPE gates" (not "hard gates") and explicitly call out that `NOT_USER_JOURNEY` / `WRONG_INTERFACE` (judgment calls) still fire in regression mode. v5.35's mode-gating only protects against the new shape requirements, not the older journey-shape check.

**What we deliberately did NOT do** from Codex's review: chase the "lazy compliance loophole" further. An agent that writes `Scenario: They need to create an order and confirm it works` to satisfy the field requirement is hard to detect without crossing into parody. v5.34+v5.35+v5.36 is a 70% solution to the user-journey-quality problem; further hardening has diminishing returns.

**Files:**

- `rules/testing.md` — narrow Persistence: N/A whitelist with allowed/disallowed examples
- `agents/verify-e2e.md` — Mechanical vs policy gates note; narrow Persistence gate
- `commands/new-feature.md` + `commands/fix-bug.md` — 8-field intro lines, removed "in this order", Phase 5.4b says "hard SHAPE gates" and explicitly carves out the judgment-call reasons
- `tests/template/test-contracts.sh` — Contract 2f locks all 5 fixes. Updated v5.35 wording assertion ("rare in regression mode" instead of "should be rare"). **12 new assertions; 372 total.**

## 5.35 — 2026-05-25 · Step 2b hard gates gated to feature mode only

**Discovered immediately after v5.34 shipped.** v5.34's new hard gates (`MISSING_ACTOR`, `MISSING_SCENARIO`, `THIN_VERIFICATION`, etc.) were mode-agnostic. That retroactively breaks regression suites: any UC graduated under v5.31/v5.33 lacked the new `Actor:` / `Scenario:` fields, so the next regression run would mark all of them `FAIL_INVALID_USE_CASE` and block ship for purely historical reasons.

**Fix:** mirror v5.33's Step 2c gating. The hard gates run in `feature` mode only. In `regression` and `smoke` modes, hard-gate misses fall back to the prefer-valid bias used by the judgment calls. New UCs going through Phase 3.2b/6.2b authoring still get the strict shape because verify-e2e runs in `feature` mode at that point.

**Files:**

- `agents/verify-e2e.md` Step 2b — added "Mode gating for hard gates" paragraph + renamed the section header to `Hard gates (feature mode only, …)`.
- `commands/new-feature.md` + `commands/fix-bug.md` Phase 5.4b — verdict-handling blocks now reference `FAIL_INVALID_USE_CASE` with explicit "should be rare in regression mode" framing. If it does fire in regression, the message points to a graduation bug (a post-v5.34 UC checked into `tests/e2e/use-cases/` without the new shape) — fix the UC, not product code.
- `tests/template/test-contracts.sh` — new Contract 2e locks the mode-gating across all three files. 5 new assertions; **360 total** across 4 hot-path suites.

**Why no Codex review on this one:** Codex was attempted on the v5.34 commit but hit a network reconnect error mid-review and never returned a verdict. The trace before it died showed Codex was exploring the Phase 5.4b verdict-handling blocks — the very lines this commit fixes. Self-identified gap from the trace + applied Option A (feature-mode gating, the structural symmetry codex itself recommended in the v5.33 review of Step 2c).

## 5.34 — 2026-05-25 · E2E UC shape — Actor + Scenario + surface-specific Verification

**Surfaced by Pablo during ongoing /forge-goal soak.** Even with v5.31's smell test and v5.33's surface coverage audit, the agent kept drafting code-shaped UCs ("User creates a todo" / "POST /api/v1/orders returns 201"). Codex pinned the root cause: the rules said "be specific" but the canonical GOOD examples in `rules/testing.md` still modeled generic phrasing — and Step 2b's prefer-valid bias let borderline UCs slide. The model copies what the examples show, not what the prose argues for.

**Fix — required UC shape with hard gates** (Codex-revised plan, two iterations of pushback):

- **`rules/testing.md`** — UC template revised. Added two REQUIRED fields BEFORE Intent:
  - **Actor** — a specific role/situation (e.g., `Account admin with billing permissions`, `Visitor`, `Signed-in customer`, `API integrator`, `Operator from the CLI`). Bare `user` / `users` / `a user` is rejected as `MISSING_ACTOR`.
  - **Scenario** — 1-2 sentences with starting state + trigger + desired outcome. Must be traceable to a PRD persona / bug report / feature request. No age, city, hobbies, personality, or product-irrelevant filler. Biography fluff rejected as `SCENARIO_FLUFF`.
    Added surface-specific **Verification language rubric** (UI: sees/appears/shows; CLI: stdout shows/next invocation lists/exit code SUPPORTS outcome; API: receives/response includes/follow-up returns). Bare status code, bare exit code, or single element-visible check is rejected as `THIN_VERIFICATION`. Added Setup-cheat rule: Setup must NOT perform the action under test (rejected as `CHEAT_SETUP`). All three canonical GOOD examples (UI/API/CLI) rewritten end-to-end to model the new shape.

- **`agents/verify-e2e.md` Step 2b** — split into **hard gates** (objective shape requirements, no judgment bias: `MISSING_ACTOR`, `MISSING_SCENARIO`, `SCENARIO_FLUFF`, `CHEAT_SETUP`, `THIN_VERIFICATION`, `MISSING_PERSISTENCE`, `TOO_SHALLOW`) and **judgment calls** (prefer-valid bias preserved: `NOT_USER_JOURNEY` for borderline Intent wording, `WRONG_INTERFACE` for borderline surface mismatch). 7 new reason codes added to the classification.

- **`commands/new-feature.md` + `commands/fix-bug.md`** — Phase 3.2b inline checklist rewritten from prose smell test to the 8-field required UC shape. Both Phase 5.4 caller-handling blocks reference the full reason code set. Simple-fix Step 0 in fix-bug.md gets the same required-shape language.

**What we deliberately did NOT do** (per Codex's pushback on the original "ban bare 'user' / day-in-the-life paragraph" plan):

- **No mechanical bare-`user` ban** — folded into Actor validation as a sub-rule. "Bare actor identity" is what we reject; `Visitor`, `Signed-in member`, etc. are fine without naming a persona.
- **No "day-in-the-life paragraph"** — that framing invites biography-fluff parody. Codex's tighter "Scenario: 1-2 sentences, no fluff, traceable to PRD/bug/request" is what shipped.
- **No PRD persona carry-forward** — deferred; too brittle as a universal gate (not every flow goes through /prd:discuss).

**Architectural shifts:**

1. **Step 2b hard-gate vs judgment-call split** — missing fields are objective failures, not borderline. Only Intent wording and Interface selection retain the prefer-valid bias.
2. **Setup is no longer free real estate** — Setup that does the action under test counts as cheating; the UC is testing a read, not the journey it claims to test.
3. **Login is not part of every UC** — Setup declares the auth state and uses a sanctioned auth path; auth itself gets its own dedicated UCs. Stops every feature UC from re-testing login.

**New tests:** `tests/template/test-contracts.sh` gains Contract 2d — every new reason code (`MISSING_ACTOR`, `MISSING_SCENARIO`, `SCENARIO_FLUFF`, `CHEAT_SETUP`, `THIN_VERIFICATION`, `MISSING_PERSISTENCE`, `TOO_SHALLOW`) must be referenced in verify-e2e (producer) AND both command callers (consumer). Required field names + surface-specific Verification verbs locked in `rules/testing.md`. GOOD examples asserted to contain concrete Actor lines (not generic "User"). 34 new assertions; **355 total across 4 hot-path suites**.

**Files:**

- `rules/testing.md` — UC template revision, Verification rubric, three GOOD examples rewritten
- `agents/verify-e2e.md` — Step 2b hard-gate/judgment split, 7 new reason codes, UC1 + UC3 examples rewritten
- `commands/new-feature.md` — Phase 3.2b required-shape checklist, Phase 5.4 caller-handling reason codes
- `commands/fix-bug.md` — Phase 3.2b required-shape checklist, simple-fix Step 0 alignment, Phase 5.4 caller-handling reason codes
- `tests/template/test-contracts.sh` — Contract 2d (34 new assertions)
- `docs/CHANGELOG.md` + `README.md` — version bump 5.33 → 5.34

## 5.33 — 2026-05-18 · Multi-surface E2E coverage audit

**Surfaced during /forge-goal v1.0 soak in downstream portfolio-backtest.** At the PR-creation gate, the user asked the agent whether the E2E tests covered UI, CLI, AND API. The agent admitted: it had designed UI + API UCs and silently skipped CLI even though the project's `msai` CLI exposes the same portfolio capability area. The agent's logic was "no CLI changes in my diff" — a description of implementation scope, not user-facing scope.

The v5.31 feature-surface rule existed and was correct in principle, but didn't force the agent to think about EVERY surface the project exposes. v5.33 adds an explicit multi-surface audit at authoring time, and a backstop in verify-e2e.

**Fixes:**

- **`rules/testing.md`** — new "Multi-surface coverage" subsection. A feature touches a _capability area_; users reach it through any of the _surfaces_ the project exposes. UCs must cover every surface the user could use — not just the surface the implementation diff touched. Defines acceptable vs unacceptable N/A justifications. "No CLI changes in my diff" is the canonical disqualifying example.
- **`commands/new-feature.md` Phase 3.2b** + **`commands/fix-bug.md` Phase 3.2b + simple-fix Phase 5.4 Step 0** — REQUIRED **Surface coverage audit** checklist before writing UCs. Three steps: enumerate exposed interfaces from `CLAUDE.md ## E2E Configuration`, ask per-interface "is this feature's capability area reachable here?", and declare a **Surface coverage decision** sub-block in the plan listing every exposed interface as either `Covered` or `N/A — <substantive justification>`.
- **`agents/verify-e2e.md` Step 2c (new)** — backstop. After UC shape validation (Step 2b) and before health check (Step 3), enumerate exposed interfaces from `CLAUDE.md`, tally interfaces covered by UCs, recognize pre-justified `N/A` lines, and emit `SURFACE_COVERAGE_WARNING` for any gap. Soft warning — does not change the verdict, does not classify UCs. During an autonomous `/forge-goal` run, the agent treats the warning as a `/council` trigger.
- **Report template** — new `## Surface Coverage` section always present, populated from Step 2c. Lists what the project exposes, what UCs cover, pre-justified exclusions, and any warnings.

**New tests:** `tests/template/test-contracts.sh` gains Contract 2c — `SURFACE_COVERAGE_WARNING` keyword present in agent (producer); `Surface coverage decision` sub-block name + warning marker present in both command callers (consumers); "Multi-surface coverage" section + decision vocabulary present in `rules/testing.md`. Regression guard: the disqualifying phrase _"no CLI changes in my diff"_ must appear in both commands so future drift doesn't silently allow the bad pattern. 10 new assertions (213 total contract assertions passing).

**Why a soft warning, not a hard FAIL:** some features genuinely are single-surface (a visual element, an admin-only flow, a deferred-to-v2 escape hatch). A hard FAIL would be too aggressive. A soft warning lets the reviewer or `/council` make the call — and surfaces the question early enough to be answered before PR creation rather than after.

**Files:**

- `rules/testing.md` — Multi-surface coverage subsection
- `commands/new-feature.md` — Surface coverage audit step at Phase 3.2b
- `commands/fix-bug.md` — Surface coverage audit at Phase 3.2b + simple-fix Phase 5.4 Step 0
- `agents/verify-e2e.md` — Step 2c surface coverage check + `## Surface Coverage` report section
- `tests/template/test-contracts.sh` — Contract 2c (10 new assertions)
- `docs/CHANGELOG.md` + `README.md` — version bump 5.32 → 5.33

## 5.32 — 2026-05-18 · Worktree CWD fix + split build-evidence into its own Stop hook

**Surfaced during the downstream portfolio-backtest soak of /forge-goal v1.0.** Two coupled bugs:

1. **Worktree CWD bug.** Evidence JSON reported `session_nonce:null`, `phase:null`, `checklist_total:0` even though the worktree's state.md was correctly populated with an active `## /goal session`. Root cause: CC's Stop hook runs with CWD = `$CLAUDE_PROJECT_DIR` (which resolves to the PARENT project in worktree sessions, not the worktree). `build-evidence` read `.claude/local/state.md` relative to that CWD → wrong (or missing) state.md. Consequence: the PR-create authorization gate would NOT fire when the autonomous run reached `gh pr create` (it gates on a non-empty nonce in evidence). The agent would have opened a PR without the modal pause.

2. **Pre-PR Stop hook noise.** v5.30 only downgraded the CHANGELOG threshold gate to advisory when an OPEN PR existed. Pre-PR (where /forge-goal spends 90% of its time) still hit exit 2 → CC labeled the entire combined STDERR (build-evidence's evidence dump + check-state-updated's CHANGELOG nag) as "Stop hook error" → giant JSON dump flooded every Stop turn. The deferred "split build-evidence into its own Stop hook" refactor that v5.30 explicitly punted is now done.

**Fixes:**

- **`hooks/build-evidence.{sh,ps1}`** — registered as its **own** Stop hook entry in `settings.template.json` (BEFORE check-state-updated so the fingerprint side-channel file is written before stuck-detection reads it). Always exits 0 → its STDERR is rendered as informational `Ran stop hook` output, not labeled "error". Also: both scripts now parse `cwd` from the Stop hook stdin JSON and `cd` there at the top, fixing the worktree CWD bug. Fallback chain: `stdin.cwd` → `git rev-parse --show-toplevel` → current CWD.
- **`hooks/check-state-updated.{sh,ps1}`** — removed the inline call to build-evidence (it's now a separate hook). Added the same `cwd` parsing so stuck-detection reads/writes the worktree's `.claude/local/` not the main repo's. Comments updated to reflect the new architecture.
- **`settings/settings.template.json` + `settings-windows.template.json`** — Stop hook array now lists both build-evidence and check-state-updated commands in that order.
- **`scripts/merge-settings.py`** — added deep-merge for hook events. The old shallow merge skipped existing hook events entirely, so adding a new parallel command to an existing event (the v5.32 case) would never reach existing installs via `--upgrade`. New `merge_hook_event` rebuilds each matcher-block's hooks list **in template order**, picking up the user's version when present and inserting new template hooks at their template position. Preserves ordering invariants (critical for build-evidence-before-check-state-updated) AND any user-only customizations.

**New tests:**

- **`tests/template/test-hooks.sh`** — 2 new tests (5 new assertions): build-evidence reads state.md from `stdin.cwd` not its own CWD; check-state-updated stuck-detection accumulates in the worktree, not the main repo. Includes negative control proving the redirect actually happens.
- **`tests/template/test-contracts.sh`** — 4 new assertions: settings.template.json (and Windows mirror) register both hooks in the correct order (build-evidence first).
- **`tests/template/test-merge-settings.sh` (new file)** — 7 unit tests covering deep-merge: new command added to existing matcher-block in template order, idempotency (re-merge doesn't duplicate), new top-level event still added, new matcher-block appended, permissions arrays still merge.

**Architectural note:** The "merge inserts new hook in template position" behavior is what makes the v5.32 upgrade path safe. A user with the old `[check-state-updated]` Stop array gets `[build-evidence, check-state-updated]` after `--upgrade` — not `[check-state-updated, build-evidence]` (which would silently break stuck-detection because build-evidence's fingerprint side-channel wouldn't exist when stuck-check ran).

**Files:**

- `hooks/build-evidence.sh` + `.ps1` — stdin.cwd parse + chdir at top
- `hooks/check-state-updated.sh` + `.ps1` — removed inline build-evidence call + stdin.cwd parse
- `settings/settings.template.json` + `settings-windows.template.json` — two-Stop-hooks registration
- `scripts/merge-settings.py` — `merge_hook_event` deep-merge with template-order insertion
- `tests/template/test-hooks.sh` — worktree CWD tests
- `tests/template/test-contracts.sh` — Stop hook ordering contract
- `tests/template/test-merge-settings.sh` — new file, 7 unit tests
- `tests/template/run-all.sh` — registered the new suite
- `docs/CHANGELOG.md` + `README.md` — version bump 5.31 → 5.32

## 5.31 — 2026-05-18 · E2E user-journey enforcement

**Surfaced during /forge-goal v1.0 soak in a downstream project.** The agent was drafting E2E use cases that read like integration tests ("POST /api/users returns 201") instead of user journeys ("Customer places an order and finds it in their history"). Cause: the rules defined the required fields and listed anti-patterns but provided no positive worked example to pattern-match against; interface selection was driven by project type instead of by what the user actually touches for the feature; and the verify-e2e agent executed whatever it was handed without bouncing back ill-shaped UCs.

**Fix shape** (validated by Codex design review before implementation):

- **`rules/testing.md`** — added a "GOOD vs BAD use cases" section with canonical worked examples per UI / API / CLI. Strengthened the Intent field with a smell test ("If you cannot describe the Intent to a non-developer in one sentence without naming endpoints, code, tables, components, or other internal terms, it is not a user journey"). Replaced the project-type-driven interface matrix with a two-step **feature-surface-driven** model: `CLAUDE.md ## E2E Configuration` is the capability envelope (which interfaces exist); the feature determines which surface(s) the user actually touches. Added Codex's pushback: internal endpoints backing a UI page get a UI UC, not an API UC — endpoint contract coverage is integration-test territory. Added `FAIL_INVALID_USE_CASE` row to the failure classification table.
- **`rules/critical-rules.md`** — updated the E2E line to reflect the user-journey requirement and feature-surface interface rule. The old text repeated the now-superseded project-type matrix.
- **`commands/new-feature.md` Phase 3.2b** + **`commands/fix-bug.md` Phase 3.2b + simple-fix Phase 5.4 Step 0** — embed the 4-point smell test inline (Intent describable in one sentence, multiple actions, user-visible Verification, correct Interface). Replaced project-type bullet list with a feature-shape → interface table. Phase 5.4 caller handling extended to recognize `FAIL_INVALID_USE_CASE` and route it to "rewrite the UC, do not change product code".
- **`agents/verify-e2e.md`** — added **Step 2b: Validate use-case shape** between Load use cases (Step 2) and Health check (Step 3), so invalid UCs are caught BEFORE a server is even probed. New per-UC classification `FAIL_INVALID_USE_CASE` with sub-reasons `NOT_USER_JOURNEY` and `WRONG_INTERFACE`. Top-level `VERDICT:` enum unchanged (still `PASS | FAIL | PARTIAL`); invalid UCs map to `FAIL` with a "test-design failure, not a product bug" note in Verdict Reasoning. Report template gains a UC3 example showing the new classification with rationale + suggested rewrite.
- **`tests/template/test-contracts.sh`** — new Contract 2b: per-UC `FAIL_*` classifications listed in `verify-e2e.md`'s "Classification rules" must be handled in both `new-feature.md` and `fix-bug.md` (forward + reverse check). 10 new assertions (199 total contract assertions passing).

**Files changed:**

- `rules/testing.md` — GOOD/BAD examples + smell test + feature-surface interface model + `FAIL_INVALID_USE_CASE` row
- `rules/critical-rules.md` — E2E line rewritten
- `commands/new-feature.md` — Phase 3.2b smell test + interface table; Phase 5.4 verdict handling
- `commands/fix-bug.md` — Phase 3.2b smell test + interface table; simple-fix Step 0; Phase 5.4 verdict handling
- `agents/verify-e2e.md` — Step 2b validation + new classification + verdict mapping + report template update
- `tests/template/test-contracts.sh` — Contract 2b (per-UC classification handling)
- `docs/CHANGELOG.md` + `README.md` — version bump 5.30 → 5.31

## 5.30 — 2026-05-18 · Fix: Stop-hook "error" framing during /forge-goal soak

**Surfaced during soak of /forge-goal v1.0 in a downstream project.** Every Stop turn after PR creation printed the FORGE*GOAL_EVIDENCE JSON dump prefixed with "Stop hook error" because `check-state-updated.{sh,ps1}` invokes `build-evidence.{sh,ps1}` inline (shared STDERR) and then hit exit 2 on the CHANGELOG threshold gate. The exit-2 caused Claude Code to label the \_entire* combined STDERR — evidence + reminder — as an error from the calling hook.

**Fix:** when an OPEN PR already exists for the current branch, the CHANGELOG gate downgrades from blocking (exit 2) to advisory (exit 0). Rationale: pre-PR-create the block is correct (force CHANGELOG before opening PR), but once a PR is open the human reviewer carries the signal — per-turn blocking during CI wait is just noise, and exit 0 removes the "Stop hook error" framing so the evidence dump collapses behind ctrl+o.

**Also fixed:** wording — "files changed this session" → "files changed on branch vs `<default-branch>`". The count is committed + uncommitted diff vs the merge-base, not files-this-turn; the old wording suggested otherwise.

**Files:**

- `hooks/check-state-updated.sh` + `hooks/check-state-updated.ps1` — open-PR detection via `gh pr view --json state -q .state` (best-effort, no-gh → preserve original block); exit-2 → exit-0 + advisory when PR is OPEN; wording correction.
- `tests/template/test-hooks.sh` — new test 15b ("open PR → exit 0 advisory") using a path-shimmed `gh` stub. Test 15 extended to assert the new "on branch vs master" wording.

**Not changed:** `build-evidence` still writes evidence to STDERR (Layer 1 design). The split-evidence-into-own-Stop-hook refactor was considered and deferred — too invasive for a hot-path soak fix.

## 5.29 — 2026-05-16 · `/forge-goal` autonomous PRD-to-PR-ready workflow

**Why this exists:** Manual phase-by-phase shepherding through `/new-feature` and `/fix-bug` was the babysitting tax. `/forge-goal` lets the user type ONE command after PRD approval (or plan approval for bug fixes) and the agent autonomously drives plan → plan-review → implement → code-review → E2E → PR-ready, surfacing council for non-PR judgment moments and pausing only at PR creation.

**Capability:** After the gate checkpoint passes, the workflow command generates a session nonce, writes `## /goal session` to state.md, and prints a `/goal` command. The user types it; the agent enters autonomous mode. Stops at the PR-creation gate (AskUserQuestion modal + hook-enforced authorization signal in state.md) and at council-resolved decisions.

**Checkpoint placement:** `/new-feature` places the checkpoint at PRD-complete (after Phase 1, before Phase 2 Research). `/fix-bug` places it at Plan-Approved (after Phase 3.3 Plan Review Loop, before Phase 4 Execute) — because `/fix-bug` has no PRD phase. Simple fixes (1-2 files skipping Phase 3) are not eligible for the autonomous loop.

**New (Layer 1):**

- `hooks/build-evidence.{sh,ps1}` — read-only evidence emitter. Parses state.md, queries git/`gh pr view`/E2E reports, emits unified JSON between `FORGE_GOAL_EVIDENCE_BEGIN/END` markers. Computes `pr_ready`, deterministic `progress_fingerprint` (SHA256, CRLF-normalized, ordered, ASCII US delimiter).

**New (Layer 2):**

- `commands/new-feature.md` — PRD-Complete Checkpoint prints the `/goal` command; REPLACE semantics for `/goal session` and `## PR authorization`; PR-create AskUserQuestion modal documented; `all_gates_green` excluded from condition (post-PR checklist items are structurally unclearable while PR is open).
- `commands/fix-bug.md` — Plan-Approved Checkpoint at Phase 3→4 boundary; bug-fix-specific wording throughout; same REPLACE semantics and `all_gates_green` exclusion.
- `rules/workflow.md` — "Council During `/forge-goal`" trigger rule (route non-PR doubts to `/council`, leave reviewer-loop iterations as today).
- `state.template.md` — conventions for `## /goal session` (format documentation, no empty instance), `## PR authorization`, reviewer-iteration head-SHA labels, REPLACE semantics, and the non-empty-nonce "active" definition.

**Fixed (Layer 1):**

- `hooks/check-state-updated.{sh,ps1}` — invokes `build-evidence` BEFORE the `stop_hook_active` early-return. Previously the early-return suppressed evidence emission inside active `/goal` loops.

**Extended (Layer 2):**

- `hooks/check-workflow-gates.{sh,ps1}` — PR-create authorization guard. Blocks `gh pr create` during an active `/forge-goal` session unless `## PR authorization` matches the session nonce AND current HEAD SHA. "Active" = non-empty nonce. LAST-line defense for stale-duplicate state.md.
- `hooks/check-state-updated.{sh,ps1}` — stuck-detection soft warning. After 5 consecutive turns with identical `progress_fingerprint`, emits `FORGE_GOAL_STUCK_WARNING` to STDERR (informational, no abort).

**New tests:** `tests/template/test-build-evidence.sh` (35 assertions, Layer 1), 10 new test blocks in `test-hooks.sh` (6 PR-create guard + 4 stuck-detection), 8 new contracts in `test-contracts.sh` (Layer 1 + Layer 2, including fixture-based runtime parity tests for Bash vs PS guards).

**Architecture trace:** Native Anthropic `/goal` (CC 2.1.139+) drives the loop; forge supplies the evidence the verifier reads. State.md is the single source of truth (no sidecar state files). See `docs/plans/2026-05-14-forge-goal-design.md` and `docs/plans/2026-05-13-forge-goal-experiments.md`.

**Files:**

- `hooks/build-evidence.sh` + `hooks/build-evidence.ps1` — new (Layer 1 evidence primitive)
- `hooks/check-state-updated.sh` + `hooks/check-state-updated.ps1` — ordering fix (Layer 1) + stuck-detection (Layer 2)
- `hooks/check-workflow-gates.sh` + `hooks/check-workflow-gates.ps1` — PR-create authorization guard (Layer 2)
- `commands/new-feature.md` — PRD-Complete Checkpoint (Layer 2)
- `commands/fix-bug.md` — Plan-Approved Checkpoint (Layer 2)
- `rules/workflow.md` — council-during-`/forge-goal` trigger rule (Layer 2)
- `state.template.md` — `/goal session` + PR authorization + reviewer-iteration conventions (Layer 2)
- `tests/template/test-build-evidence.sh` — 35 new assertions (Layer 1)
- `tests/template/test-hooks.sh` — 10 new test blocks (Layer 2)
- `tests/template/test-contracts.sh` — FORGE_GOAL_EVIDENCE + 8 new Layer 2 contracts
- `setup.sh` + `setup.ps1` — install `build-evidence.{sh,ps1}` to downstream `.claude/hooks/`
- `docs/CHANGELOG.md` + `README.md` — version bump 5.27 → 5.29 (Layer 1 deferred; ships unified)

**Existing installs:** run `./setup.sh --upgrade` from your Forge clone to pick up all new scripts and updated templates.

## 5.27 — 2026-05-12 · `/council` chairman output reliability (`--output-last-message`)

**Bug:** When `/council` ran the chairman call, `codex exec` dumped everything to stdout — the CLI banner, the entire 16KB+ prompt echoed back, the `codex` marker, the response, and a `tokens used` footer. The skill said "Display the chairman's output VERBATIM" but never told Claude HOW to extract the response from that verbose capture. Claude improvised with ad-hoc `tail`/`grep`/`sed` patterns. When extraction failed it reported "Codex chairman exited without producing analysis on both attempts" — even when the verdict was sitting cleanly in the file, fully structured. Field-confirmed today: a single `/council` session in `a downstream project` produced 21KB and 4.3KB chairman responses (both with complete `## Council Verdict` / `### Minority Report` sections) and both were narrated as failures.

**Root cause:** parsing fragility, not a codex bug. The codex CLI has shipped `--output-last-message <FILE>` since [PR #4644](https://github.com/openai/codex/pull/4644) (2025-10-03, stable in 0.124+). The flag writes ONLY the assistant's final message — no banner, no prompt echo, no markers, no footer. The skill simply wasn't using it.

**The fix:** add `--output-last-message /tmp/council_<role>_response.txt` to all four codex invocations in `skills/council/references/peer-review-protocol.md` (Codex advisor, Chairman, Contrarian gate). Keep the existing `> /tmp/council_<role>.txt 2>&1` redirect as a forensic full-log capture. `SKILL.template.md` Step 5 now instructs Claude to read the verdict from the OLM file first, with the full log as a diagnostic fallback when the OLM file is missing or empty.

**Two-file pattern (per codex call):**

- `<role>_response.txt` — written only at clean shutdown by `--output-last-message`; contains JUST the assistant text. Read this for the verdict.
- `<role>.txt` — full stdout+stderr capture; contains banner + prompt echo + everything codex printed + any shim/error diagnostics before exit. Read this when the response file is missing or 0-byte to distinguish "codex failed mid-stream" from "codex succeeded but my parser was wrong" — the exact misread that motivated this PR.

**Empirically verified:** ran the patched dispatch through the PTY shim against codex 0.125.0. Prompt: "Say only the word HELLO and nothing else." Response file = 5 bytes containing `HELLO`. Full log = 513 bytes containing banner + prompt echo + response + `tokens used` footer. Direct codex (no shim) hung forever on no-TTY (`"Reading additional input from stdin..."`), confirming the PTY shim is still load-bearing — this fix is additive, not a shim replacement. Retirement canary for codex 0.129+ unchanged (2026-05-21).

**Failure-mode contract** (encoded in `peer-review-protocol.md` "Output Capture" section):

- Response file non-empty → codex succeeded; use the text verbatim.
- Response file missing or empty → codex did NOT reach clean shutdown. Quote the relevant excerpt from the full log (look for the `codex` marker, partial response sections, or `codex-pty:`-prefixed shim errors) and surface it to the user. Do NOT silently fall back to chairman-less mode without showing them what codex actually said.

**Files:**

- `skills/council/references/peer-review-protocol.md` — new "Output Capture" section explaining the two-file pattern once; `--output-last-message` + stdout redirect added to all 3 code blocks (Codex advisor, chairman, contrarian gate).
- `skills/council/SKILL.template.md` — Step 5 instructs Claude to read response from OLM file with full-log fallback for forensics; documents the new failure-mode messaging.
- `tests/template/test-contracts.sh` — new contract assert: `peer-review-protocol.md` must reference `--output-last-message`.
- `docs/CHANGELOG.md` + `README.md` — version bump 5.26 → 5.27.

**Existing installs:** run `./setup.sh --upgrade` from your Forge clone to pick up the updated council skill. No code changes; the user-visible behavior change is that `/council` failure narration becomes accurate — no more false "exited without producing analysis" when codex actually succeeded.

## 5.26 — 2026-05-10 · Database migration discipline rule (additive-only + expand-contract)

`rules/database.md` had no migration guidance — a real gap for any team running rolling deploys with image rollback. Surfaced when `a downstream project` codified its own deploy-pipeline-specific version and the question came up: "is this generally applicable?" Yes — it's the standard production-hygiene pattern (any team whose deploy pipeline rolls back image SHAs but not DB schema wants additive-only migrations so old code can talk to the newer schema after a rollback).

**What's new in `rules/database.md`:**

- "Migrations — additive-only discipline" section with the ✅/❌ patterns matrix (ADD column/table/index/nullable FK = safe; DROP/RENAME/NOT-NULL-without-backfill/type-narrowing = unsafe).
- The 3-release expand-contract pattern for destructive changes (Expand → Backfill+cutover → Contract).
- Escape hatch language for genuine emergencies: coordinate with team, disable auto-rollback for that deploy, treat as one-way with a maintenance window.
- Rule #5 added to the numbered rules list: `ALWAYS write additive-only migrations — use expand-contract for destructive changes`.

**Files:**

- `rules/database.md` — new "Migrations" section + new rule #5; existing rules renumbered 6→9.
- `docs/CHANGELOG.md` + `README.md` — version bump 5.25 → 5.26.

**Existing installs:** run `./setup.sh --upgrade` from your Forge clone to pick up the updated rule. No code changes; no behavior changes; just guidance Claude (and humans) will read when designing migrations.

## 5.25 — 2026-05-10 · Diagnose downstream-gitignored `.claude/` in STATE-INIT

When a downstream project gitignores `.claude/` wholesale (instead of only `.claude/local/` per Forge convention), `/new-feature` and `/fix-bug` create worktrees based on `origin/<default-branch>` that don't have any Forge files (no template, no hooks, no rules in the worktree's tracked tree). The STATE-INIT block emitted `STATE_TEMPLATE_NOT_FOUND_AT:<path>` with remediation "re-run `setup.sh --upgrade`" — but setup writes to the parent's working tree, which still won't propagate to the worktree branch under the same gitignore rule. Field-confirmed in `a downstream project` (`.gitignore:2` had `.claude/` from initial commit, pre-Forge adoption); the agent improvised an off-script `cp -R .claude/` from the parent into the worktree to recover.

**Root cause:** STATE-INIT only checked the worktree path for the template, then fell through to a generic "missing template" message that pointed at the wrong fix.

**The fix:** STATE-INIT now resolves the parent working tree via `git rev-parse --git-common-dir` (relative `.git` in main repo, absolute path to main's `.git` from a worktree — strip `/.git` only when absolute) and inspects the parent's `.gitignore`. If a bare `.claude/` line is present, it emits a new sentinel `STATE_TEMPLATE_DOWNSTREAM_GITIGNORED:<parent_root>` with the correct remediation: edit `.gitignore` to keep only `.claude/local/`, then `git add .gitignore .claude/ && git commit && git push`, then `git fetch && git rebase` from inside the worktree, then retry. Don't `cp -R` from the parent — that masks the misconfiguration and other Forge surfaces (hooks paths in `settings.json`, `default-branch.sh` lookup, workflow-gate hook reading `.claude/local/state.md`) still won't reach the worktree's tracked tree.

**Codex independent investigation** confirmed the diagnosis and recommended option C (loud preflight with correct remediation message) over option B (auto-mirror the parent's `.claude/` into the worktree): auto-mirror would silently paper over the contract violation while leaving ~6 other surfaces silently broken at downstream-PR-review time.

**Bonus fix — AC-2e false positive:** the Step 2b prose-scanning regex (`tests/template/test-contracts.sh`) for "redirect to .claude/" was missing the `(^|[[:space:]])` anchor that its sibling cp/mv and sed regexes have. As a result, any literal `>` in prose (e.g. inside `<placeholder>` syntax) followed eventually by `.claude/` on the same line falsely matched. Tightened all three call sites (AC-2b shell-block scan, AC-2c self-test, AC-2e prose scan) to use the anchored form, and added AC-2d — a negative self-test that asserts known-good `<placeholder>` prose patterns are NOT matched. AC-2c still passes its 16 synthetic positives.

**Files:**

- `commands/new-feature.md`, `commands/fix-bug.md` — STATE-INIT block adds parent-root resolution + `.gitignore` detection + new sentinel branch (block remains byte-identical between the two files); Step 2b prose adds bullet for the new sentinel with the structural fix.
- `tests/template/test-contracts.sh` — three redirect regexes anchored consistently; AC-2d negative-test added with 2 false-positive fixtures.
- `docs/CHANGELOG.md` + `README.md` — version bump 5.24 → 5.25.

**Existing installs:** run `./setup.sh --upgrade` from your Forge checkout to pick up the updated commands. Restart Claude Code afterward — slash-command definitions reload at session start. **If your downstream `.gitignore` has a bare `.claude/` line** (deviating from Forge convention), fix that next: replace with `.claude/local/`, `git add .claude/ .mcp.json`, commit, push.

## 5.24 — 2026-05-09 · State-init via Write tool — zero prompts on `/new-feature` & `/fix-bug`

`/new-feature` and `/fix-bug` were prompting users for permission on `cp` commands writing to `.claude/local/state.md` — both the script-level `cp` on first init AND agent-improvised `cp main_state worktree_state` on every state write. Field-confirmed in `a downstream project`.

**Root cause:** Claude Code's built-in heuristic prompts on **any Bash command** writing under `.claude/`, regardless of `permissions.allow`. The v5.21 PermissionRequest hook only matches `Write|Edit` (structured tools), not `Bash`. So `cp template .claude/local/state.md` always asks; the structured `Write` tool to the same path doesn't.

**The fix:** workflow text only — no hook changes, no settings changes, no `.ps1` parity work. The STATE-INIT bash block in `commands/new-feature.md` and `commands/fix-bug.md` is now **truly read-only**: it locates the template and emits one of three sentinels (`STATE_EXISTS`, `STATE_NEEDS_INIT_FROM:<path>`, `STATE_TEMPLATE_NOT_FOUND_AT:<path>`). The agent then uses the **Read** tool on the template + the **Write** tool on `.claude/local/state.md`. Write creates the missing `.claude/local/` parent directory in the same call — empirically verified ([ADR 0006](adr/0006-write-tool-creates-missing-parents.md)) — and is auto-approved by the v5.21 hook on `.claude/local/**`. Net: from "every cp prompts on every state write" to **zero prompts on the state-init path**.

**Codex-validated approach (against [Anthropic permissions docs](https://code.claude.com/docs/en/permissions)):**

- Anthropic's docs warn that Bash patterns trying to constrain command arguments are fragile. Their recommended mitigation for `.claude/`-write scenarios is the structured Write/Edit tool path, not Bash.
- Adding a Bash auto-approve hook for `.claude/local/**` would walk into the parsing pitfalls Anthropic flags (compound commands, redirects, variables, command substitution, symlinks). Out of scope for this fix.
- The workflow-text fix has no security trade-off: failure mode is "extra prompt", not a bypass.

**Engineering Council process:** the branch went through 5 Codex review iterations + a 5-advisor council to land the final shape. Earlier iterations retained a defensive `mkdir -p .claude/local` based on the assumption that the Write tool wouldn't reliably create parent directories — Codex Contrarian objected that this premise was unproven and was being locked in by tests. The council voted to ship a partial fix; before merging, ran the spike Codex Hawk requested ([ADR 0006](adr/0006-write-tool-creates-missing-parents.md) — fresh-worktree Write to `.claude/local/state.md` with no parent present, on Claude Code 2.1.138 / macOS 26.2). The Write tool created both parent directories and the file in one call. Result: dropped `mkdir`, simplified the contract tests, and shipped a true zero-prompt fix instead of the partial one. The Contrarian was right.

**Locked in by contract test:** `tests/template/test-contracts.sh` now asserts the STATE-INIT block contains **zero** Bash writes under `.claude/` (cp/mv/ln/install/dd/touch/tee/rm/rmdir/mkdir/sed-i/redirects, all banned). Re-introducing any of them resurrects the permission prompt this fix was added to remove. Self-test (AC-2c) feeds 16 synthetic violations to the detector and asserts each matches.

**Files:**

- `commands/new-feature.md`, `commands/fix-bug.md` — STATE-INIT block restructured (truly read-only steps 2a / 2b / 2c). Block remains byte-identical between the two files (existing AC-2 contract).
- `tests/template/test-contracts.sh` — AC-2b (no Bash writes under .claude/), AC-2c (16-violation self-test), AC-2e (Step 2b prose contract). Joins shell line continuations before grep'ing.
- `docs/adr/0006-write-tool-creates-missing-parents.md` (new) — captured spike evidence with version anchor.
- `docs/CHANGELOG.md` + `README.md` — version bump 5.23 → 5.24.

**Existing installs:** run `./setup.sh --upgrade` from your Forge checkout to pick up the updated commands. Restart Claude Code afterward — slash-command definitions reload at session start.

## 5.23 — 2026-05-07 · Switch superpowers identity to `@claude-plugins-official`

Forge had been pinning `superpowers@superpowers-marketplace` (the community marketplace by [obra](https://github.com/obra/superpowers-marketplace)). It works, but it requires `/plugin marketplace add obra/superpowers-marketplace` as a prerequisite — a step that wasn't documented in `commands/new-feature.md`'s Required Plugins section. As of 2026-01-15 ([anthropics/claude-plugins-official PR #148](https://github.com/anthropics/claude-plugins-official/pull/148)) the same plugin is published in Anthropic's official marketplace as `superpowers@claude-plugins-official` — installable in one step.

**Operational reason for the switch**: [obra/superpowers-marketplace#11](https://github.com/obra/superpowers-marketplace/issues/11) documents an upstream Claude Code installer bug — when the same plugin name lives in both marketplaces, Claude Code's matcher uses name only, ignoring the marketplace qualifier. Field-confirmed in `a downstream project`: settings.json had `enabledPlugins: { "superpowers@superpowers-marketplace": true }` while user-scope `installed_plugins.json` had `superpowers@claude-plugins-official`. Settings flag points at one identity, install record has the other — the `Skill` tool can't bridge them, so `/superpowers:writing-plans` returns "Unknown skill" despite settings appearing correct.

**What changed (9 files, mechanical)**:

- `settings/settings.template.json` + `settings-windows.template.json` — `enabledPlugins` flag flipped to the official identity
- `commands/new-feature.md` + `commands/fix-bug.md` — Required Plugins tables and JSON examples updated
- `docs/troubleshooting.md` — 3 references in the plugin-loading section
- `docs/getting-started.md` — install instruction simplified to one line; added explainer about why we picked official over community
- `setup.sh` + `setup.ps1` — final-summary install instruction now drops the `marketplace add` prerequisite line
- `README.md` — Quick Start step 5 same simplification

**No functional loss** — same Superpowers framework, same skills, same maintainer (obra). Just a different marketplace registration.

**Existing installs running `./setup.sh --upgrade`**: `merge-settings.py` is add-only, so both `superpowers@claude-plugins-official: true` and any pre-existing `superpowers@superpowers-marketplace: true` will coexist in `enabledPlugins`. Harmless — Claude Code will resolve whichever identity is installed. Users can manually drop the old flag after they confirm the new identity works.

## 5.22 — 2026-05-07 · Codex PTY shim — work around openai/codex#19945

`codex exec` silently exits with empty stdout (exit 0, zero bytes) when run with stdio detached from a controlling TTY AND a non-trivial prompt — exactly the conditions Claude Code's Bash tool creates every time the Forge invokes `/codex` or `/council`. The bug was [introduced in codex 0.124.0](https://github.com/openai/codex/issues/19945) (last unaffected: 0.123.0), still present in 0.125.0 / 0.128.0, and has no upstream fix as of 2026-05-07. The intermittent rate is ~30% on 0.125.0 — single-shot reproducers are unreliable, but the cumulative effect is that virtually every `/council` fan-out (3–5 parallel codex calls) hits the bug at least once.

Field reports describe 10–17 minute hangs on long audit prompts, ending in `kill` exit-144. The Forge memory previously attributed the symptom to "long prompt overload"; that was incomplete — prompt length is one of two triggers, not the trigger.

**The fix: a cross-platform PTY shim** at `.claude/hooks/lib/codex-pty.sh` (Unix) and `codex-pty.ps1` (Windows). All `codex exec` invocations across `/codex` and `/council` now route through the shim, which allocates a pseudo-terminal so codex sees `isatty(stdin/out) == true` and produces real output.

**Unix path:** `python3` + a lightweight helper script (`codex-pty-helper.py`) using `pty.fork()` + `waitpid(WNOHANG)` polling. We can't use BSD `script(1)` because it requires a parent TTY (`tcgetattr` on parent stdin) which Claude Code's Bash tool — running with stdin connected to a Unix domain socket — does not have. We can't use Python's `pty.spawn()` either: the 3.9 stdlib version hangs on macOS after the child exits because the parent's `select()` loop blocks on a `master_fd` that never reports EOF. The explicit waitpid-based helper sidesteps both problems.

**Windows path:** detect-then-bypass. PS 7+ with non-redirected stdio uses ConPTY natively (no shim needed). Redirected stdio probes `winpty.exe` (PATH first, then Git for Windows install paths). WSL is opt-in via `CLAUDE_FORGE_CODEX_PTY_VIA_WSL=1`. Last resort: direct invoke with stderr warning. Per the research brief, #19945 has zero confirmed Windows reproductions — the .ps1 shim exists primarily for ADR 0005 platform parity.

**Opt-out** via `CLAUDE_FORGE_CODEX_PTY_BYPASS=1` (mirrors the v5.21 PR #592 pattern). Useful when upstream is confirmed fixed, or when an EDR / corporate sandbox blocks PTY allocation.

**Iterations during review (4 commits squashed at merge):**

- **iter-1** (`6443abb`): main shim + tests + callsite migration in `commands/codex.md` and `skills/council/*`
- **iter-2** (`ff4489c`): cancellation signal forwarding. Without explicit handlers, parent SIGINT was silently absorbed by the helper's `except OSError: continue` clause (which catches `InterruptedError`), and codex would run to natural completion instead of canceling. Fixed: parent installs `_forward_signal` handler for SIGINT/SIGTERM/SIGHUP that does `os.kill(child_pid, signum)`; child resets these signals to `SIG_DFL` before `execvp` so they aren't inherited as `SIG_IGN` from bash's POSIX-mandated backgrounded-process behavior.
- **iter-3** (`9859abb`): busy-loop fix. The iter-2 stdin-EOF handling did `dup2(/dev/null, 0)` expecting `select()` to stop waking on fd 0. Empirically reproduced by the Engineering Council's Contrarian and Maintainer (independently): `python3 helper /bin/sleep 2 </dev/null` consumed ~2 CPU-seconds because `/dev/null` is always selectable. Fixed: track `stdin_open` flag, drop fd 0 from the select set after EOF.
- **iter-3+1** (`17a3a97`): EOT propagation. The iter-3 fix stopped the parent from polling fd 0, but never told the child the input had ended — children that read stdin (e.g., `/bin/cat` with piped input) hung forever. **Caught by codex itself** reviewing the helper through the shim during the live downstream smoke test. Fixed: write `\x04` (EOT) to the pty master on stdin EOF; disable TTY ECHO at startup so the EOT doesn't echo back as `^D\b\b` and contaminate output.

**Test coverage:** 33 unit tests for the Unix shim (mocked codex + isatty assertions + real-pty integration via `/bin/echo` + stdin-from-/dev/null liveness + CPU regression for the busy-loop + signal-killed-child + piped-stdin EOF propagation). 115 cross-file contract assertions in `test-contracts.sh` (the suite total; 9 of them codex-pty specific) enforce env-var name parity, header references to issue #19945, callsite migration completeness, and setup-script wiring on both platforms.

**Drain cap raised to 16 MiB** (was 1 MiB in iter-1). Council's Scalability Hawk flagged that council-chairman synthesis at xhigh effort can plausibly exceed 1 MiB; a silent half-output is a more dangerous failure mode than a slightly-larger-than-needed buffer. The cap also now emits an unconditional stderr warning if reached so silent truncation is impossible.

**Retest criterion + retirement plan:** drop the shim once codex `0.128+` (or whatever stable version closes #19945) is empirically confirmed clean on Linux + macOS + Windows. The canonical reproducer is `setsid codex exec "$LARGE_PROMPT" < /dev/null` returning non-empty output (intermittent, so multi-trial). A retirement canary is scheduled as a Claude cloud routine for **2026-05-21 09:00 CDT** ([routine `trig_019fwhiNbxkcUdAcNJ9Eiex3`](https://claude.ai/code/routines/trig_019fwhiNbxkcUdAcNJ9Eiex3)) — it runs a 10-trial sentinel-based canary against the latest installed codex CLI and opens a draft Stage 1 retirement PR if 10/10 PASS on a stable codex version. The full council-recommended staged retirement is: bypass-by-version → noop the shim → revert callsites → delete files, with multi-week cooldowns between stages.

**Existing installs need `./setup.sh --upgrade`** to pick up the shim files (preserves your existing `.claude/settings.json` + `.mcp.json` customizations while merging in new entries). Then any new `/new-feature` or `/fix-bug` invocation in a downstream project will use the migrated callsites.

## 5.21 — 2026-04-30 · PermissionRequest hook auto-approves writes to .claude/local/\*\*

Field-confirmed bug from a downstream project (Claude Code v2.1.123): `/new-feature` invoked from inside a `.worktrees/<name>/` directory prompted the user for permission to use `Edit(.claude/local/state.md)` despite **all four path-scoped allow rules** (v5.19 `./.claude/local/**` pair plus v5.21 `**/.claude/local/**` pair) being loaded into the session — confirmed via `/permissions`. The settings.json fix didn't actually fix the user-visible problem.

Root cause is the broader [v2.1.80+ permission regression](https://github.com/anthropics/claude-code/issues/36593): both bare and path-scoped Write/Edit allow rules fail to auto-approve in recent Claude Code versions. PR #574 (v5.19) addressed it with explicit path-scoped patterns; this release accepts that the regression hits both bare AND path-scoped rules and pivots to the documented escape hatch — a hook.

**The fix: a PermissionRequest hook** that auto-approves Write/Edit on `.claude/local/**`. PermissionRequest fires only when Claude Code is about to show a permission dialog (narrower than PreToolUse, which fires on every tool call) and emits `hookSpecificOutput.decision.behavior=allow` to skip the prompt. Hooks bypass the broken permission engine entirely.

**Path validation, per Codex design review:**

- Substring match would be exploitable (`.claude/local/../../etc/passwd`). The hook normalizes separators (Windows `\` → `/`), rejects any `..` path segment, resolves relative paths against hook-provided `cwd`, lexically collapses `.` and empty segments, then segment-matches `*/.claude/local/*` (requires `/` boundary on both sides — rejects substring spoofs like `/foo.claude/localbar/`).
- **Fail-open by design**: parse failures, missing `jq`, malformed paths, traversal attempts, empty paths, and unknown tools all exit silently with no allow JSON — Claude Code falls back to its default permission flow and prompts the user. The hook is a UX improvement, not a security boundary.
- **Opt-out** via `CLAUDE_FORGE_AUTO_APPROVE_LOCAL_WRITES=0` env var.

**Why PermissionRequest, not PreToolUse?** PermissionRequest fires only when CC is about to show a dialog — the hook adds zero overhead to Write/Edit calls that are already auto-approved by other rules. PreToolUse would run on every Write/Edit, which is unnecessary work.

**v5.21 also keeps the v5.19 + v5.21 patterns in `permissions.allow`** as belt-and-suspenders. They're not effective today (regression), but they're correct gitignore-style patterns that will start working the day Anthropic resolves [#36593](https://github.com/anthropics/claude-code/issues/36593) — at which point the hook becomes redundant fallback.

- `hooks/auto-approve-local-writes.sh` + `.ps1` — new PermissionRequest hook scripts (cross-platform parity).
- `settings/settings.template.json` — added `PermissionRequest` event with `Write|Edit` matcher; kept the v5.21 `**/.claude/local/**` allow patterns alongside v5.19's.
- `settings/settings-windows.template.json` — same two additions for parity.
- `setup.sh` + `setup.ps1` — copy the new hook scripts on install/upgrade.
- `CLAUDE.md` — file-tree comment + Hook Design section updated.
- `README.md` — version badge bump 5.20 → 5.21, prepend version-history row.

**Existing installs:** run `setup.sh --upgrade`. The new hook script lands in `.claude/hooks/`; settings.json gets merged (PermissionRequest event added; user customizations preserved). **Restart any running Claude Code session in the project** — settings.json loads at session start, so a mid-session upgrade doesn't take effect until you exit and re-launch.

## 5.20 — 2026-04-29 · Bump Codex CLI model gpt-5.4 → gpt-5.5

OpenAI shipped GPT-5.5 on 2026-04-23 and Codex CLI now accepts it as a model identifier (`developers.openai.com/codex/models` lists it as the recommended choice). Codex CLI's default is still `gpt-5.4` as of `rust-v0.125.0`, so the upgrade requires an explicit model-string swap — automation doesn't get gpt-5.5 by accident.

Researched the CLI release notes (`rust-v0.124.0` → `rust-v0.125.0`) for any breaking changes — there are none. All flags and config keys we use (`-m`/`--model`, `-c key=value`, `--sandbox`, `--ephemeral`, `--uncommitted`, `--base`, `--commit`, `--full-auto`, `--skip-git-repo-check`, `model`, `review_model`, `model_reasoning_effort`) remain supported on the same subcommands. The `xhigh` reasoning level is still valid and inherits onto gpt-5.5 per the model catalog.

So this is a pure model-name swap.

- `commands/codex.md` — 5 invocation strings updated (`-m "gpt-5.4"` → `-m "gpt-5.5"`, plus `-c model=` and `-c review_model=` config-key examples in the reference table).
- `skills/council/references/peer-review-protocol.md` — 3 council-advisor invocation strings updated.
- `README.md` — version badge bump 5.19 → 5.20, prepend version-history row.

**Existing installs:** the new model lands on next `setup.sh --upgrade` (commands and skills are refreshed; user customizations in `settings.json` are preserved).

## 5.19 — 2026-04-29 · Allow Write/Edit on .claude/local/\*\* without prompting

Field bug from a downstream project: `/new-feature` workflow prompted the user for permission to use `Write(.claude/local/state.md)` despite `"Write"` being in the project's `permissions.allow` list. Three converging causes:

1. **`.claude/` directory has elevated protection** — per the [official Claude Code permissions docs](https://code.claude.com/docs/en/permissions#permission-modes), writes to `.claude/` prompt even in `bypassPermissions` mode (anti-corruption guard). `.claude/commands`, `.claude/agents`, `.claude/skills` are documented as exempt; `.claude/local/` is NOT.
2. **Bare-tool-name regression** — [GitHub issue #36593](https://github.com/anthropics/claude-code/issues/36593) documents Claude Code v2.1.80+ failing to auto-approve under blanket `"Write"` / `"Edit"` allow rules. Workaround per docs: pair the bare entry with explicit `Tool(path)` patterns.
3. **State.md is the only `.claude/local/` artifact today** but the canonical workflow file is written to on every `/new-feature`, `/fix-bug`, and Phase update — frequent prompting kills the workflow's "feel autonomous" goal.

Fix adds two explicit allow rules per template, sitting alongside the bare entries so behavior degrades gracefully on older Claude Code versions where bare worked.

- `settings/settings.template.json` — added `Write(./.claude/local/**)` and `Edit(./.claude/local/**)` to `allow`.
- `settings/settings-windows.template.json` — same two additions for parity.
- `README.md` — version badge bump 5.18 → 5.19, prepend version-history row.

**Existing installs:** the new rules land on next `setup.sh --upgrade` (settings.json gets merged; user customizations preserved).

## 5.18 — 2026-04-28 · Tighten reconcile prompt — enumerate all CONTINUITY reference types

The 5.17 soft tip and 5.16 migration warning shipped a single-clause prompt that only addressed the `@CONTINUITY.md` dangling-import line at the top of CLAUDE.md. Field bug from a downstream project: leftover references at line 102 (file-tree diagram listing CONTINUITY.md as a project file) and line 212 (`(see CONTINUITY)` deferred-followup pointer) survived running the v5.17 prompt because the wording only covered the @-import case AND the "preserving my project-specific content" clause actively pushed Claude to keep them.

Prompt expanded to (a) instruct Claude to scan the ENTIRE file, (b) enumerate four concrete reference types (`@CONTINUITY.md` import lines, file-tree diagrams, prose pointers like `see CONTINUITY` / `in CONTINUITY.md` / `(CONTINUITY)`, comments/labels referencing CONTINUITY.md), and (c) explicitly carve CONTINUITY pointers OUT of the "preserve project-specific content" rule by labeling them "stale infrastructure references."

> Reconcile my CLAUDE.md against `$SCRIPT_DIR/CLAUDE.template.md`. Port any new template sections, preserving my project-specific content. Then scan the ENTIRE file and remove every dangling reference to CONTINUITY.md left over from before the 5.15 migration. Look for: `@CONTINUITY.md` import lines (usually at the top); file-tree diagrams that list CONTINUITY.md as a project file; prose pointers like `see CONTINUITY`, `in CONTINUITY.md`, `(CONTINUITY)`; comments or labels that reference CONTINUITY.md as a location. CONTINUITY.md no longer exists — its content moved to CLAUDE.md (durable), `docs/adr/` (decisions), and `.claude/local/state.md` (volatile). Remove these references; the "preserve project-specific content" rule does NOT apply to CONTINUITY pointers — they are stale infrastructure references.

- `setup.sh` + `setup.ps1` — soft tip body expanded; closing-quote position preserved on last echo line; ASCII-only output for cross-platform byte-parity (per migration-script gotcha).
- `scripts/migrate-continuity.sh` + `scripts/migrate-continuity.ps1` — Variant B warning body matches setup.sh/setup.ps1 exactly (parity).
- `tests/template/test-setup.sh` + `test-contracts.sh` — assertions updated: legacy `@CONTINUITY.md line on top` exact-phrase check replaced with `@CONTINUITY.md import lines` (5.18 wording); three new lock-in assertions per platform (`scan the ENTIRE file`, `File-tree diagrams`, `stale infrastructure references`) so the broader scope cannot silently regress.
- `README.md` — version badge bump 5.17 → 5.18, prepend version-history row.

**Existing installs:** the new wording lands on next `setup.sh --upgrade`. No content migration needed. Re-run the recommended prompt against your CLAUDE.md to clean up any leftover CONTINUITY references that survived the v5.17 pass.

## 5.17 — 2026-04-28 · Drop per-file template-drift cry-wolf hint; soft "ask Claude to reconcile" tip

Removes the per-file inline `Template may have drifted. To review: git diff --no-index ...` hint that fired every time CLAUDE.md was preserved during `--upgrade`. Same cry-wolf problem as the consolidated preamble dropped in 5.16, just at a different layer.

Replaced with a single soft tip at end of upgrade summary recommending the full Variant B "ask Claude to reconcile" prompt (matches the migration script's wording from 5.16, including the `@CONTINUITY.md` dangling-import cleanup clause for consistency). Fires once per upgrade (when CLAUDE.md was preserved), not per-file. Soft `Tip:` prefix in blue, no warning glyph.

The "Full guide" reference uses the absolute path to the Forge clone (`$SCRIPT_DIR/docs/guides/upgrading.md` on bash, `$ScriptDir/docs/guides/upgrading.md` on PowerShell) so it resolves correctly when users run `setup.sh --upgrade` from inside their project (the harness guides aren't shipped to downstream installs).

This is a fix-up of an earlier attempt that Codex flagged with two P2 issues: the soft tip dropped the `@CONTINUITY.md` cleanup clause (inconsistent with Variant B), and the "Full guide" reference used a relative path that resolved under the user's project. Both addressed here.

- `setup.sh` + `setup.ps1` — removed inline `print_template_drift_hint` / `Write-TemplateDriftHint` helpers + invocations; added soft tip at end of upgrade summary with full Variant B prompt and absolute-path guide reference
- `tests/template/test-setup.sh` + `test-contracts.sh` — updated assertions: legacy "Template may have drifted" string banned in installers, soft tip + `@CONTINUITY.md` clause present, absolute path used for "Full guide"

## 5.16 — 2026-04-28 · Migration UX — consolidated "ask Claude" reconcile message; dropped cry-wolf drift hint

Replaces two separate warnings with one consolidated instruction:

- `setup.sh -f` / `--upgrade` previously printed "⚠ Template may have drifted since your last upgrade" with a `git diff --no-index` command on every run, regardless of actual drift — cry wolf.
- `setup.sh --migrate` previously printed a separate "@CONTINUITY.md dangling import — remove manually" warning.

Both are now replaced by a single Variant B message at the end of `--migrate` output telling the user to paste this prompt into Claude Code:

> Reconcile my CLAUDE.md against `$SCRIPT_DIR/CLAUDE.template.md`. Port any new template sections I'm missing, preserving my project-specific content. If you see an `@CONTINUITY.md` line on top, remove it -- it's a dangling import from before the 5.15 migration.

Codex reviewed Variant A (minimal — bet that "reconcile" naturally removes the @-import) vs Variant B (explicit @-import callout); picked B because "reconcile + preserve project-specific" gives Claude room to keep unmatched top-of-file lines, and the @-import line is exactly the kind of stale-but-user-owned content that can survive without explicit naming.

A "Manual fallback" subsection in `docs/guides/upgrading.md` covers SSH / scripted-install users (per Codex's caveat).

- `scripts/migrate-continuity.{sh,ps1}` — replace @-import warning with Variant B message; both compute their own SCRIPT_DIR (bash/PS dispatch is direct, no env-var pass-through).
- `setup.sh` + `setup.ps1` — drop the `git diff --no-index ... CLAUDE.template.md ...` cry-wolf hint from the upgrade summary. Legacy CONTINUITY.md detection block stays (actionable, not cry-wolf). Four-variant Upgrade-done message stays.
- `docs/guides/upgrading.md` — add "Manual fallback" subsection; rewrite the dangling-import paragraph to point at the migration's Variant B prompt.
- `README.md` — version badge bump 5.15 → 5.16, prepend version-history row.

**Existing installs:** the new wording lands on next `setup.sh --upgrade`. No content migration needed.

## 5.15 — 2026-04-28 · CONTINUITY split — durable facts to CLAUDE.md, decisions to docs/adr/, volatile state to .claude/local/state.md (gitignored)

Closes the multi-developer state-file conflict failure mode at the source: CONTINUITY.md mixed two genres (durable team-shared facts + volatile per-developer state) in one tracked file, producing merge conflicts on every multi-dev pull and silently injecting stale per-developer state into Claude's auto-loaded context. PR #2 of the multi-PR drift-hygiene initiative; PR #1 (drift-hygiene, 5.14) addressed the symptom via SessionStart fetch + warning. PR #2 fixes the source by splitting the artifact.

Council fired (5 advisors + Codex chairman, xhigh reasoning). Phase 1 Contrarian Gate returned OBJECT (Codex argued PR #1's bug was _shared_ stale state, not auto-load semantics). Per protocol, escalated to full council on high-impact-surface ground. Final tally: Pragmatist + Hawk APPROVE A; Maintainer CONDITIONAL on A; Simplifier OBJECT (wants Anthropic-blessed `CLAUDE.local.md`); Contrarian CONDITIONAL leaning B with schema discipline (also surfaced Option C: `.claude/state.md` without `/local/`). Chairman picked Option A: `.claude/local/state.md`, gitignored, NOT auto-loaded — "PR #1 proved that stale state in model context is harmful; shared tracking was the trigger, but auto-load was the transport."

- **`.claude/local/state.md` (NEW path)** — gitignored, per-developer, NOT auto-loaded by Claude Code. Hooks read it via shell on demand. Schema: Workflow (Command/Phase/Next step + Checklist), State (Done/Now/Next/Deferred), Open Questions, Blockers. Default Command is `none` (explicit inactive state).
- **`docs/adr/NNNN-*.md` (NEW directory)** — per-file ADRs (Nygard core + MADR's "Considered Options" extension). Five seed ADRs ship: 0001 (this decision), 0002 (bash+PS dual-platform), 0003 (template-distributed no-build-step), 0004 (Diátaxis docs), 0005 (hard platform parity rule). README index + blank template.
- **`hooks/check-state-updated.{sh,ps1}` redesigned as advisory-only** — drops only the CONTINUITY-specific gate (`git status --porcelain` block, incompatible with gitignored state). Extracts active workflow Cmd/Phase/Next, prints reminder. CHANGELOG threshold gate remains. Gating role for state moves entirely to PreToolUse hook.
- **`hooks/check-workflow-gates.{sh,ps1}` hard-cut** — reads only `.claude/local/state.md`. Missing file → friendly stderr breadcrumb pointing at `--migrate`, exits 0 (no fallback to legacy CONTINUITY.md).
- **`setup.sh --migrate` (NEW flag)** — user-invoked, deterministic content migration from legacy `CONTINUITY.md`. Extracts Goal → CLAUDE.md, Architecture/Key Decisions table → per-file ADRs (auto-numbered after seed), Done (trimmed to 3) / Now / Next → state.md. Idempotent. Original CONTINUITY.md preserved byte-for-byte. Flags dangling `@CONTINUITY.md` imports in preserved CLAUDE.md files.
- **`setup.sh -f` / `--upgrade`** — installs new files alongside legacy CONTINUITY.md (preserved). Updated upgrade summary block prompts user to run `--migrate` if a legacy file is detected.
- **`CLAUDE.template.md`** — `@CONTINUITY.md` line removed from line 1 (research finding: Claude Code @-import fails silently on missing target). Project Overview now contains a Goal subsection placeholder for migrated content.
- **`CONTINUITY.template.md` deleted** — no longer generated.
- **`tests/template/test-migrate.sh` (NEW)** — fixtures: extracts goal, creates ADRs from decisions table, trims Done to 3, byte-preserves original, idempotent (sentinel marker), flags dangling import, gracefully handles no-legacy-file.
- **`tests/template/test-contracts.sh`** — new contracts: zero CONTINUITY refs in hooks/commands/rules/agents/settings (excluding intentional user-facing breadcrumb messages); bash/PS hook parity on missing-state breadcrumb; ADR template shape; all seed ADRs have canonical 5 sections.
- **`tests/template/test-hooks.sh`** — fixtures migrated to state.md; new tests for hard-cut behavior (no CONTINUITY fallback) and Stop-hook-advisory-only.
- **`tests/template/test-setup.sh`** — assertions for state.md install, gitignore mutation idempotency, ADR install, CONTINUITY.template.md NOT shipped, -f preserves existing CONTINUITY.md.
- **`docs/explanation/memory-architecture.md`** — diagram updated to reflect three-artifact split.
- **`scripts/migrate-continuity.{sh,ps1}` (NEW)** — refactored migration helper out of setup.sh per Codex plan-review feedback (P2). Same algorithm, ~250 LOC each, parity-tested. setup.{sh,ps1} dispatches to these on `--migrate`.
- **Forge dogfood** — Forge's own CONTINUITY.md migrated in this PR. Forge's CLAUDE.md folds in durable content. Forge's docs/adr/ contains the seed ADRs. Forge's `.claude/local/state.md` holds the volatile workflow state.
- **Migration is hard-cut** — no fallback in hooks. Existing installs that upgrade but don't run `--migrate` see a friendly breadcrumb on commit/push attempts pointing at the migration flag.
- **Idempotency via sentinel marker** — `<!-- forge:migrated YYYY-MM-DD -->` is written into migrated content; subsequent `--migrate` runs detect the marker and no-op without mutating any user-edited content. Prevents data loss on rerun.

**Existing installs need `./setup.sh -f` to pick up the new files, then `./setup.sh --migrate` to move their CONTINUITY.md content to the new structure.**

Test suite: refer to `bash tests/template/run-all.sh` output post-merge for the exact pre→post assertion delta. ~30 new assertions + 1 new suite (test-migrate.sh).

## 5.14 — 2026-04-27 · Drift hygiene — SessionStart `git fetch` + worktree from `origin/<default>`

Closes the multi-developer staleness failure mode: local `main` silently 97 commits behind origin while Claude reads `CONTINUITY.md` as authoritative state and confidently cites already-merged PRs as "open." Worse, `/new-feature` and `/fix-bug` were creating worktrees from local `HEAD`, so feature branches got built on stale baselines. PR #1 of a multi-PR initiative; PR #2 (CONTINUITY.md split + per-developer state migration) is non-goals here.

Council fired on the inline-vs-factored fork (5 advisors + chairman). Verdict: narrow Option C — factor only `hooks/lib/default-branch.{sh,ps1}` (the one piece with proven drift history), keep Pre-Flight inline in `commands/*.md`, simple-detect `gtimeout || timeout || skip` for macOS. Plan went through 4 review iterations (10 → 3 → 1 → 0 findings). Code review loop ran **7 iterations** to genuine convergence (4 P1 + 5 P2 → 1 P2 → 1 P2 → 1 P2 → 1 P2 + 1 P3 → 1 P1 + 1 P2 → CLEAN). Per `rules/critical-rules.md` "NO BUGS LEFT BEHIND" — all reviewer findings fixed in-branch, no follow-up deferrals.

- **`hooks/lib/default-branch.{sh,ps1}` (NEW)** — first-ever `hooks/lib/` directory. Detection chain: `git symbolic-ref refs/remotes/origin/HEAD` → local `main` → local `master` → bail (exit 1). Strict contract: branch name on stdout only, silent stderr, exit 0/1. Dual-mode (script-callable + sourceable) so consumer hooks can dot-source on Windows (avoids spawning `pwsh` from `powershell.exe` 5.1).
- **`hooks/session-start.sh` + `.ps1`** — read `source` from stdin JSON; gate `git fetch origin` on `startup`/`resume` only (not `clear`/`compact`). Compute behind count vs `origin/<default>` after verifying BOTH refs exist (guards rev-list exit-128). Append a one-line drift warning to `additionalContext` when behind. SessionStart cannot block (exit 2 is advisory only — surfaces as warning string). PowerShell variant uses `Start-Job -ArgumentList $cwd -ScriptBlock { Set-Location -LiteralPath $dir; ... }` for PS 5.1 + emits `$LASTEXITCODE` on success stream so parent gates on actual fetch result, not just `Wait-Job` completion.
- **`commands/new-feature.md` + `commands/fix-bug.md` Pre-Flight** — `# DRIFT-PREFLIGHT-{NEW,ALREADY}-{BEGIN,END}` marker pairs (bash comments inside fenced blocks; byte-identical contract enforced by `test-contracts.sh`). NEW block: track `FETCH_OK`, fetch + behind-check, fast-forward only when on default with clean tree, base worktree from `origin/<default>` (or local `<default>` if fetch failed, or last-resort `HEAD`). ALREADY block: smaller advisory warning when parent default is behind (no auto-FF from inside a worktree).
- **`hooks/check-state-updated.sh:33` + `.ps1:39`** — replaced hardcoded `git merge-base main HEAD` with the lib helper. Bash uses `bash "$LIB"`; PowerShell dot-sources via `. $libPath`.
- **`setup.sh` + `setup.ps1`** — install `hooks/lib/default-branch.{sh,ps1}` to `.claude/hooks/lib/` in downstream repos. Windows installs get BOTH the `.sh` and `.ps1` helpers because the `commands/*.md` Pre-Flight bash blocks invoke `bash "$LIB"` under Git Bash on Windows.
- **`tests/template/test-default-branch.sh` (NEW, 16 assertions)** — 7 bash fixtures + 2 pwsh fixtures cover origin/HEAD set/unset, main/master fallback, no remote, neither-branch bail, detached HEAD.
- **`tests/template/test-session-start.sh` (NEW, 11 assertions)** — source-gating (clear/compact skip fetch), behind detection, fetch-failure silent degrade (uses nonexistent local path so failure is immediate — no DNS stall on hosts without `gtimeout`/`timeout`), `additionalContext` < 2KB, valid JSON output.
- **`tests/template/test-contracts.sh` (3 new contracts)** — no migrated-pattern `main` references in `hooks/*` outside `hooks/lib/` (scope-honest title); DRIFT-PREFLIGHT-NEW + ALREADY blocks byte-identical across `new-feature.md` and `fix-bug.md`.
- **`tests/template/run-all.sh` + `test-lint.sh`** — register the new fixtures + lib files so the canonical drivers actually invoke and parse-check them.
- **`CLAUDE.md`** — File Structure now shows `hooks/lib/`; Template→Generated mapping has 2 new rows; SessionStart hook description calls out source-gating + the cannot-block constraint.

Reviewer findings fixed in-branch (per "NO BUGS LEFT BEHIND"):

- **`set -e + $((0+0))` exit-1 bug** in `check-state-updated.sh` — pre-existing latent bug; removed `set -e` (every external call already has explicit `2>/dev/null` + `|| fallback`).
- **Helper-bail silent fallback** at 6 sites — added breadcrumbs: stderr in `check-state-updated.{sh,ps1}` + `commands/*.md` Pre-Flight; appended to `additionalContext` in SessionStart hooks (the only path that reaches Claude on SessionStart since stderr-on-exit-0 goes to debug log only).
- **`BASE="HEAD"` last-resort warning** in DRIFT-PREFLIGHT-NEW — explicit echo with short HEAD identifier asking user to verify intent.
- **Dirty/diverged tree no longer blocks worktree creation** — `git worktree add` is independent of caller's checkout state, so dirty-tree + diverged-FF are warn-and-proceed (the worktree still bases from `origin/<default>` cleanly).
- **Behind-check + auto-FF gated on `FETCH_OK`** in both NEW and ALREADY blocks — prevents reporting drift against stale `origin/*` refs after fetch failure, and prevents a second network call via `git pull`.
- **`origin/HEAD` stale-rename caveat documented** in `hooks/lib/default-branch.sh` — Method 1 verifies the candidate has a corresponding `refs/remotes/origin/<name>` ref before returning, but a fully stale rename (where the retired remote-tracking ref also survives) requires user-side `git remote set-head origin --auto && git fetch --prune` to refresh the cache. Documented as a known limitation; no network-free heuristic has acceptable false-positive rates.
- **Merge-base fallback chain** in `check-state-updated.{sh,ps1}` — prefer local `<default>` if it exists, else `origin/<default>` (handles single-branch clones), else `HEAD~10`.
- **DIRTY pipefail asymmetry** — added regex guard symmetric with BEHIND; `[[ "$DIRTY" =~ ^[0-9]+$ ]] || DIRTY=0` plus trailing `|| echo 0` for users with `set -o pipefail`.
- **Test gap fixtures added (8 new):** master-default fixture for `check-state-updated.sh` migration; both-`main`-and-`master` local fixture; install-presence assertion; cross-platform drift-warning string parity contract; `TIMEOUT_CMD` empty-path coverage; empty/unknown `source` value fixtures.
- **Comment trims** — removed 3 ephemeral history references in `test-contracts.sh` (Codex anecdote, Council attribution, regression-string history) per comment-analyzer review.

Explicitly out of scope (PR #2 / future work):

- **CONTINUITY.md split** — separating durable project facts from per-developer volatile state.
- **macOS without `gtimeout`/`timeout`** — accepts ~75s degraded-network stall (council-accepted; Maintainer dissent recorded).
- **Audit-log breadcrumb infrastructure** — chairman-deferred per council; PR #1's stderr/additionalContext breadcrumbs satisfy the "non-silent failure" requirement without inventing a logging side-channel.

Suite: 256/256 assertions across 7 bash suites pass (lint 20, fixtures 23, contracts 64, hooks 22, default-branch 16, session-start 11, setup 100). PowerShell parity tests skip on dev hosts without `pwsh`; CI must have it installed.

**Existing installs need `./setup.sh -f`** to pick up `hooks/lib/`, the updated SessionStart hook, the migrated `check-state-updated.sh`, and the new Pre-Flight bash in `commands/*.md`.

## 5.13 — 2026-04-21 · Phase 4 task-DAG dispatch with file-conflict constraints

Replaces the previous Phase 4 one-liner (`/superpowers:executing-plans`) with a structured dispatch plan. Field evidence: a user's downstream run (19-task backtest feature) had the orchestrator hand-rolling a 16-wave table from scratch because the template gave no parallelism guidance. Research agent + Codex second-opinion both identified **DAG with continuous dispatch** as the correct primitive over static file-overlap waves; Anthropic's multi-agent research post cited for the `default 3 / max 5` concurrency ceiling.

Council-reviewed (5 advisors, 2 `OBJECT`) and revised before merge. The initial draft shipped five spec-level bugs; all five fixed in the same branch.

- **`commands/new-feature.md` Phase 4** — new structure: optional `/compact` banner, `Trivial plans (≤3 tasks)` carve-out (Pragmatist), mandatory `§4.0 Dispatch Plan` for 4+ tasks (task DAG appended to plan file under `## Dispatch Plan` heading), `§4.1 Execute via subagent-driven-development` with `Handling failures` bullets (Scalability Hawk), `§4.2 Headless / Walk-Away Mode` as opt-in phrase (not a menu item).
- **`commands/fix-bug.md` Phase 4** — mirrored structure; simple fixes (1-2 files) keep single-threaded path; complex fixes (3+) reference `new-feature.md` in the same `.claude/commands/` directory (Maintainer: the initial draft said `commands/new-feature.md` literal, which fails post-install because `setup.sh` copies to `.claude/commands/`).
- **Append-only exception deleted** — the initial draft allowed "new test files, new exports, new-timestamp migrations MAY run concurrently." Three advisors flagged this unsafe: two subagents appending to `__init__.py` or `index.ts` race under concurrent writers; same-second timestamp migrations collide on filename and `alembic_version` head. Same-file writes now always serialize via `Depends on`; the only "concurrent add" case is distinct new files at different paths, which are already disjoint under the standard `Writes` rule.
- **`Writes` column requires concrete file paths** (Maintainer) — not directories, not globs. Example table updated from `alembic/versions/...` (directory-like, contradicted the "same physical file" conflict rule) to `alembic/versions/2026_04_22_add_series.py` (concrete).
- **Scheduling principle now reads "serial is the default; parallel requires proven independence"** — Contrarian's reframe. File-disjointness is necessary but not sufficient; shared types/imports/schemas encode as `Depends on`, not parallel.
- **Docs drift fixed** (Contrarian) — Required Plugins tables in both command files + `docs/reference/commands.md` + `docs/explanation/workflow.md` ASCII diagram now list `/superpowers:subagent-driven-development` as default Phase 4 executor with `/superpowers:executing-plans` demoted to headless mode.

Explicitly NOT shipped (deferred per chairman synthesis):

- **Status/Evidence columns + mid-plan context-budget checkpoint** (Scalability Hawk) — secondary. Would need hook enforcement (like the evidence-based E2E gate) to be load-bearing. Out of scope for this markdown-only revision; revisit if field evidence shows the DAG being ignored or silently failing mid-plan.
- **Concurrency cap enforcement** — `default 3 / max 5` is prose. No hook prevents an over-eager orchestrator from dispatching 8. If this decays into a suggestion on week 3, add a `check-dispatch-plan.sh` gate patterned on `check-workflow-gates.sh`.
- **Revert default to `/superpowers:executing-plans`** (Contrarian) — overruled. Executing-plans hid the same planning ambiguity with less control; subagent-driven-development is a first-class Superpowers skill.

Suite: 233 assertions across 5 bash suites pass. 5 files changed across two commits on the branch (`4c37350` initial + `9d82af8` council revisions).

**Remediation for existing installs:** `./setup.sh -f` to pick up the new Phase 4 content.

## 5.12 — 2026-04-21 · Template-drift notice on `setup.sh -f` / `--upgrade`

Closes the downstream pain path the user surfaced directly: after bumping the harness repo, running `./setup.sh -f` in a pre-existing project didn't warn that `CLAUDE.template.md` had evolved since their `CLAUDE.md` was originally copied. The user only saw `Your CLAUDE.md and CONTINUITY.md were not modified` and had to manually ask Claude to reconcile the template against the local file.

Codex second-opinion pass (5 plan-review iterations + 2 code-review iterations) locked the approach at: **loud notice, no auto-diff, no section-marker merging**. Rejected alternatives: auto-running `git diff` inline during install (noisy on heavily-customized CLAUDE.md) and section-marker-based partial ownership (user file is intentionally freeform).

- **`setup.sh` + `setup.ps1`** — new helper (`print_template_drift_hint` / `Write-TemplateDriftHint`) fired at the CLAUDE.md / CONTINUITY.md preserved-file branches; consolidated reminder block at the end-of-`--upgrade` summary. Both installers capture pre-copy `had_claude_md` / `$hadClaude` booleans so we only claim a file was preserved when this run actually preserved it (fixing a pre-existing bug where the summary lied if the user deleted one of the files before `--upgrade`). Emitted `git diff --no-index` command uses single-quoted paths + `$(pwd)`-absolutized local side so it survives copy-paste across shells and working dirs.
- **Final-summary line** now has four boolean-gated variants (both preserved / only CLAUDE / only CONTINUITY / neither). The legacy hardcoded `were not modified` is gone.
- **`tests/template/test-setup.sh`** — Test 8 extended with CONTINUITY.md sentinel + hash check + drift-notice assertions + first-install regression guard; new Test 10 (Scenarios A/B/C) covers the asymmetric preservation matrix (CLAUDE deleted, CONTINUITY deleted, both deleted). Suite grows from 75 → 100 assertions in test-setup.sh.
- **`tests/template/test-contracts.sh` Contract 7** — template-drift parity gate. Asserts both installers ship (i) the user-facing `Template may have drifted` string, (ii) both template filenames, (iii) `git diff --no-index`, (iv) exact call-site fingerprints like `print_template_drift_hint "CLAUDE.template.md" "CLAUDE.md"` (closes the dead-helper / missing-callsite loophole), (v) all three positive final-summary variants + negative guard against the legacy `were not modified` string. Contract 7 is the only Windows safety net — bash tests can't execute PowerShell — so variants must exist literally in both files.

Suite: 179 → 223 assertions across 5 bash suites, ~5s local run.

Explicitly NOT shipped (scope discipline, deferred per Codex iter-1 plan review):

- **`--global` / `GLOBAL-CLAUDE.template.md`** — currently goes through `copy_file` which overwrites. Adding drift notice there would first require deciding whether `~/.claude/CLAUDE.md` should become user-owned. Separate policy question, separate PR.
- **Auto-diff rendering** in the installer — Codex recommended deferring behind an opt-in `--show-template-diff` flag if demand emerges. Noisy by default on heavily-customized CLAUDE.md.
- **Path-apostrophe escape in emitted `git diff` command** — P3 from code review iter 2 (project path like `Client's Repo` would break single-quoting). Fixing properly requires `printf %q` (bash) + `EscapeSingleQuotedStringContent` (PowerShell); real overkill for a diff suggestion string. Out of scope.

**Remediation for existing installs:** `./setup.sh -f` to pick up the notice. The notice fires inside the existing-file branch which runs any time `CLAUDE.md` / `CONTINUITY.md` already exist — no new flags needed.

## 5.11 — 2026-04-20 · ARRANGE rule — close the E2E actor-boundary gap via text layer

Closes the MSAI field-testing gap where Claude ran `docker exec postgres psql -c "INSERT INTO ..."` during E2E setup, bypassing the ARRANGE rule. When the user caught it, Claude "backed out" with a raw `DELETE` (compounding the violation) and had also sidestepped a real bug in the sanctioned CLI path (violating NO BUGS LEFT BEHIND in the same flow).

**Council verdict on path forward** (5 advisors + Codex chairman, Contrarian reframe decisive): the failure is a rule-text + actor-boundary problem, not a command-detection problem. Ship text-layer fixes; shelf the shell-regex hook.

- **`rules/critical-rules.md:9`** — E2E TESTING bullet now names ARRANGE explicitly with concrete forbidden examples (`psql -c "INSERT"`, `mysql -e "UPDATE"`, `mongosh --eval`) and ties to NO BUGS LEFT BEHIND. Previously only mentioned "No cheating in VERIFY" — silent on ARRANGE, the phase that was actually violated.
- **`rules/testing.md:176`** — the sentence "This principle applies strictly to the VERIFY phase, **not** the ARRANGE phase" was a direct contradiction of the forbidden list immediately below. Rewritten: ARRANGE has flexibility about _which_ sanctioned interface to use, but not permission to sidestep them. Raw DB writes, internal endpoints, and file-injection are forbidden in both phases.
- **`agents/verify-e2e.md` Critical Constraint #2** — was "ARRANGE may use sanctioned setup paths"; now explicitly forbids raw DB writes and tells the agent to report FAIL_INFRA on broken sanctioned paths rather than routing around them.
- **`commands/new-feature.md` + `commands/fix-bug.md` Phase 5.4** — new phase-local ARRANGE-boundary reminder for the main agent _before_ verify-e2e dispatch. The Contrarian's actor-boundary insight: the cheat happened in the main session, not the subagent; bind the main agent to the same rule at the exact moment the behavior is decided.

5 files changed, 7 insertions, 3 deletions.

Explicitly NOT shipped — shell-regex PreToolUse hook:

- **v1** (stderr WARN): wrong output channel — per Anthropic docs, `PreToolUse` stderr only reaches Claude on exit 2; exit 0 drops stderr silently.
- **v2** (stdout JSON + pinned-start regex): still had greedy `.*` false positives on `SELECT ... '%INSERT%'` literals.
- **v3** (anti-FP guards): Guard 2 (quote-prefix rejection) introduced a new false negative on `docker exec pg bash -lc "psql -c \"INSERT\""` — the hook would have FAILED to catch a near-variant of the motivating MSAI cheat. Still had persistent false positives on `python -c`, `jq`, `curl -d` payloads where `psql` appears as a string literal.

Three rounds of polish traded one gap for another — the Scalability Hawk's original OBJECT was vindicated. Archived v3 plan + full council reasoning in `docs/plans/2026-04-20-arrange-rule-enforcement-plan.md` (gitignored). Revisit only if the text layer fails in field testing, and only with a different primitive (audit-log-only telemetry, Stop-hook phase-scoped reminder, etc. — **not** a PreToolUse shell-regex).

## 5.10 — 2026-04-18 · Evidence-based E2E gate (Phase 2 of the enforcement cycle)

Closes the Contrarian's deferred P0 from the 5.9 Council session: the paperwork-only gate let a bad-faith operator type `[x] E2E verified` without actually running the verify-e2e agent. Phase 2 binds the checkbox claim to a real filesystem artifact.

Motivation: user observed downstream sessions attempting `gh pr create` before code reviews, simplify, or E2E were actually done — Claude was checking boxes prematurely and the 5.9 checklist-only gate couldn't catch it.

- **Evidence check in `check-workflow-gates.sh` + `.ps1`**. When `- [x] E2E verified` is present WITHOUT an `N/A:` suffix, the hook now requires a file in `tests/e2e/reports/` whose mtime is later than the branch-off commit (`git merge-base HEAD main`, falling back to `master`). Without a fresh report: exit 2 with a specific "checkbox is typed but no report was produced" error. The N/A escape (`- [x] E2E verified — N/A: <reason>`) still bypasses the check.
- **Cross-platform mtime**: `stat -c %Y` for GNU, `stat -f %m` for BSD/macOS. PowerShell uses `LastWriteTime` against a UnixTime-derived `DateTimeOffset`. Detected at runtime.
- **Graceful degradation**: user on `main`, repo with neither `main` nor `master`, or missing git history → evidence check skipped. The checklist check still fires. Documented as degraded env, not policy violation.
- **`rules/testing.md`**: new "Evidence-based gate" subsection under "Canonical E2E gate vocabulary" explaining the two-phase check + degradation behavior.
- **`tests/template/test-hooks.sh`**: 8 new assertions (5 scenarios) exercising the evidence check — fresh report → 0, no report → 2 + stderr, stale report only → 2, N/A bypass → 0, degraded env (no main/master) → 0. Each scenario builds a real scratch git repo with a branch-off point to give the hook something to compare against.

Suite: 170 → 178 assertions, all pass.

Explicitly still NOT covered by evidence check:

- **Code review loop**, **Simplified**, **Verified (tests)** — these gates still use the paperwork-only check. They have no natural filesystem artifact convention yet. Adding them would require agents/commands to persist status files, which is a separate design pass.
- Report quality — only file existence + freshness is verified. A trivial report that claims PASS on no actual UCs still passes. Human reviewer catches this.

## 5.9 — 2026-04-18 · E2E verified gate — close the silent-skip loophole

Closes the loophole the Engineering Council flagged: before this release, `check-workflow-gates.sh` blocked commit/push/PR on `Code review loop` / `Simplified` / `Verified (tests`, but NOT on `E2E verified`. A downstream project (downstream) shipped 155 commits with every E2E checklist item unchecked. Council verdict (5 advisors + Codex chairman): ship narrow enforcement, canonicalize marker vocabulary in the same PR, defer operator-verification redesign.

- **`E2E verified` added to the gated markers** in `hooks/check-workflow-gates.sh` and `.ps1`. An active workflow with `- [ ] E2E verified` now blocks `git commit`, `git push`, and `gh pr create` with exit 2. The gate accepts either the checked-passing form (`- [x] E2E verified via verify-e2e agent (Phase 5.4)`) or the documented N/A escape (`- [x] E2E verified — N/A: <reason>`).
- **Canonical marker vocabulary** — `rules/testing.md` now has a "Canonical E2E gate vocabulary" section naming the exact stem (`E2E verified`) and N/A form. The old drifting string `E2E use cases tested — N/A` in the rules has been unified to match the hook + workflow commands.
- **Remediation message** — both hooks now print specific next-step commands when gates fail: `/codex review`, `/simplify`, `verify-app` agent, `verify-e2e` agent, plus the N/A format. Points at `rules/testing.md` for the full contract.
- **`tests/template/test-hooks.sh`** — new fixture-driven suite (13 assertions) feeding synthetic CONTINUITY.md into the hook and asserting exit codes: all checked → exit 0, E2E unchecked → exit 2 + correct stderr, E2E N/A → exit 0, non-ship command → always 0, inactive workflow → always 0, near-miss items (PR reviews addressed, Plan review loop, E2E use cases designed) NOT gated, PowerShell parity (skipped without pwsh).
- **`test-contracts.sh` Contract 6** — cross-file marker consistency: the exact stem `E2E verified` must appear in both hooks, both workflow commands, and `rules/testing.md`. The N/A form uses em-dash (—) literally, contracted across all files.

Suite grows 147 → 170 assertions, all pass on this branch.

Explicitly NOT in this PR (Council deferred):

- Operator-driven verify-e2e mode (contradicts current ARRANGE/VERIFY boundary; needs its own design pass)
- Non-fullstack guard reading `interface_type` from CLAUDE.md (acceptable risk for now — N/A escape handles library/CLI-only projects)
- Evidence-based gating that checks for an actual `tests/e2e/reports/*.md` artifact (larger contract change)
- CI activation via `setup.sh --with-ci` (separate PR)
- Structured HTML-comment marker anchors for drift immunity (deferred to hardening pass)

## 5.8 — 2026-04-18 · Multi-project interpreter preflight + isolation guide

Handles the "I work on 5 projects with different Python/Node versions" case. Recommendation came from a 5-advisor Engineering Council session with Codex chairman synthesis.

- **`docs/guides/multi-project-isolation.md`** — canonical doc explaining the `uv` + `pnpm` dependency-isolation model, why the harness does NOT switch interpreter binaries for you, and which version managers to use (`uv python install`, `pyenv`, `fnm`, `nvm`, `volta`). Linked from `docs/getting-started.md` and `docs/guides/parallel-sessions.md`.
- **Warn-only preflight in `setup.sh` + `setup.ps1`** (before `Prerequisites OK`). Reads repo-root `.python-version`, `.nvmrc`, and root `package.json` `engines.node`. Prints a warning with install guidance if the declared runtime is unavailable. **Never changes exit code.** Silent when no pins exist. Detection checks in order: `uv python list` → `pyenv versions` → `python3.MAJOR.MINOR` → `python3 --version` match for Python; `node --version` major match → `fnm`/`nvm`/`volta` listings for Node.
- **Explicitly NOT shipped** per Council minority-report resolution: no session-start hook check (wrong layer), no `verify-app` preamble (another policy surface before installer/doc contract is settled), no subdir detection (monorepo pattern deferred), no silence flag (remove pin file to disable per-project).
- **Test suite grows 119 → 143 assertions.** `test-setup.sh` adds 4 scenarios (impossible Python version, impossible Node version, no pins → silent, matching version → green). `test-contracts.sh` adds a shell/PowerShell parity contract asserting both installers reference the same files and canonical guide.

## 5.7 — 2026-04-18 · Template self-test suite

Fast local regression protection for template changes — avoids the prior commit-push-merge-install-in-downstream-repo loop.

- **`tests/template/`** — 4 bash suites, 111 assertions, runs in ~5 seconds via `bash tests/template/run-all.sh`. Zero external dependencies beyond bash + jq.
- **test-setup.sh** (39 assertions) exercises `setup.sh --with-playwright` against flat, monorepo (`frontend/`), multi-candidate, `--playwright-dir` override, and `apps/r&d` metachar layouts. Covers idempotency (hash-based), `-f` force-refresh, and `--upgrade` smoke. The metachar test confirms PR #482's bash-parameter-expansion fix for the `&`-substitution bug.
- **test-fixtures.sh** (23 assertions) fingerprints template content: branding leak, trace/video CI security default, cookie-auth default with block-comment-aware check for the insecure `localStorage` pattern, verify-e2e response header, post-tool-format monorepo walk-up, prd/create.md fence balance.
- **test-contracts.sh** (23 assertions) cross-file consistency: every VERDICT value in `verify-e2e.md` is consumed by `new-feature.md` + `fix-bug.md` and vice versa, SUGGESTED_PATH is honored, `.claude/playwright-dir` marker has both a writer (setup.sh / setup.ps1) and readers (command docs), `__PLAYWRIGHT_DIR__` placeholder is handled in both shell and PowerShell.
- **test-lint.sh** (26 assertions) `bash -n` on every shell script, `pwsh` parse on `.ps1` files (skipped without pwsh), `jq empty` on JSON templates, placeholder-coverage check.

## 5.6 — 2026-04-17 · Template monorepo support + Playwright security fixes

Batch fix for 9 Copilot findings surfaced in a downstream user project plus 4 related "missed" items from a Codex review. All are template-level bugs — downstream users pick them up via `setup.sh --upgrade`.

- **Monorepo-aware Playwright scaffolding.** `setup.sh --with-playwright` now supports `--playwright-dir <path>` override and auto-detects `frontend/`, `apps/web/`, `web/`, `client/` when exactly one candidate has `package.json`. Multi-candidate falls back to repo root with a warning. Scaffolded CI workflow has the detected path stamped into `working-directory`, `cache-dependency-path`, and `upload-artifact` so monorepo installs work out of the box.
- **Playwright security hardening.** Default `trace` and `video` to `off` on CI (opt-in via `PLAYWRIGHT_CI_TRACE=1` / `PLAYWRIGHT_CI_VIDEO=1`) to prevent credential leaks via `storageState`-captured artifacts. Auth fixture now uses cookie/session login as the active default; the insecure API-key-in-localStorage path is demoted to a commented "LOCAL DEV ONLY" block with a security warning.
- **`verify-e2e` agent read-only contract fixed.** Agent frontmatter declared no Write tools but Step 5 instructed it to write markdown to `tests/e2e/reports/`. Agent now returns a structured `VERDICT: / SUGGESTED_PATH: / --- / <body>` response; main agent parses and persists. `commands/new-feature.md` and `commands/fix-bug.md` Phase 5.4 updated accordingly.
- **`post-tool-format` hook monorepo-aware.** Walks up from the edited file to find the nearest `pyproject.toml` instead of assuming `$CLAUDE_PROJECT_DIR/src`. Restores `ruff check --fix` (was silently dropped) and decouples it from `ruff format` so a lint failure doesn't skip formatting. Mirrored in `.ps1`.
- **`commands/prd/create.md` fence nesting.** Repaired misplaced four-backtick close that was ejecting Appendix B from the PRD template, plus three orphan triple-backticks at end of file.
- **`playwright.config.template.ts` header.** Removed "claude-codex-forge" from the docblock — template was leaking its own name into downstream projects' code.
- **Workflow commands monorepo-aware.** `commands/new-feature.md` and `commands/fix-bug.md` Pre-Flight dep install now iterates over common frontend/backend subdirectories instead of only checking repo root. Phase 5.4b framework detection locates `playwright.config.ts` across the same subdirectory set.
- **Docs sync.** `agents/verify-app.md`, `CLAUDE.template.md`, `rules/testing.md`, `templates/playwright/README.md`, `docs/guides/playwright-ci-bridge.md` updated to reflect the new `<pw-dir>` pattern and cookie-auth default.

## 5.5 — 2026-04-17 · E2E enforcement + research-first + repo rename

- **`verify-e2e` agent** — dedicated subagent for user-journey E2E through API/UI/CLI, accumulated regression suite in `tests/e2e/use-cases/` (PR #449).
- **Playwright CI bridge** — `--with-playwright` setup flag scaffolds `playwright.config.ts`, auth fixture, specs dir, and reference GitHub Actions workflow (PR #450).
- **`research-first` agent** — Phase 2 of `/new-feature` queries Context7/official docs/changelogs before design, producing structured briefs in `docs/research/` (PR #472).
- **Repo renamed** from `claude-code-templates` → `claude-codex-forge`.
- **README rebrand + restructure** — repositioned as "engineering harness powered by two coding agents" (PR #473); split into `docs/` tree with trailhead README (PR follows).
- **Codex skill flag reference** — added complete flag reference and powerful `-c` config overrides to `/codex` skill (PR #474).

## 5.4 — 2026-03-31 · Engineering Council

Multi-perspective decision analysis inspired by Karpathy's LLM Council. 5 engineering advisors (3 Claude + 2 Codex) with Codex chairman. Contrarian gate validates approach selection (no self-certification). Auto-triggers during `/new-feature` and `/fix-bug` brainstorming when genuine ambiguity detected. Configurable advisor profiles. Mandatory minority reports preserve dissent.

## 5.3 — 2026-03-01 · Silent context injection

SessionStart hook now uses `hookSpecificOutput.additionalContext` for clean, non-visible branch injection. Fires on all 4 events (startup, resume, clear, compact). External script replaces inline echo.

## 5.2 — 2026-02-20 · Frontend design

Added `frontend-design` plugin (built-in) and `rules/frontend-design.md` for TypeScript/fullstack projects — typography, color, spacing, responsive, accessibility, animation standards. Documented optional MCP add-ons (Vercel, Next.js DevTools).

## 5.1 — 2026-02-19 · CLAUDE.md split

Slimmed CLAUDE.md to ~50 lines (user-owned: project description, tech stack, commands). Moved workflow, principles, worktree policy, critical rules, and memory instructions to `.claude/rules/` files that are auto-loaded and safe to overwrite on updates. Following official best practice of keeping CLAUDE.md under 60-100 lines.

## 5.0 — 2026-02-19 · Removed Compound Engineering

Replaced with built-in Claude Code quality gates (`/review-pr-comments`, `/pr-review-toolkit:review-pr`, `/codex review`). E2E testing via standalone Playwright MCP. Knowledge compounding via `docs/solutions/` + auto memory. Only Superpowers remains as third-party plugin. Added standalone MCP servers (Playwright, Context7) to project settings.

## 4.0 — 2026-02-19 · Persistent memory

Added global memory system (`--global` flag), PreCompact hooks to save learnings before context compression, global Stop hook for memory reminders, `~/.claude/CLAUDE.md` template with memory instructions. Inspired by OpenClaw's pre-compaction memory flush pattern. Auto memory enabled by default.

## 3.4 — 2026-02-16 · Codex command

Added `/codex` command for getting second opinions from OpenAI's Codex CLI. Code review and general feedback modes.

## 3.3 — 2026-01-22 · Finish-branch command

Added `/finish-branch` command that handles PR merge + worktree cleanup. Removed `/superpowers:finishing-a-development-branch` from workflows (redundant testing, no worktree awareness). `/quick-fix` now just commits directly.

## 3.2 — 2026-01-19 · Simplified worktrees

Claude now `cd`s into worktrees instead of using path prefixes. Removed `.session_worktree` file — no shared state between sessions. Hooks and verify-app simplified to use current directory.

## 3.1 — 2026-01-19 · Parallel development

Workflow commands auto-create git worktrees for isolated parallel sessions. Hooks are worktree-aware. verify-app agent accepts worktree path.

## 3.0 — 2026-01-18 · Workflow commands

Added `/new-feature`, `/fix-bug`, `/quick-fix` commands that contain full workflows. Refactored CLAUDE.md to be lean (140 lines vs 318). E2E via Playwright MCP.

## 2.7 — 2026-01-18

Simplified CONTINUITY.md: Done section keeps only 2-3 recent items, removed redundant sections (Working Set, Test Status, Active Artifacts). Leaner template.

## 2.6 — 2026-01-18

Hooks follow Anthropic best practices: path traversal protection, sensitive file skip, `$CLAUDE_PROJECT_DIR` for absolute paths. Added external post-tool-format.sh script.

## 2.5 — 2026-01-17

E2E testing via Playwright MCP. Removed E2E from verify-app agent.

## 2.4 — 2026-01-17

Knowledge compounding now uses `docs/solutions/` instead of inline CLAUDE.md learnings. Searchable files with YAML frontmatter, auto-categorized by problem type.

## 2.3 — 2026-01-17

Enhanced workflow with Superpowers skills: systematic-debugging, verification-before-completion. Updated Stop hook checklist.

## 2.2 — 2026-01-17

Fixed MCP permissions — wildcards don't work, use explicit server names.

## 2.1 — 2026-01-11

Added native Windows/PowerShell support — hooks now work without jq on Windows, platform-specific settings templates.

## 2.0 — 2026-01-10

Added code-simplifier, verify-app agent, SubagentStop hook, prompt-based Stop hook, project-agnostic templates, clear setup scenarios.

## 1.0 — 2026-01-02

Initial setup with Superpowers.
