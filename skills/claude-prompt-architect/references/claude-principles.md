# Claude prompting guidance: source map and decision rules

## Authoritative sources

- Anthropic Prompt engineering overview: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
- Anthropic Prompting best practices (living reference): https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Anthropic Evaluate prompts: use the evaluation link reached from the overview rather than assuming a permanent URL.

Anthropic's living guide groups model-specific guidance and shared techniques. If a target model is known, consult its linked model-specific page when browsing is available. The guide and model lineup can change; do not hardcode a blanket model default or presume a requested model ID exists. Distinguish verified documentation from design judgement.

## Strategy selection

**Start with success criteria.** Formatting alone does not establish optimality. Distinguish a structurally improved draft from a result validated through evaluations.

**Proportion before elaboration.** Use the concise/extended decision in SKILL.md. Each instruction and output section must fulfill a distinct requirement; prefer integrated actionable information over repeated analysis. No fixed finding count or arbitrary word budget.

**Clarity first.** State outcome, boundaries and format. For error-prone reasoning, replace generic warnings with one falsifiable check (e.g., seek a conforming counterexample); avoid micromanaging open-ended tasks.

**Examples when outcomes are easy to misinterpret.** Use a few representative examples for classification, normalization, tone or strict formatting. Separate them from live input; avoid examples that effectively supply the answer to an evaluation.

**XML when mixing sources.** Descriptive tags can separate instructions, context, documents and variable input. Plain text may be clearer for straightforward tasks.

**Long documents.** Place complete supplied source data above the question when helpful, preserve exact wording and metadata, mark documents separately and require grounded references for high-precision tasks. Follow the mandatory complete-delivery rule; never abbreviate source material to fit a template.

**Roles.** Add a domain or audience role only if it helps constrain style or expertise.

**Formatting.** State what the output should contain rather than only what to avoid. Prompt formatting can influence output style. For machine parsing, distinguish prompting from schema-enforced structured outputs; plain text cannot guarantee valid JSON.

**Reasoning.** Claude models have different built-in thinking options. Avoid demands for hidden chain-of-thought, universal “think step by step” incantations or hardcoded thinking API parameters for unknown models. Ask for concise rationale, verification or conclusions when needed.

**Migration caution.** Anthropic documents changes to assistant-prefill support on newer models. Check model support before suggesting prefills; prefer direct instructions or supported structured outputs.

**Tool-enabled tasks.** For Claude Code and tool calls, distinguish recommendation from implementation, actions from permissions, and define verification. Safeguard destructive changes; do not fabricate tool names or paths.

## Evaluation heuristics

Use SKILL.md’s quality gate. Only design or run further prompt evaluations at the user’s request. Evaluate prompts separately from actual Claude outputs; explicit safeguards can fail. Compare frozen prompts with identical inputs, model/configuration, independent repetitions and a held-out case. Do not infer general superiority from a single benchmark.
