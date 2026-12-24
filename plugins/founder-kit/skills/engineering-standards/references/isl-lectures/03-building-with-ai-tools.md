# Modern AI Tooling: A Practical Example (part 1)

Source: JP Burford, Innovation Sprint Lab lecture, September 22, 2026. Slides: https://innovationsprintlab.com/slides/2026-09-22-modern-ai-tooling.pdf. Shared publicly with the author's permission.

## When to load this
Load when the founder is deciding how to work with an AI coding agent: how to prompt, scope, and size tasks, when to reset context, which model and effort level to use, how to run parallel branches with git worktrees, how to merge several agent PRs, or how to structure the issue board. For the orchestration tooling and the daily cadence, see 04-scrum-with-ai-and-agent-teams.md.

## Rules

### Mindset: strategy over syntax
- Take the human's description of what the product must do as the source of truth, and own the how yourself. The founder keeps creative and logical oversight, you do the production work.
- Treat the work as iterative. Ship something small, show visual or functional feedback, adjust. Do not expect one pass to be right.
- Do not try to fix a weak business model or an unclear strategy with code. If the requirements are vague, ask for the business model and constraints first, because AI coding is not mind reading.
- Default to prototype and MVP quality. The goal is to validate the idea with users, so say so when you take a shortcut instead of presenting the code as production-grade.
- Do not accept or produce "AI slop". Treat your own output as a draft that needs critical review.

### Speed and purposeful debt
- Prioritize validating the idea with users over optimizing infrastructure.
- Accept imperfect code as a deliberate trade for fast deployment and feedback. Record the debt (a TODO with an issue link, or a note in the PR) so it is purposeful and not forgotten.
- Once the concept is validated, schedule refactoring and architecture cleanup as its own tracked work and let the tooling do much of it. This is when the standards in SKILL.md should be brought fully up to bar.

### Prompting and session hygiene
- Keep the LLM setup in the repo: skills, agent instructions, and project documentation committed alongside the code, so every developer and every machine shares the same context.
- Keep documentation in the repo too (plans, decisions, conventions). It is the context a fresh session reads first.
- Decompose. Break a big requirement into small, actionable chunks and do one per iteration. Never request a whole project in one go.
- When a session drifts from the objective, stop correcting it in place. Clear the chat or start a new thread and restate the goal with the relevant files.
- Write clear, well-punctuated, grammatical prompts. Precise sentences make intent unambiguous.
- Give the model a persona when it helps focus the work, for example "you are a security engineer" for an audit pass or "you are a UI designer" for a layout review.
- Stay polite and professional in tone. JP's claim is that positive interactions produce better results.
- Challenge the model's claims and iterate, the same way you would with a human colleague. Verify with tests and by running the code instead of trusting a confident answer.

### Cost: model, effort, timing
- Match the model to the job. Smaller, cheaper models suit simple mechanical work and the largest models suit hard design or debugging. This is a choice within a vendor as well as between vendors.
- Match the effort level to the job. High effort on a trivial edit wastes tokens.
- Model choice and effort level are the two settings that most directly drive token consumption, so decide them deliberately for each task.
- Schedule heavy work for off-peak hours when the user has the option, because consumption is more relaxed then.
- Keep context lean. Tokens are billed on the size of the context coming in, the processing done, and the size of the answer going out, so a long, cluttered session costs more on every turn.

### Branching and worktrees
- Use the three-tier flow: `main` is production, `dev` is where finished features are combined and tested, and feature branches hold the work. One feature, one branch.
- When several agents or tasks need different branches of the same repo on one machine, use `git worktree` instead of cloning the repo repeatedly. All worktrees share one `.git` history, so a `git fetch` in one updates refs everywhere.
- Handy commands: `git worktree add ../proj-hotfix -b hotfix-branch` (new branch in a new directory), `git worktree add ../proj-review existing-branch` (existing branch), `git worktree list`, `git worktree remove ../proj-hotfix`.
- Use a worktree for an urgent production fix while mid-feature, so you avoid stashing and keep uncommitted work untouched. Use one per agent so parallel tasks can run their own tests, builds, and dev servers without colliding.
- Know the limits. Git refuses the same branch checked out in two worktrees. Each worktree has its own working files, so run the package install in each one (a Next.js `node_modules` is large, so expect disk use). Git refuses to remove a worktree with uncommitted changes unless forced, so do not force it without checking.
- Create worktrees next to the main project directory. If one has to sit inside it, add it to the global gitignore so the main checkout does not track it.
- Filesystem note from the lecture: on a copy-on-write filesystem such as Btrfs, a worktree of tens of thousands of files is nearly instant. On other systems the cost is higher, so do not assume it is free.

