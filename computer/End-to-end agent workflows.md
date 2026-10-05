#draft #ai-written

# End-to-end agent workflows

A coding agent can do more than write code: it can build tools, operate other systems, inspect the results and revise them. The user can delegate a whole workflow rather than supervise every step.

## What changes for the user

- **Ask for the outcome**, not just assistance with individual steps. The agent can coordinate the tools needed to get there.
- **Missing tools need not be a blocker.** Ask the agent to build a controllable tool when existing apps do not fit.
- **Delegate review and revision too.** Producing a first draft is only part of the job.
- **Keep direction and consequential choices.** Supply constraints, choose between alternatives, and judge whether the outcome actually serves your purpose.
- **Prepare for unattended execution.** Accounts, permissions and usage limits can stop an otherwise capable workflow.

## Familiar review loops, broader application

The same [[AI coding agents|coding-agent]] loop applies beyond code: create → separate reviewer → fix → verify.

**Review the actual result, not just the implementation or the agent's report.** For software that might mean running it; for a video, inspecting rendered frames. The artifact changes, but the feedback loop is familiar.

Bounded review is not guaranteed convergence. A final unreviewed fix remains unverified, and agent reviewers do not replace your final judgement.

Set acceptance criteria, review scope and a review budget before the loop. Recheck repairs within that scope; stop when the criteria are met or the budget is exhausted, recording unresolved findings. See [[Subagents need a reason]] for when a separate checking context is useful.

A stronger reviewer does not automatically justify lighter evidence gathering. If it sees only a selected summary, it may never encounter evidence the first pass missed. For research, give the reviewer access to original sources, the search record and unresolved questions, with scope to reopen the investigation.

## Make corrections reusable

When the same failure recurs, examine the original output and corrections. Identify the failure mode and propose the smallest instruction or check that would prevent it. Save an adopted rule where the workflow actually reads it, with an example of the desired behaviour. Verify it on later work; a saved instruction is not evidence that the problem is solved.

Distilled from a [shared chat](https://chatgpt.com/share/6ac3f243-423c-83ed-9560-82ee93fe2f2e).

## Cost per satisfactory result

Judge efficiency by the cost of reaching an acceptable result: model usage, tool calls, retries, waiting, verification and my attention. A cheaper attempt saves little if recovery requires repeated supervision.

Cheap, reliable checks make cheaper attempts more attractive. When errors are hard to detect, weigh their consequences and the cost of review more heavily. Check what the feedback actually covers: passing tests does not establish every requirement, and a plausible synthesis does not establish that the search was complete.

Use a simple default while it meets my needs. Optimise routing when quality, cost, latency or usage limits become a real constraint; manual switching and maintaining a complicated workflow have costs too.

Treat model choice and reasoning effort as settings to compare on representative tasks. Use the same inputs, judge the completed results and keep the lightest setup that meets the quality bar. A universal escalation ladder is less useful than evidence from my workload.

Distilled from a [shared chat](https://chatgpt.com/share/6ac2b31d-4b9c-83eb-acdf-1af5c9e59ad0), with the comparison approach supported by [OpenAI's model-selection guidance](https://developers.openai.com/api/docs/guides/model-selection).

## Example: BLISS

Claude coordinated music and video generators, built a Windows XP animation renderer, and used chapter-level review/fix passes. The human supplied direction and chose the song. A permission prompt reportedly caused a nine-hour stall; the final polish was not independently reviewed.

Source: [BLISS production folder](https://drive.google.com/drive/folders/1aIbRs2f6sVpCxO4TGoBfBpaZXgHngphJ). Captured from our discussion; production details have not been independently rechecked here.
