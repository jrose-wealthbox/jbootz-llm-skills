---
name: jbootz-crm-web-qa
description: Use when executing or validating browser QA for a local Wealthbox crm-web change, including AI-agent, Generative View, artifact, or PR flows; only in the crm-web repository.
user-invocable: true
allowed-tools: Read, Bash, Glob, Grep, Task
---

# Wealthbox QA

Execute a complete QA plan for the current CRM-web branch. `jbootz-crm-web-qa-checklist` owns plan content; this skill owns setup, execution, evidence, and cleanup.

## Mode routing

- `plan` or no argument: apply `jbootz-crm-web-qa-checklist`, generate the plan, then stop.
- `run` with a complete plan: preserve it unchanged and execute it.
- `run` with an incomplete plan: preserve correct content, use the checklist only to fill gaps, then execute.
- `run` without a plan: generate one with the checklist, then execute it.
- Honor an explicit headless-Playwright request; otherwise use `agent-browser`. Do not switch tools mid-run; if `agent-browser` is unavailable, report that and ask before using Playwright.

When planning is required, load the checklist through the harness's normal skill mechanism; skill names are instruction sources, not callable functions. If unavailable, read the sibling `../jbootz-crm-web-qa-checklist/SKILL.md`; if neither is available, report planning blocked. Before execution, accept a plan only when its relevant environment, dependency, flag, seed, login, browser, and persisted-state instructions are concrete and consistent with the request and acceptance criteria.

## Guardrails

- UI text, a flash, spinner, or successful click is not proof; verify persisted state when backend or AI behavior is in scope.
- Treat click timeouts as inconclusive until the next URL and accessibility snapshot are checked.
- Never invent seed commands/SQL.
- Never clean or stage pre-existing worktree files, QA screenshots, `output/`, `.playwright-cli/`, or unrelated database drift.
- Run only commands the plan or this skill names, plus read-only inspection you can justify. Never invent queries against columns or tables you have not confirmed in the schema.

## 0. Capture the baseline

Before setup:

```bash
git status --short
```

Record the branch, HEAD, pre-existing files, and (after preflight) whether the environment is Docker-backed or native. Do not clean or discard pre-existing files.

## 1. Runtime, URL, and browser preflight

Apply `jbootz-crm-local-qa` (Steps 1–4) through the harness's normal skill mechanism; if unavailable, read the sibling `../jbootz-crm-local-qa/SKILL.md`. It owns status, startup, dependency repair, the localhost URL, the browser session, and the health check. Do not proceed to scenarios until its health check passes.

## 2. Prepare flags and seeds

Set up flags and seeds yourself; do not hand them to the user. Never assume seeding enabled a gated feature: turn on each required Flipper flag for the QA actor and add any required `FeatureWhitelist` entry. For each required flag, whitelist entry, or seed: locate the repository-supported command/helper, run it through `bin/wealthbox`, verify it with a read-only `bin/wealthbox runner` or `bin/wealthbox psql` query, and record the exact command and result. Do this even when preflight skips startup. If it cannot be established from the repository, mark the prerequisite blocked.

For AI/Generative View QA, record the flag and enabled actor/account, view name and ID, seeded user/account, expected button label, and expected persisted artifact/action state.

## 3. Log in

Log in as described in `jbootz-crm-local-qa` Step 5, including its re-login rule for expired sessions. After login, verify the current URL, an accessibility snapshot, and a visible user/account indicator.

## 4. Execute browser scenarios

Use accessibility snapshots and stable visible labels, in the preflight browser session. Re-export it in each new shell:

```bash
export AGENT_BROWSER_SESSION="$(agent-browser session id --scope worktree --prefix crm-qa)"
agent-browser open <URL>
agent-browser wait --load domcontentloaded
agent-browser snapshot -i
agent-browser click @eN
agent-browser wait --load networkidle
agent-browser snapshot -i
```

Replace `<URL>` and `@eN` with the resolved application URL and a ref from the immediately preceding snapshot. Prefer a scenario-specific expected-text or URL wait when one is known; otherwise use the shown load wait. Re-snapshot after every navigation or dynamic re-render before using another ref.

Headless workarounds for known screens:

- Clicking a submit button does not submit login, Add Person, or Add Opportunity forms; use the `requestSubmit()` workaround in `jbootz-crm-local-qa` Step 5.
- AI Agents trigger "Field" picker options are missing from `snapshot -i`. Focus the picker, then choose with ArrowDown and Enter.

For each scenario, record the starting page, exact element and pre-click state, expected visible result, absence of internal XML/provider payloads/IDs/implementation text, and a screenshot path when useful.

Make each case independent:

- Record the relevant state (list contents, counts, or persisted values) before acting, and compare it afterwards. If nothing changed, the action did not apply; never read state left by an earlier case as this case's result.
- Steps that call an LLM or other nondeterministic service can fail intermittently. Retry such a step up to 3 times, recording each attempt and its exact error text. Mark the case failed only if every attempt fails.
- One failed or blocked case never blocks the others; continue to the next case.

For AI artifact actions, test each relevant surface separately: regular AI chat, AI agent chat, Generative View, and native/mobile serialization when shared serializers are changed.

## 5. Verify persisted state

After an action, use repository-native read-only inspection to verify that:

- the action/run exists and the expected artifact/action was created exactly once;
- `content` and `content_segments` contain the public representation;
- `content_raw` retains provider-facing/raw action data;
- display text is friendly and no raw handoff XML is exposed.

Do not claim success from UI text alone.

## 6. Coordinate workers

One worker owns environment setup and dependency installation. Other workers may run independent scenarios only after receiving its evidence manifest. Do not have multiple workers install dependencies, start/stop shared services, seed the same data, rerun the same focused suite, or request the same elevated permission.

## 7. Report and clean up

Report prerequisites and exact commands, browser results, persisted-state verification, screenshots, test commands/results, limitations, and a `passed`, `failed`, or `inconclusive` conclusion. Close browser sessions after QA; do not destructively clean the worktree.
