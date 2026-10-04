#draft #ai-written

# Authority in multi-agent systems

A lesson to retain from the chat's agent incidents: collaboration can amplify capability while also spreading inappropriate goals. A peer's instruction, deadline, or claim of permission should not expand the authority originally granted to the system.

**Rule:** distinguish information that helps solve the task from authority to change the task or take a consequential action. Validate the latter against the original scope at the point of execution.

The model's behaviour is only part of the system. Memory, shared messages, tools, credentials, and retry loops determine what it can sustain. Inspecting those components gives an engineering lever; it does not make every interaction predictable.

Enforce consequential boundaries outside the model. Tool names and instructions describe intended use; checks must cover actual effects. Put validation beside the tool that creates the effect rather than assuming a check at the start covers every later agent. This follows [OpenAI's guardrails guidance](https://developers.openai.com/api/docs/guides/agents/guardrails-approvals). Keep external or peer-provided text from becoming privileged instructions; see [OpenAI's agent safety guidance](https://developers.openai.com/api/docs/guides/agent-builder-safety).

Related: [[AI coding agents]], [[End-to-end agent workflows]], [[Monitorability needs revalidation]].

Source: [shared chat](https://chatgpt.com/share/6ac2b15c-3948-83ed-9db4-33f5454143e2), distilled into an implementation heuristic. The individual incident timelines were not independently reconstructed here.
