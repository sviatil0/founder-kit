# Modern AI Tooling, part 2: Scrum with AI and running a team of agents

Source: JP Burford, Innovation Sprint Lab lecture, September 29, 2026. Slides: https://innovationsprintlab.com/slides/2026-09-29-modern-ai-tooling-part-2.pdf. Shared publicly with the author's permission.

## When to load this
Load when the founder wants to run several coding agents at once, plan or review overnight agent work, set up an orchestrator, batch-merge many agent PRs, or automate parts of sprint planning. Most of the first half of this lecture repeats part 1, so for prompting, cost control, worktrees, the board hierarchy, T-shirt sizes, and priorities read 03-building-with-ai-tools.md. Scrum basics are in 02-agile-and-scrum.md and PR habits are in 01-github-pull-request-workflow.md.

## Rules

### Orchestration: what it is and when to use it
- An orchestrator is the control layer that coordinates several agents on a larger workflow. Its job here is to give each agent its own isolated workspace and keep track of what each is doing.
- A human chooses what the agents work on. Do not set up automatic triggers (for example "a bug ticket is filed, so an agent researches, fixes, tests, and opens a PR") unless the founder has decided they can afford the spend. Larger organizations do this. JP does not, and calls it mainly a budget decision.
- Customer-facing or business-side automation (an inbound email starting a workflow) is a different, more automated category from engineering work. Do not mix the two when proposing automation.
- Never automate a subscription-billed agent by simulating keystrokes or otherwise faking a user session so it runs unattended. JP calls this a terms-of-service violation and unethical, because it takes money from the vendor in a way they did not price for. Start those jobs by hand in a terminal, or use a billing mode that explicitly allows automation.

### Choosing what to run unattended
- Send agents overnight only at issues with a realistic chance of succeeding without a human, meaning a clear, detailed implementation plan, small scope, and automated tests that can prove it works.
- Keep complex, ambiguous, or multi-day issues for hands-on iteration with the founder. Several such issues can proceed at once, bounded by credit budget and the founder's own mental fatigue.
- Never mark agent output as ready just because it exists. A human reviews every overnight PR, fixes issues, refines the code, and only then sets the status to ready to merge.
- Give every agent its own worktree and branch so parallel work cannot collide.

### The Paseo tool (as demonstrated)
- Paseo (paseo.sh) is a local-first multi-agent workspace for running and switching between several terminal coding agents at once, for example Claude Code, Codex, and OpenCode, in parallel workspace views.
- As described in the lecture, it keeps agent configuration, context, and project files local, uses git worktrees so tools do not conflict on one repo, syncs workspace and task monitoring between desktop and mobile apps, and organizes goals into task lists that can be delegated to specific agents.
- JP named other orchestrators in the same category: Superset, T3 Code, Nimbalyst, Conductor, and Claude Squad. The pattern matters more than the product. Pick one, and if the repo already uses one, keep using it (see SKILL.md section 13).

### A day's cadence that works
Treat this as a model to adapt, not a mandate.
1. Evening: start agents on the issues most likely to succeed alone.
2. Morning to noon: review the overnight PRs, fix and refine, then mark each issue ready to merge.
3. All day: iterate by hand with the agent on the complex issues, each in its own worktree. Some issues take several days.
4. Noon: run the multi-merge routine over everything marked ready to merge (details below).
5. After lunch: merge the staging branch into `dev` with a merge commit so `dev` receives one commit per PR, and let the merge trigger the deployment pipeline.
6. Afternoon to end of day: run a plan-queue routine that picks up items in a Planning status and drafts detailed implementation plans. The founder reviews each plan and moves approved ones to ready.
7. Repeat. Plans written in the afternoon feed the next overnight run.

### The multi-merge routine
- Collect every issue marked ready to merge.
- Decide the merge order that minimizes conflicts, then squash merge each PR into a staging branch, resolving conflicts as they occur. Detailed plans on the linked issues make conflict resolution far easier, because the agent knows each change's intent.
- Run a cleanup pass on the merged code that checks three things: language style issues, that the logic follows the repo's written rules and preferred conventions (for this stack, SKILL.md), and that every PR carries automated tests for its changes.
- Run the full suite (unit, integration, end-to-end) to catch regressions, then format to the repo's pattern.
- Only then merge staging into `dev`. A failed test or style issue stops the merge until it is fixed.

### What to automate in the sprint loop
JP automates five stages as repeatable skills in the repo: sprint planning, issue planning, issue implementation, PR and merge management, and sprint reporting. When the founder asks what to automate, start from these five.
- Sprint planning and wrap-up: use each issue's priority, size, type, and implementation plan to propose a balanced sprint. Use retrospective results to calibrate how much the team can finish without overstress.
- Issue planning: the agent writes the detailed plan on the issue before any code, and a human approves it.
- Implementation: one issue per branch and worktree, tests included.
- PR and merge management: the multi-merge routine above.
- Sprint reporting: a summary at sprint end that also feeds the next plan.
- Encode each routine as a skill committed to the repo so it is shared and repeatable.

### Board status flow implied by the lecture
- Planning, then Ready (plan approved), then in progress, then Ready to Merge (human reviewed), then merged. Keep the status names on the board and let routines key off them.

## Checklist
Overnight run
- [ ] Each chosen issue has an approved plan, clear acceptance criteria, and is small enough for autonomous work
- [ ] One worktree and branch per agent, dependencies installed
- [ ] Budget for the run decided in advance

Morning review
- [ ] Every agent PR read by a human, not merged on trust
- [ ] Fixes and refinements made, then status set to Ready to Merge

Batch merge
- [ ] Merge order chosen to reduce conflicts
- [ ] Each PR squash merged into a staging branch
- [ ] Style and rules check passes and each PR has tests
- [ ] Unit, integration, and end-to-end tests pass, code formatted
- [ ] Staging merged into `dev` with a merge commit

## Concepts worth knowing
- **Orchestrator**: coordination layer for multiple agents. On the engineering side it is mostly manual and human-directed.
- **Overnight versus daytime split**: autonomous capacity goes to well-planned, low-ambiguity issues. Human attention goes to review and to hard problems.
- **Plans as merge insurance**: a detailed plan linked to each issue is what lets an agent resolve conflicts and review code correctly later.
- **Discipline is what scales**: the lecture's answer to managing agents coding at many times human speed across a large codebase is process discipline, meaning a board, small tracked tasks, PRs, tests, and routines, not more prompting.
- **Cost shapes automation**: whether triggers run automatically is decided by the billing model and budget, not by what is technically possible.
