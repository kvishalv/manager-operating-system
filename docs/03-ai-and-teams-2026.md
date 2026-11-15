# AI and engineering teams: what the evidence shows (November 2026)

The labs that build the models are also the heaviest users of them. What they publish about their own teams is the best early signal of where other teams are going. This page summarizes it, then says what a manager should expect and do.

Retrieved: 2026-11-15. Numbers are as published; most are self-reported or come from unusually heavy users.

## What the published evidence says

### 1) Use is near-universal; full hand-off is still small
- Anthropic engineers reported using Claude in about 59% of their work and a +50% productivity gain, up from 28% and +20% a year earlier. Most said they could **fully** delegate only 0–20% of their work. ([Anthropic, Dec 2025](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic))
- Google said 75% of new code is AI-generated and approved by engineers, up from 50% in fall 2025. ([DevOps.com, Apr 2026](https://devops.com/google-ceo-says-75-of-new-code-is-ai-generated))
- DORA's survey of about 5,000 professionals found about 90% use AI at work. ([DORA 2025](https://dora.dev/dora-report-2025/))

**So what:** "Do we use AI?" is no longer the question. "What do we fully hand off, and who checks it?" is.

### 2) People delegate what they can check
- Engineers hand off work that is easy to verify, low-stakes, repetitive, or boring. They keep design, strategy, and judgment. ([Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic))
- Press coverage of a DeepMind internal assessment (Oct 2026) reports automation is strongest in well-specified, verifiable tasks and weakest in open-ended research judgment, with no significant end-to-end speed-up of ML research despite most code being AI-written. Primary report not reviewed here. ([coverage](https://www.tokenpost.com/news/technology/32936))

**So what:** the limit on delegation is how fast and cheaply you can check the result. Investing in tests, evals, and clear specs raises that limit.

### 3) Engineers become supervisors of several agents at once
- At OpenAI, only about 11% of heavy users ran a single agent workflow at a time; about 29% ran five or more in parallel at some point. Median agent run time per employee was 2.5 hours a day. ([Johnston et al., Jun 2026](https://arxiv.org/abs/2606.26959))
- At Anthropic, autonomous tool calls in a row rose from about 10 to 21 between Feb and Aug 2025, while human turns per session fell. One engineer said over 70% of their work is now review and revision. ([Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic))
- The Codex paper argues supervision, review, and integration of agent output become the core of the work. ([Johnston et al.](https://arxiv.org/abs/2606.26959))

**So what:** review capacity is the new bottleneck. Plan for it like you plan for on-call.

### 4) Teams write down their context and reuse workflows
- Teams keep a shared context file for agents (CLAUDE.md, AGENTS.md) in the repo, with conventions, business rules, and known quirks the agent cannot infer from code.
- At OpenAI, 96% of active Codex users invoked a reusable "skill" in one week, versus about 30% in other organizations. ([Johnston et al.](https://arxiv.org/abs/2606.26959))

**So what:** written team knowledge used to be nice to have. Now it directly changes output quality.

### 5) Mentorship and skills are at risk
- Claude became the first stop for questions that used to go to colleagues. Juniors ask seniors less. Some engineers worry about losing the skills they need to supervise the agent: the "paradox of supervision." Some deliberately practice without AI. ([Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic))

**So what:** growth no longer happens by default. The manager has to design it.

### 6) AI amplifies the team you already have
- DORA's central finding: AI magnifies the strengths of high-performing organizations and the problems of struggling ones; stability can suffer as speed rises. ([DORA 2025](https://dora.dev/dora-report-2025/))
- In a controlled study, experienced open-source developers were 19% slower with early-2025 AI tools while believing they were faster. ([METR, Jul 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/))

**So what:** measure outcomes, not feelings or output counts.

### Caveat
The labs are not typical. Their people have unlimited access, the newest models, and strong incentives to use them. The OpenAI and Anthropic authors both say so. Expect most teams to be 6–18 months behind these patterns.

## What to expect in 2027 (my reading, not a forecast from the sources)
- **Smaller teams, wider spans.** Fewer engineers per project; managers with more reports or several small pods. Claims vary widely and no solid research gives one right number.
- **Review is the job.** Reviewer load, not writing speed, limits throughput.
- **Roles blur.** Designers and PMs ship code; engineers do more product and design work.
- **Junior pipeline under pressure.** Teams that skip junior growth will lack the people who can supervise agents later.
- **Agents that act.** More agents with permission to change systems, which raises the stakes for guardrails and audit.

## What to do this quarter
1. Write the team's agent context file. → `modules/06-ai-native-teams/templates/agent-context-file.md`
2. Map what each kind of work can be delegated to. → `modules/06-ai-native-teams/templates/delegation-map.md`
3. Plan review capacity and team shape. → `modules/06-ai-native-teams/templates/team-shape-and-review-capacity.md`
4. Design growth for juniors on purpose. → `modules/06-ai-native-teams/templates/growing-engineers-with-agents.md`
5. Track the outcome signals. → `modules/06-ai-native-teams/templates/measuring-output-with-ai.md`
