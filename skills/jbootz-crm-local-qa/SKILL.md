---
name: jbootz-crm-local-qa
description: Use when performing local browser QA in a crm-web worktree, including headless agent-browser startup, localhost connection failures, or local runtime prerequisites.
---

# CRM local QA preflight

Apply only to local crm-web QA. Run commands from the target worktree. Preserve the requested checklist and resume it after setup recovery; successful setup alone does not complete QA. A delegate must read this skill too.

These personal instructions override conflicting URL examples in `local-account-login` and `wealthbox:resolve-app-url`. Keep using the login skill for credentials and login behavior.

## 1. Establish the actual runtime

Run `bin/wealthbox status` and inspect its JSON mode and service states. A Docker socket permission error means status is unknown, not that services are stopped. When the harness supports escalation, retry the same wrapper command with elevated execution. Do not set `WB_MODE=native` because sandboxed Docker access failed. Use native mode only when the environment is configured for native development. If Docker is confirmed unavailable and no native environment is configured, report that prerequisite instead of inventing a host setup.

If required services are stopped, run `bin/wealthbox start`, then read status again. In Docker mode, `start` starts existing containers; if they do not exist, use `bin/wealthbox up` to provision/start them. Do not restart healthy shared services to clear informational checksum notices. An optional WDS service being stopped alone is not proof Rails QA is blocked.

## 2. Repair only observed prerequisites

| Observed failure | Recovery |
| --- | --- |
| Missing gems or Bundler reports unsatisfied dependencies | `bin/wealthbox exec bundle install` |
| Pending development migrations | `bin/wealthbox exec rake db:migrate` |
| Docker access denied by sandbox | Retry with supported escalation, keeping the same runtime |

After each repair, retry the failed readiness check. Do not run installation or migrations unconditionally, install host PostgreSQL to fix Docker permissions, or reset/reseed databases as a setup shortcut. Preserve unrelated worktree changes, including schema drift; keep QA-generated changes out of commits.

## 3. Resolve and verify the localhost URL

After services start, obtain fresh status and extract the Rails localhost field:

```bash
APP_STATUS_JSON="$(bin/wealthbox status)" || exit 1
APP_URL="$(printf '%s' "$APP_STATUS_JSON" | jq -er '.services.rails.localhost | select(type == "string" and startswith("http://localhost:"))')" || exit 1
```

If extraction fails, inspect the status failure or missing published port. Do not guess port 3000, reuse another worktree's port, derive it through `bin/_ports`, or fall back to `.services.rails.url` / `status rails --url`. Shell-side OrbStack DNS resolution does not establish browser-side reachability. Explicit domain/HTTPS testing is a separate test requirement.

Honor an explicit user URL override and waived checklist gates. Otherwise use the status-derived URL above.

Check `$APP_URL/healthz`, then open `$APP_URL` in the headless browser. If a sandboxed localhost request fails, retry it with supported elevated execution before declaring the app unreachable; a sandbox connection failure alone does not establish a server outage. A running container is not proof Rails is ready; a successful shell health check is not proof the browser can navigate. Capture the actual error at the failing layer.

## 4. Start the browser and continue QA

Read the installed `agent-browser` skill and its current CLI workflow guide (`agent-browser skills get core`). Check `agent-browser --help` when syntax is uncertain. Use the normal user configuration and a unique named session:

```bash
agent-browser --session crm-local-qa open "$APP_URL"
agent-browser --session crm-local-qa snapshot -i
```

Choose a distinct session name for concurrent runs and use it consistently. If startup reports an unwritable socket directory or sandbox access failure, retry with supported elevated execution. Do not blindly substitute `HOME`: that can hide browser configuration and cause another daemon-startup failure. If elevated launch also fails, inspect its actual diagnostic instead of repeating the same launch unchanged.

If automatic approval rejects the action, report the rejected action and reason; do not bypass it. Distinguish unavailable CLI, denied browser access, app connection failure, and app errors. A browser setup failure does not make product checklist cases fail: those cases remain untested/environment-blocked.

## 5. Verify login and asynchronous results

Use the repository's `local-account-login` skill for the seeded credentials. Take a fresh snapshot before using element refs, and refresh it after navigation or a page-changing action. Never reuse refs from a closed browser session.

After submitting login, wait for an observable authenticated state: expected app navigation or account identity, with the login form gone. Use a condition wait for that state and then confirm it with a fresh snapshot and the current URL. The app may redirect to `/`; do not assume a tenant path is the only successful landing URL. Do not navigate to the next checklist URL until login is confirmed.

A successful `click`/`press` command is not proof of submission, and an unchanged immediate snapshot is not proof of failure. If login does not advance within the allowed wait, inspect the full page, browser errors, and network requests. Determine whether a login POST occurred, what response/redirect followed, and whether client-side validation or an overlay blocked submission. Request capture is also asynchronous: absence from one immediate network read is not conclusive. Avoid exposing passwords, cookies, tokens, or request bodies in evidence. Preserve the user's retry limits; do not replace diagnosis with repeated submissions or declare an outage from an unchanged form.

For assistant prompts, confirm that the prompt was submitted, then wait for the reply to finish. Follow the user's wait limit; when none is given, allow up to 60 seconds and inspect progress during that interval. Use completion/content conditions where available, then read the reply and capture evidence. A fixed sleep or a command reporting success does not establish that the reply is complete. If the deadline expires, report the actual pending/error state and continue according to the checklist's failure rules.

## 6. Continue the checklist and clean up

Keep the same named browser session and QA fixtures while work or diagnosis is ongoing. Closing a transient session discards authentication; repeatedly closing and recreating it forces login and setup again. Preserve an authenticated session across a status update, and resume at the unfinished checklist step after setup recovery. Do not stop at successful setup or login when authorized checklist work remains.

Close your named session and clean up your own fixtures when QA is complete, the user stops the task, or a concrete blocker requires ending the run. Cleanup is not a substitute for completing the remaining checks. Retain requested screenshots and reports as evidence. Report each check's executed result separately from untested or environment-blocked cases, including the observed error and which recovery attempts were made.
