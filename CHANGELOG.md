# Changelog

## 0.1.0 (2026-12-11)

- Initial release. Turns one agent rule (an AGENTS.md or CLAUDE.md line, a skill, a prompt) into a repeatable eval: a realistic task that never names the rule, a fresh repo copy per run, versions with and without the rule, scripted outcome and order graders, 5 runs per version, pass rates and a baseline to compare after each change. Never runs a real agent without the user's yes to the number of runs.
- Source credit: Daniel Moka (@dmokafa), *Eval Engineering 101*, https://x.com/dmokafa/status/2131025185046200740, restated in our own words. The reading thresholds in the helper's output are ours.
- `scripts/rule_eval.py`: `init`, `lint` (prompt leaks, missing control arm, fixture holding an instruction file, checks inside the repo copy, too few runs, graders that only look at order), `run` (fresh copy, empty home, per-version instruction file, timeouts counted as errors), `grade`, `score` (pass-rate bars, plain-language verdicts, baseline compare, `--json`). Standard library only.
- Overlap check done against Skillsmith skills: partly adjacent to `skill-eval-suite` (its ablation compares a whole skill with blind judges) and `harness-audit` (prunes a whole harness from past sessions); neither builds a scripted single-rule eval with a baseline. Close outside rival: `vltansky/agents-md-evals`.
- Tests: 44 script tests pass; `check_skill.py` 0 fail (0 warn with PyYAML installed); 12 trigger cases reviewed by hand, not executed in a live session; 11 eval prompts in `evals/evals.json`. Not yet run against a real agent: the bundled example uses a fake agent.
