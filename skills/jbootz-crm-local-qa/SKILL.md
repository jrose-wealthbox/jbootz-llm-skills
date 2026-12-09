---
name: jbootz-crm-local-qa
description: Use when performing local browser QA in a crm-web worktree, including headless agent-browser startup, localhost connection failures, or local runtime prerequisites.
---

# CRM local QA preflight

Apply only to local crm-web QA. Run commands from the target worktree. Preserve the requested checklist and resume it after setup recovery; successful setup alone does not complete QA. A delegate must read this skill too.

This skill is the single source for runtime, URL, browser-session, and login mechanics. Plan-driven QA (`jbootz-crm-web-qa`) applies it first. These personal instructions override conflicting URL examples in `local-account-login` and `wealthbox:resolve-app-url`. Keep using the login skill for credentials and login behavior.

## 1. Establish the actual runtime

Run status as a standalone tool invocation from the worktree root:

```bash
bin/wealthbox status
```

Keep the spelling `bin/wealthbox status` or `./bin/wealthbox status` so the personal allow rule matches. Do not embed it in a variable assignment, command substitution, redirection, pipeline, or larger script: those forms can prevent the narrow prefix rule from matching. Do not suppress stderr or replace a failed status command with empty output.

Read the returned JSON and record `mode`, service states, and `services.rails.localhost`. A Docker socket permission error means status is unknown, not that services are stopped. When the harness supports escalation (in Codex, `sandbox_permissions: "require_escalated"`), retry the same standalone command elevated once; do not broaden Docker permissions or change socket permissions. Do not set `WB_MODE=native` because sandboxed Docker access failed. Use native mode only when the environment is configured for native development. If Docker is confirmed unavailable and no native environment is configured, report that prerequisite instead of inventing a host setup.

Run `bin/wealthbox up -d --wait` as a separate invocation only when valid status shows Rails stopped, status lacks a usable localhost URL, the health check in Step 4 fails, or the request explicitly requires restart/rebuild. It is detached and waits for health. Then run `bin/wealthbox status` once more and read the fresh JSON. If a later check shows a stale or unhealthy stack, run it once and re-check; do not repeat speculatively. Do not start or restart services merely because status access was denied, or restart healthy shared services to clear informational checksum notices; inspect shared-service configuration warnings first. An optional WDS service being stopped alone is not proof Rails QA is blocked.

## 2. Repair only observed prerequisites

| Observed failure | Recovery |
| --- | --- |
| Missing gems or Bundler reports unsatisfied dependencies | `bin/wealthbox exec bundle install`, then `bin/wealthbox exec bundle check` |
| Missing JavaScript packages | The repository-approved Yarn install through `bin/wealthbox exec`, then retry the original command |
| Pending development migrations | `bin/wealthbox exec rake db:migrate` |
| Docker access denied by sandbox | Retry with supported escalation, keeping the same runtime |

After each repair, retry the failed readiness check. Never run bare `bundle`, `rails`, `rake`, `yarn`, `npm`, `npx`, or `docker compose`. Do not run installation or migrations unconditionally, install host PostgreSQL to fix Docker permissions, or reset/reseed databases as a setup shortcut. Preserve unrelated worktree changes, including schema drift; keep QA-generated changes out of commits.

## 3. Resolve the localhost URL

Use `services.rails.localhost` from the latest status JSON; it must start with `http://localhost:`. If it is missing, inspect the status failure or missing published port. Do not guess port 3000, reuse another worktree's port, derive it through `bin/_ports`, or fall back to `.services.rails.url` / `status rails --url`. Shell-side OrbStack DNS resolution does not establish browser-side reachability. Explicit domain/HTTPS testing is a separate test requirement.

Honor an explicit user URL override and waived checklist gates. Shell variables do not persist between tool calls: set `rails_url` to the observed value in each invocation that needs it, never a guessed port or domain.

## 4. Start the browser and check health

Read the installed `agent-browser` skill and its current CLI workflow guide (`agent-browser skills get core`). Check `agent-browser --help` when syntax is uncertain. Use the normal user configuration and the worktree-scoped session, which is stable per worktree and distinct across concurrent worktrees. Re-export it in each new shell:

```bash
rails_url="<services.rails.localhost from the latest status JSON>"
export AGENT_BROWSER_SESSION="$(agent-browser session id --scope worktree --prefix crm-qa)"
agent-browser open "$rails_url/healthz"
agent-browser get text body
```