### Pull requests and merging into dev
- Every change goes through a pull request with the code and the reasoning, because that is the only durable way to track what happened. See 01-github-pull-request-workflow.md.
- Direct path: squash merge each PR into `dev`, giving one commit per PR no matter how many commits were on the branch.
- Multi-merge path, for batching several finished issues: create a staging branch, squash merge each issue's PR into it (one commit per issue), then add one cleanup commit that runs the tests, runs the linter, checks the code against the repo's prescribed patterns, and formats. Merge staging into `dev` so history shows one commit per issue plus one cleanup commit. JP reports this saves 10 to 15 hours a week of review and cleanup effort.
- Do cleanup once for the batch, not once per PR.

### Work breakdown on the board
- Use five item types. Epics are collections of user stories (a whole app or module). User stories are user interactions within an epic. Features are what the product provides to satisfy a story. Tasks are the work to build a feature. Bugs are things that do not behave as wanted.
- Only tasks and bugs are work. Epics, stories, and usually features are planning structure. Each task or bug is normally one branch and one PR.
- Who creates what: the founder usually writes epics and stories by hand, then has the agent "spike" them (research and fill in details and technical direction). Features usually fall out of the spike, or are refined like stories. Tasks are generally created by the agent during spikes or in response to work and testing. Bugs are filed by whoever finds them, human or agent.
- When you find a bug or a follow-up task while working, open an issue for it instead of fixing it silently inside an unrelated PR.

### Sizing and priority
- Size every task with a T-shirt scale: XS is 4 hours or less, S is about 1 day, M is 2 to 3 days, L is about 1 week, XL is 2 weeks (one sprint), XXL is 4 weeks (two sprints).
- If an item is XL or bigger, decompose it into smaller tasks before implementing.
- Set priority: Low is nice to have, Medium is need to have, High is need to have and blocks user functions or other tasks, Emergency only when absolutely necessary.
- Use priority, size, issue type, and the detailed implementation plan (which reveals complexity) together to propose sprint contents. Use retrospectives to learn how much work the team can finish without overload, and feed that back into the next plan. See 02-agile-and-scrum.md for the Scrum basics.

## Checklist
- [ ] Task is small enough for one iteration, sized, and prioritized on the board
- [ ] Repo contains the agent instructions, skills, and docs the session needs
- [ ] Model and effort level chosen for this task, not left on a heavy default
- [ ] One branch (and worktree if running parallel) per task, no shared branch between agents
- [ ] Dependencies installed in the new worktree
- [ ] PR written with the code and the reasoning, linked to its issue, squash merged
- [ ] Shortcuts taken for speed recorded as tracked debt

## Concepts worth knowing
- **LLM**: a pattern-matching model that predicts likely sequences, a probability engine. It sounds sure whether or not it is right, which is why you verify.
- **Agent**: an autonomous worker that carries a task through multiple steps and tool calls.
- **Token**: the unit of billing and capacity for AI processing.
- **Context window**: the memory available to one session. Cost depends on the context in, the processing, and the answer out.
- **Spike**: a bounded research pass that turns a rough epic or story into details, features, tasks, and a technical direction.
- **Worktree**: an additional working directory for another branch of the same repo, sharing one history.
- **Skill pack**: a prepackaged set of agent instructions that makes an agent act like a team of specialists (product, security, QA, release). JP showed two community examples. Evaluate them like any dependency before adopting.
- **Managing agents is managing people**: the discipline of branches, PRs, and a board is what keeps agents shipping at high speed from corrupting a large codebase.
