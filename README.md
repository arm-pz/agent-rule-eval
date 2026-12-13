# agent-rule-eval

Agent skill that tests whether one rule in your AGENTS.md or CLAUDE.md changes what your coding agent does. Builds an eval: a realistic task that never names the rule, a fresh repo per run, with-rule vs no-rule versions, scripted outcome and order graders, 5 runs each, pass rates and a regression baseline. From Daniel Moka's Eval Engineering 101. Works with Claude Code, Cursor and similar agents.

```
npx skills add arm-pz/agent-rule-eval
```

Also on ClawHub: https://clawhub.ai/arm-pz/skills/agent-rule-eval

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). The helper needs `python3` 3.9+ (standard library only).

Check it loaded: the skill `agent-rule-eval` appears in your agent's skill list.

## Ask it things like

- "Does my 'use TDD for bug fixes' line in AGENTS.md actually change what Claude Code does?"
- "I edited my CLAUDE.md and the agent seems to skip the test step. Did I break it?"
- "New model came out. Is my lint-before-commit rule still needed?"
- "Write an eval for this instruction: always add a changelog entry when you change the public API."

## What it does

1. Checks an eval is the right tool. If a hook or script can enforce the rule, it says so and stops.
2. Writes the versions: the full rule, the short rule, and no rule as the control.
3. Builds the test case from a real failure: a request in the user's own words (never naming the rule) and a fixture repo in the broken state.
4. Picks graders: a script on the final state first, an order check on the transcript only when the rule is about order. A run passes only when every grader passes.
5. Lints the eval, tells you how many agent runs it will cost and waits for your yes, then runs each version 5 times in a fresh copy with an empty home folder.
6. Prints pass rates per version, one plain line each (changes behavior, model already does it, rule does not work, worse than no rule, no clear difference), and saves a baseline so the next change can be compared.

```
python3 scripts/rule_eval.py init evals/my-rule
python3 scripts/rule_eval.py lint evals/my-rule
python3 scripts/rule_eval.py run evals/my-rule --dry-run
python3 scripts/rule_eval.py run evals/my-rule --model sonnet
python3 scripts/rule_eval.py score evals/my-rule --save-baseline
```

Try it for free first: `python3 scripts/rule_eval.py run examples/tdd-bug-fix --label demo` runs a bundled bug-fix eval against a fake agent, so no model is called.

## What it does not do

- Audit a whole instruction file or decide which parts to cut: use `harness-audit`.
- Build a suite and scorecard for a recurring loop from real history: use `skill-eval-suite`.
- Tune whether a skill's description triggers: use `tune-skill`.
- Enforce rules. If a hook can do it, write the hook.
- Write the rule for you, edit your real AGENTS.md or CLAUDE.md, or run an agent without your yes to the cost.
- Call a small sample proof. Five runs is a signal; the output says "no clear difference" when the gap is inside the noise.

## Credit

The method (an eval is a test for your instructions; test case, grader and score; the four rules of a good eval; version A/B with a baseline; rerun after every change) comes from Daniel Moka's article *Eval Engineering 101* on X: [x.com/dmokafa/status/2131025185046200740](https://x.com/dmokafa/status/2131025185046200740). This skill restates it in its own words and adds the helper script. The reading thresholds (2 of 5 runs apart is a real shift, 4 of 5 or better means the model already does it) are this skill's own rule of thumb, not the article's. Unofficial; not affiliated with the author.

## Nearby skills

`vltansky/agents-md-evals` also A/B-tests AGENTS.md and CLAUDE.md files, working through a whole file rule by rule and generating prompts from commit history. This one is narrower: it builds a single-rule eval with scripted graders and a baseline you rerun after every change. No GitHub repo, skills.sh listing or ClawHub skill used the exact slug `agent-rule-eval` when this was checked on 11 Dec 2026.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Ground rules, procedure, report and pre-send checklist |
| `scripts/rule_eval.py` | `init`, `lint`, `run`, `grade`, `score` for an eval folder |
| `scripts/test_rule_eval.py` | 44 tests: `python3 -m unittest discover -s scripts` |
| `references/eval-design.md` | Design rules, graders, reading a score, when to rerun |
| `references/eval-json.md` | Every `eval.json` field and grader option |
| `references/trigger-cases.md` | 12 trigger cases (6 should, 6 should not) |
| `examples/tdd-bug-fix/` | A runnable bug-fix eval with a fake agent and a hidden outcome check |
| `evals/evals.json` | Eval prompts for the skill itself |

## License

MIT-0. See `LICENSE`.
