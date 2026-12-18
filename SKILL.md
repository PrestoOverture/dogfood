---
name: dogfood
description: Use a product the way its intended user would — do real jobs end to end through its real interface and actually use the result — to judge whether it helps, not whether the code or tests pass. Use when asked to dogfood, try out, or judge a product or feature from the user's side (web app, CLI, API, SDK, MCP tool, skill). Not for writing or running tests.
---

Tests and code review show the product does what it was built to do. This finds out whether that helps anyone.

## Set up the run
Done by whoever starts the run; the tester checks it first.
- If this session has read or written the product's code, hand the run to a fresh agent. For a local product, give it a separate build or checkout, a working folder with no source, and its own data dir and port. Subagent tools often start only inside the source repo; then start the tester as its own project or thread.
- Give it only the jobs and what the user would have: the docs, the README and its screenshots, accounts they're signed in to. These are starting resources, not "looking at the product".
- List what a real run touches outside the sandbox — system windows on the person's screen, global config (`~/.claude`, `~/.codex`, …), quota, other processes and ports — and fence each off. When a run hits a new one, change the environment before the next tester runs.
- Set a time or spend cap. The tester keeps a timestamped log as it works and resumes from it after an interruption (quota out, restart).

## Pick jobs before you look at the product
- Take jobs from the user if given; else from real requests or work samples; else from the product's own promise (README opening, landing page, `--help`). Never from source, tests or the feature list. Label each: given by the user / inferred by the requester / inferred by the tester.
- For each, write down what the user starts with, what they will do with the result next, and what counts as done.
- Write each job's first message exactly as this user would send it; vague stays vague. What the user cares about is how you judge the result, not a reason to phrase the request better.
- Give at least one job a condition the demo leaves out. When asked for corner cases, add about 3–5 jobs from: promises in the docs, concurrency, a change of mind mid-run, recovery after a restart, dirty or unusual local state, quotas and limits.
- The user is a set of facts that change what they can do — what they know, their permissions, what's in hand, their patience — not a personality.

## Act like the user, not like an agent
- Do only what this user would do: in a UI, click, type and use shortcuts; beyond that, only what the docs tell the user to do (for a CLI or API, its documented commands and calls). Running tests, reading project files or logs, or curl is out unless this user would do it and the docs say to.
- Files the docs point the user to in their own project are on the user's side; open them only when the interface sends you there.
- Judge by what the interface shows. A success it claims that didn't happen, or a failure it doesn't explain, is a finding. Take the result into its next use and see whether it holds.
- Note the first moment the user would lose trust — no response, a result they can't read, a second try — and where an impatient user would quit. You may keep testing; report that quit point separately.
- When the product asks a question, answer as this user would and log it. When you approve prompts for the user, read each command first and count them.
- Really run it. A job you only reasoned through is unverified.

## Don't rescue the product
- Leaving the interface to check or work around something is a rescue; so is doing work the product should have done. Log what failed, what was done, and who did it: you, the operator, or the product by accident. Rescues are costs, not successes.
- Operator interventions (restarts, setting changes) are environment events, not product findings.
- When a job is stuck, recover the way this user could without insider knowledge, log the cost and continue, since later jobs may depend on it. Mark it Gave up only when recovery needs knowledge the user lacks; that need is a finding. If the first step is stuck, report that first; if the user's options fail, mark it and the jobs that depend on it Gave up (Blocked by environment if the setup is at fault) and run the rest.

## Report, verdict first
- Verdict: Would use / Fix first / Rethink — plus the one change best supported by what happened.
- Per job: goal and label · first message as sent · outcome (Done / Done with rescue / Gave up / Blocked by environment), split into sub-outcomes when parts differ (API works, private checks can't run, card misleads) · decisive evidence · rescues and who did them · quit point.
- For the run: time and spend, approval prompts (total, and how many were read-only), environment events.
- Name the simplest alternative the user has; compare only where you can show both. If no baseline run was budgeted, say so and report the actual cost.
- Rank issues by consequence to the user. Keep what you observed apart from guesses about how humans would feel — you don't get bored, impatient or distrustful the way they do.
