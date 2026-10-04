#draft #ai-written

# Synthetic data

The useful shift in the chat is from collecting whatever humans happened to write to designing training experience for a capability. Synthetic data can include generated problems, candidate solutions, tool interactions, simulated environments, and failure-recovery trajectories—not only longer reasoning traces.

A working loop is:

> Generate tasks → attempt them → check results → select or repair examples → train → repeat.

This broadens the curriculum we can construct. It does not make generated material automatically correct or informative. The generator, task coverage, environment, and verifier all matter; success against a weak check can teach the wrong behaviour.

Concrete examples: [Llama 3's training paper](https://arxiv.org/html/2407.21783v3#S4.SS3.SSS1) describes generated coding problems, execution feedback, and synthetic tool-use data. [DeepSeek-R1](https://arxiv.org/html/2501.12948v1#S2.SS2.SSS2) uses rule-based feedback for suitable maths and coding tasks, alongside other training stages.

**Question to retain:** where does the corrective information come from? A verifier or experiment can contribute a signal beyond the model's own plausibility judgement. Generating more descriptions cannot establish an unknown fact about the world.

Related: [[RL scaling, reliability, and limits (chat capture)]], [[LLMs]], [[dynamic_learning_in_ai_vs_biology]].

Source: [shared chat](https://chatgpt.com/share/6ac2b1c7-8ac8-83ed-8719-16194e9daabb). The loop is a framework, not a claim that indefinite self-improvement is established.