Healthy output is exactly `success`; anything else (an error list, routing error, or connection failure) is unhealthy. The route is `/healthz`; crm-web has no `/healthcheck`. Do not probe with `curl`, `python3`, or another ad-hoc HTTP client: permission review and sandboxes routinely deny those against local servers. A running container is not proof Rails is ready. Capture the actual error at the failing layer.

If startup reports an unwritable socket directory or sandbox access failure, retry with supported elevated execution. Do not blindly substitute `HOME`: that can hide browser configuration and cause another daemon-startup failure. If elevated launch also fails, inspect its actual diagnostic instead of repeating the same launch unchanged.

If automatic approval rejects the action, report the rejected action and reason; do not bypass it. Distinguish unavailable CLI, denied browser access, app connection failure, and app errors. A browser setup failure does not make product checklist cases fail: those cases remain untested/environment-blocked.

## 5. Verify login and asynchronous results

Use the repository's `local-account-login` skill for the seeded credentials. Never reset a seeded user's password through admin. Take a fresh snapshot before using element refs, and refresh it after navigation or a page-changing action. Never reuse refs from a closed browser session.

After submitting login, wait for an observable authenticated state: expected app navigation or account identity, with the login form gone. Use a condition wait for that state and then confirm it with a fresh snapshot and the current URL. The app may redirect to `/`; do not assume a tenant path is the only successful landing URL. Do not navigate to the next checklist URL until login is confirmed.

In headless agent-browser, clicking "Log in to Wealthbox" or pressing Enter has been observed to send no login POST, and `requestSubmit()` has sometimes produced only `GET /passwordless_login`. If the network log shows no `POST /users/login`, submit the native form directly: `agent-browser eval '(() => { document.querySelector("input[type=password]").form.submit(); return "ok"; })()'`, then wait for `networkidle` and confirm that the URL left `/login`. The landing URL is the tenant root, such as `/1`.

A successful `click`/`press`/`eval` command is not proof of submission, and an unchanged immediate snapshot is not proof of failure. If login does not advance within the allowed wait, inspect the full page, browser errors, and network requests. Determine whether a login POST occurred, what response/redirect followed, and whether client-side validation or an overlay blocked submission. Request capture is also asynchronous: absence from one immediate network read is not conclusive. Avoid exposing passwords, cookies, tokens, or request bodies in evidence. Preserve the user's retry limits; do not replace diagnosis with repeated submissions or declare an outage from an unchanged form.

Sessions can expire during long runs. Whenever a snapshot shows the sign-in page, log in again and repeat the interrupted step; an expired session is never a reason to mark later cases blocked.

For assistant prompts, confirm that the prompt was submitted, then wait for the reply to finish. Follow the user's wait limit; when none is given, allow up to 60 seconds and inspect progress during that interval. Use completion/content conditions where available, then read the reply and capture evidence. A fixed sleep or a command reporting success does not establish that the reply is complete. If the deadline expires, report the actual pending/error state and continue according to the checklist's failure rules.

## 5a. App and browser mechanics

- Tenant routes need the tenant prefix: `/<tenant_id>/organization_settings/...`. Without it, the request returns 404 or a routing error page. Find a path with `bin/wealthbox exec rails routes 2>/dev/null | rg <name>`; do not guess.
- All `agent-browser eval` calls on a page share one global scope, so a second `const form` fails with "already declared". Wrap each script in `(() => { ...; return value; })()`.
- Call JSON endpoints from inside the logged-in page with `fetch`, `credentials: "same-origin"`, and the `X-CSRF-Token` header from `meta[name=csrf-token]`. Do not use host-side HTTP clients.
- To simulate a stale or forged form field, add a hidden input to the real form and submit it. Read `new FormData(form)` before submitting to prove that the field was sent.
- Read-only DB checks: run `bin/wealthbox runner '<ruby>' 2>&1 | rg '^\{'` and print one `.inspect` hash. The runner output includes SQL debug lines and compose notices, so filter them out.
- If the PR's QA plan has an "Agent notes" section, a fixture setup script, or a cleanup script, use them before you build fixtures by hand.

## 6. Continue the checklist and clean up

Keep the same browser session and QA fixtures while work or diagnosis is ongoing. Closing a transient session discards authentication; repeatedly closing and recreating it forces login and setup again. Preserve an authenticated session across a status update, and resume at the unfinished checklist step after setup recovery. Do not stop at successful setup or login when authorized checklist work remains.

Close your session and clean up your own fixtures when QA is complete, the user stops the task, or a concrete blocker requires ending the run. Cleanup is not a substitute for completing the remaining checks. Retain requested screenshots and reports as evidence. Report each check's executed result separately from untested or environment-blocked cases, including the observed error and which recovery attempts were made.
