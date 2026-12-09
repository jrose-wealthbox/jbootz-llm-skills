---
name: jbootz-wb-create-or-update-luna-qa-checklist
description: Find, create, or refresh the QA Steps in a Wealthbox pull request so Luna or another fast agent can execute them against a known commit.
---

# Maintain a Luna-ready PR checklist

## Find the destination first

1. Identify the current branch and its remote repository. Look up its open GitHub PR, including drafts. Match the head repository as well as the branch when forks are involved. If lookup fails, report the access error. Only a successful lookup can establish that no open PR exists.
2. If there is no open PR, offer to create one and wait for the user's answer before researching scenarios, writing fixtures, or drafting QA steps. If they decline, **stop** and explain that the checklist belongs in the PR description and there is no PR to hold it. If they accept, follow the repository's PR conventions, then confirm the open PR before continuing.
3. Read the PR body, base, and published head SHA. Find the existing section by its Markdown heading (for example, `QA Steps`, `QA Checklist`, or `Test Plan`). Inspect its nested subsections through the next heading of equal or higher level, ignoring heading-like lines inside code fences. Keep the existing heading. If the body has a checklist elsewhere, reuse it. If there is none, create `## QA Steps`.

## Decide what needs updating

- Look under the heading for a sentence identifying the commit used to generate the checklist. Recognize equivalent wording and resolve abbreviated hashes unambiguously. A checked box records an execution result. The generation sentence records which code the author reviewed.
- If the marker matches the PR head and the checklist covers the acceptance criteria with executable steps, report that it is current and link the PR. Fill concrete gaps even when the marker matches.
- For an older reachable marker, inspect the changes from that commit to the published head and check existing cases against the current PR scope. If the marker is missing, ambiguous, unreachable, or from a rewritten history, review the full base-to-head PR diff. Use linked acceptance criteria and the implementation at the published head. Local-only changes do not belong in the checklist.
- Keep applicable hand-written cases and their recorded results. Add or revise affected cases and leave new or materially changed checks unchecked. Retain useful existing evidence with its original revision when known. If only the marker needs refreshing, keep the checklist text intact.

## Write for the executor

Put everything Luna needs in the PR body, or point to an exact path already present at the published head. Assume the executor has the repository and PR but none of the author's conversation.

- Give prerequisites in execution order, including working directory, runtime commands, flags, user, role and workspace. Prefer `bill@patriot.com` when that account exists and has the required access. Otherwise give a verified test account or instructions to provision one. Use the project's local sign-in flow and give an observable way to confirm the correct session.
- For crm-web, consult `jbootz-crm-web-qa-checklist` for plan details and `jbootz-crm-local-qa` for current local runtime, URL and login conventions. Include the concrete commands Luna needs in the PR. For other projects, derive commands from their own repository.
- When scenarios require Rails data, include a complete, copy-pasteable Rails runner seed script and its exact invocation from the worktree root, using the project's runner wrapper where applicable. Verify models, associations, validations, and permissions against the target revision. In crm-web, wrap tenant-scoped initialization in `Current.set_user(user) { ... }`. Identify fixture records by run so retries are safe. Print the IDs, names, or URLs the steps will use and explain how to carry them into later commands.
- When setup or execution leaves data or changes settings, include the matching cleanup script and invocation. Scope deletion to records created by this run, restore any pre-existing values changed during QA, and give a read-only check with its expected result. Cleanup must also work after a partially completed run.
- Use one unchecked box per independently reportable case. Give the starting page or state, exact labels or commands, input values, actions in order, and the observable result that determines pass or fail. For asynchronous behavior, specify what signals completion and what to inspect on timeout. Cover the main flow and affected edge cases. For backend changes, give a concrete observation such as a persisted value, job payload, or query count.
- Include a handoff instruction **in the checklist**: if stuck, Luna should ask Sol or Opus for help with the PR/head, case, failing step, exact error or observed state, and what it already tried. If direct delegation is unavailable, surface that request to the user. Leave blocked checks unchecked and continue independent cases when possible.

## Publish and verify

Place one sentence directly below the QA heading: `Generated against <full published head SHA>.` Substitute the real SHA. Replace any equivalent generation sentence in the section and preserve unrelated commit references.

Immediately before editing, re-read the PR head and body. If the head moved, reassess the intervening changes. If the body changed, apply the QA edit to the latest text and preserve concurrent edits. Change only the checklist and its marker. When using the GitHub CLI, provide the full updated Markdown via `--body-file` to preserve code fences and newlines.

Read back the PR description and head. Confirm that the checklist is under the intended heading, the single generation marker matches the reviewed head, scripts and checkboxes render as Markdown, and surrounding sections are intact. Report the PR link, reviewed SHA, and whether the checklist was created, refreshed, or already current. Checklist publication alone does not establish that QA passed.
