#draft #ai-written

# Monitorability needs revalidation

Monitoring is a safety property to test for a particular model and workflow. Earlier success does not entitle me to assume that a more capable successor will remain equally easy to monitor.

The chat ends with an important revision: the reported Astra evaluations weaken its earlier blanket confidence that suspicious reasoning will be plainly visible. Preserve that update rather than retaining only the reassuring summary written before it. The quoted model-specific benchmark figures are not reproduced here.

When assessing a monitor, distinguish what it sees—reasoning, actions, or the full trajectory—and whether failures arose normally or were deliberately elicited. An adversarial test can establish a capability without estimating how often it arises in ordinary use. Conversely, a quiet trace does not establish safe behaviour.

Detection also needs a response path. OpenAI's [misalignment monitoring documentation](https://developers.openai.com/api/docs/guides/safety-checks/misalignment-monitoring) explicitly notes that monitoring can miss problems or flag legitimate activity, and that asynchronous detection may happen after an action has completed. Stopping later calls does not undo earlier effects.

**Heuristic:** re-test after relevant model or workflow changes, retain independent permission boundaries, and specify what happens when a monitor flags a concern. Updating confidence in one safeguard need not settle every other link in a risk scenario.

Related: [[Authority in multi-agent systems]], [[Mechanisms before aggregate AI risk]].

Source: [shared chat](https://chatgpt.com/share/6ac2b15c-3948-83ed-9db4-33f5454143e2); the late qualification is part of the takeaway.
