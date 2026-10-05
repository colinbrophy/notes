#draft #ai-written

# Subagents need a reason

Keep a coherent task in one main agent by default. Add a separate process when it buys a specific benefit:

- **Review loops:** check the current result against sources, calculations, tests or explicit requirements; repair findings and check again. Make findings inspectable. Another agent's agreement is weaker feedback than a check tied to evidence, and shared model blind spots can remain.
- **Parallelism:** run separable work concurrently when speed, broader exploration or spare capacity justifies it. Throughput and reasoning quality are different gains; evaluate each against the total budget.
- **Context isolation:** give a bounded subtask its own working context when the useful result can return as a compact artifact with evidence and limitations.

For example, a coding task might need research into an unfamiliar API's retries, rate limits and idempotency. A research agent can inspect documentation and try examples, then return a short implementation note with citations, tested behaviour and unresolved questions. The main task consumes that result; the exploratory history remains available if a claim needs checking.

**Handoff test:** can the subtask return a useful artifact without needing the whole project state and repeated negotiation? If the agents repeatedly need each other's assumptions, separation may add more coordination than it saves. Include duplicated context, handoff costs and any loss of reuse when assessing economy.

Keep planning and execution together while shared understanding remains necessary. Moving to a cheaper executor halfway through must earn the cost of reconstructing that understanding. A separate plan can be useful when it is itself an artifact worth reviewing before implementation; a finished table needing conversion is another naturally bounded handoff.

Choose structure to solve an observed bottleneck. Agent count and specialist role labels are poor measures of workflow maturity. Revisit workflow stages as capabilities change and remove those whose purpose has disappeared. Minimal structure reduces the machinery that can become obsolete.

Related: [[End-to-end agent workflows]], [[AI coding agents]], [[Authority in multi-agent systems]], [[Parallel machines, serial attention]].

Source: [shared chat](https://chatgpt.com/share/6ac3f243-423c-83ed-9560-82ee93fe2f2e) and its [expanded version](https://chatgpt.com/share/6ac3f9e0-a710-83ed-a020-eba0c0b5dd34), distilled into workflow heuristics. [Anthropic's research-system account](https://www.anthropic.com/engineering/multi-agent-research-system) provides a concrete example of compact handoffs and the costs of shared context and dependencies.
