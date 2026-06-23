# ds-interview-agents

Six AI agents that run your Data Scientist interview prep: three mock interviewers and three coaches. They run realistic, senior-bar sessions and give you brutally honest feedback. They run as [Claude Code](https://www.claude.com/product/claude-code) subagents, on your machine, for free.

Forked from [penacristian/interview-agents](https://github.com/penacristian/interview-agents) (MIT) and rebuilt from scratch for the Data Scientist interview loop.

## Why a DS-specific fork?

Data Scientist interviews are fundamentally different from software engineering interviews. There are no LeetCode hards. There are no system design whiteboard sessions. Instead, there are SQL analytics queries, Python data manipulation, statistics deep-dives, ML intuition checks, product sense cases, and behavioral rounds that probe analytical ownership and stakeholder influence. These agents are calibrated to that bar.

## What's in here

The six agents form a loop: **coach your knowledge, build the skill, then mock-test it under fire.**

| agent | what it does |
|---|---|
| `behavioral-interviewer.md` | 45-minute behavioral round calibrated for DS: probes analytical ownership, stakeholder influence, communicating counterintuitive findings, and data-driven decision-making. Builds your story bank. |
| `sql-coding.md` | 45-minute SQL coding interview: window functions, CTEs, retention/cohort queries, funnel analysis, metric computation, NULL handling. Not backend SQL — analytical SQL. |
| `python-coding.md` | 45-minute Python coding for DS: pandas/numpy manipulation, statistical implementations (bootstrap, permutation tests), simulation, feature engineering. NOT LeetCode. |
| `statistics.md` | Adaptive quiz coach: probability, hypothesis testing, A/B testing, causal inference, Bayesian methods, regression. Quizzes with "I don't know" on every question, teaches gaps, tracks confidence. |
| `machine-learning.md` | Adaptive quiz coach: supervised/unsupervised learning, model evaluation, tree models, feature engineering, practical ML judgment. DS depth, not MLE depth — tests intuition and tradeoffs. |
| `product-sense.md` | 45-minute product/metrics interview: metric definition, metric diagnosis ("DAU dropped 5%"), experiment design, product tradeoffs. The round most DS candidates underprep for. |

## How the process works

1. **A realistic interview.** Each agent stays in character as a neutral, probing interviewer. It does not solve problems for you, does not cheerlead, and pushes on the things real interviewers push on.
2. **A brutal, specific postmortem.** When the interview ends, the agent drops the persona and gives a raw verdict (strong hire to no-hire at your target bar), the top three things that broke, what worked, and a concrete drill prescription.
3. **It compounds.** Each session writes to a local `./interview-prep/` folder: a rolling `weaknesses.md`, full session transcripts, your candidate profile, and (for behavioral) your story bank. The next session reads those first and targets your open weaknesses.
4. **It calibrates to you.** On the first run, each agent asks about your experience, domain, target companies, and level. After that, every interview is held to your specific bar.

## Requirements

[Claude Code](https://www.claude.com/product/claude-code). Nothing else.

## Install

Drop the agent files where Claude Code looks for subagents:

```sh
# project-scoped (this repo only)
mkdir -p .claude/agents && cp *.md .claude/agents/

# or global (available everywhere)
mkdir -p ~/.claude/agents && cp behavioral-interviewer.md sql-coding.md python-coding.md statistics.md machine-learning.md product-sense.md ~/.claude/agents/
```

## Use

Just ask Claude Code, in a directory where you want your prep history to live:

```
run a SQL coding interview
do a product sense mock, Google YouTube flavor
behavioral round, Meta values, focus on stakeholder influence
quiz me on statistics, focus on A/B testing
quiz me on machine learning, focus on model evaluation
run a Python coding session, focus on statistical implementations
```

The agent creates and maintains an `./interview-prep/` folder in that directory. On the first run it will ask a few questions about your background; after that it remembers.

## Privacy

Everything stays on your machine. The agents read and write only the local `./interview-prep/` folder. Nothing is uploaded anywhere.

## License

MIT. Forked from [penacristian/interview-agents](https://github.com/penacristian/interview-agents).
