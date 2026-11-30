# Model notes: November 2026

Checked against official documentation on **2026-11-30**. These are version-specific prompting observations, not a ranking or a guarantee of behavior. The core skill combines general coding practices with the model-specific workflow guidance below.

Read this reference when adapting prompts or diagnosing an agent's workflow. It is not a prerequisite for ordinary code changes.

## What current guidance changes

| Model and source | Relevant observation | Implication for this skill |
| --- | --- | --- |
| GPT-6 Astra: [Rethinking skills and prompts](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) | Elaborate recipes and mandatory document reading can constrain capable models. Repeated testing instructions can add unnecessary work, tentative stopping can still occur. | Keep context loading conditional, define completion, and avoid redundant process. |
| GPT-6.2 Astra and Sol: [Using GPT-6.2](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra) | The family guidance emphasizes completing authorized work. Its Astra section specifically addresses early handoffs under ambiguity and recommends room for reversible assumptions and project conventions. | State the desired result and actual decision boundaries. Let the agent resolve routine choices and complete the task. Do not assume every Astra observation applies identically to Sol. |
| Claude Fable 5.2: [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2) | Guidance addresses early stopping, unnecessary approvals, excessive delegation, and accumulated caution. Effort settings need fresh evaluation across versions. | Give a bounded completion target, keep approval rules concrete, and delegate selectively. Tune effort against actual tasks. |
| Claude Opus 5: [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) | Self-verification can compound with explicit rechecking rules. Scope expansion and eager delegation need limits. | Specify the behavior to establish and required checks, without mandating extra reviewer agents or repetitive checks. Keep the requested scope explicit. |
| Claude Opus 5.5: [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) | Opus 5 guidance remains a starting point, but the default effort changes from `high` to `medium`. Equal effort labels do not mean equal computation across models. | Re-evaluate inherited settings rather than universally forcing high effort or disabling thinking. |

## Applying the snapshot

- Keep provider-specific API parameters, context sizes, prices, and benchmark rankings out of the portable workflow. Host support and exact model versions determine what is available.
- When effort controls are exposed, start with the documented default. Compare correctness, completion, latency, and cost on representative tasks before changing it. More effort is useful only when it improves the outcome enough to justify its cost.
- Add instructions to correct demonstrated behavior. Remove obsolete scaffolding when a new model performs the behavior reliably without it, do not stack every provider's workaround into one prompt.
- Evaluate meaningful scenarios: a trivial edit, a bug requiring investigation, an ambiguous feature, a change spanning callers, a blocked check, and a task near an external action boundary. Look for appropriate decisions and working results, rather than particular wording or tool counts.
- For other models or newer releases, check the exact model's official documentation when tuning the workflow. Preserve the general principles and validate any transferred model-specific advice on actual tasks. This snapshot should not be presented as permanently current.

Anthropic's [general prompting guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) also separates common techniques from model-specific behavior and recommends rechecking techniques before transferring them across models.
