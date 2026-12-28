# Ultra Adaptativo

An independent Claude skill and three Claude Code profiles that adapt response length and verification to the task. Simple requests get a direct answer; uncertain problems receive more investigation. The instructions are in Portuguese and respect the requested language.

This is a community project, not an Anthropic product. It does not change your subscription, quota or message limit.

## How it works

The chat skill chooses a fast, balanced or deep approach for each request, unless you choose a mode. It separates checking depth from response length and avoids redundant tool calls when the available information is sufficient.

Claude Code uses three separate skills: ultra-rapido (low effort), ultra-equilibrado (medium), and ultra-profundo (high). They are distinct from the chat skill; behavior depends on the Claude Code version, model and organization settings.

## Install in Claude

Download [ultra-adaptativo.zip](./ultra-adaptativo.zip) from the repository or latest release. Keep it compressed. In Claude, open Customize > Skills > + > Create skill, choose upload, and enable ultra-adaptativo.

The ZIP contains ultra-adaptativo/SKILL.md. If downloading the whole repository, extract the outer archive first. If upload is unavailable, check Claude's skill requirements. After activation, start with "Use Ultra Adaptativo" and optionally request "modo rapido", "modo equilibrado", "modo profundo" or "automatico".

Try: "Use Ultra Adaptativo. Explain in two sentences why a transparent image needs PNG rather than JPEG."

## Install in Claude Code

Copy the three directories in [claude-code](./claude-code) to your project's .claude/skills/ directory. Each SKILL.md must be directly inside its profile directory, for example .claude/skills/ultra-rapido/SKILL.md.

Invoke a profile followed by your request, for example: /ultra-rapido Convert this list to JSON. Use /ultra-equilibrado for a localized fix, or /ultra-profundo to investigate a test that fails in parallel. Claude Code may also select a skill by description; effort applies to the turn in which the skill is used.

## Claude with and without the project

Without the project, Claude follows its normal instructions and settings. With the chat skill, extra instructions guide checking and response length. With a Claude Code profile, the chosen effort setting also applies. Neither guarantees a shorter or more accurate answer; compare the same tasks and settings.

## Token use and evaluation

No measured savings percentage is published yet. Loading a skill consumes input context; a shorter visible answer is not proof of lower total token use or cost. Results vary by task, model, tools, caching and repeated runs, and can be negative.

Evaluate paired runs on the same representative prompts, in fresh sessions with identical model, settings, tools and context. Repeat each pair, confirm the skill was activated, record provider-reported input, output and cache usage, and independently review answer quality. Include skill overhead, failures and negative results.

Savings (%) = 100 x (baseline total - skill total) / baseline total. A negative value means increased usage. Report per-task and aggregate totals, raw observations, conditions and quality results. Do not claim a general saving from a small or selectively reported sample.

## Contributing

Issues and pull requests are welcome, especially reproducible benchmarks, quality evaluations, installation fixes and translations. Share the model, version, prompt, settings, expected result and actual result. Please discuss major changes in an issue first, and do not post credentials or private data.

## License

MIT. See [LICENSE](LICENSE).
