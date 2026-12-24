# Shipping Code in the Age of AI: Git, GitHub, and the Pull Request Workflow

Source: JP Burford, Innovation Sprint Lab lecture, September 8, 2026. Slides: https://innovationsprintlab.com/slides/2026-09-08-shipping-code-in-the-age-of-ai.pdf. Shared publicly with the author's permission.

## When to load this
Load when setting up a repo, creating a branch, committing, pushing, opening or merging a pull request, choosing a merge type, resolving conflicts, or deciding what to back up. Pair with SKILL.md §14 (commit message format) for wording.

## Rules

### Repo setup
- Create the `.gitignore` before the first commit of a new project. Cover env files, build output, dependency folders, and editor files, so nothing secret or generated is ever tracked.
- Add a `PULL_REQUEST_TEMPLATE.md` at the repo root so GitHub pre-fills every PR. Sections that work: description, motivation and context, how it was tested, screenshots when the UI changed, type of change (bug fix, new feature, breaking change), a "describe breaking changes" line, and a short checklist (follows project style, tests added, all tests pass).
- Protect `main` in GitHub settings so direct pushes are rejected. With a deploy pipeline wired to `main` (Vercel in this stack), a direct commit there is the fastest way to break production.
- Keep the remote on GitHub (or another hosted service), never a git server running on the dev machine. The remote is the backup, and it must survive a compromised or dead laptop.
- If the hosted repo itself worries the founder, keep an extra copy with `git clone --mirror <source_repo_url> <backup_location.git>`.

### Branching model
- Use three tiers: `main` holds the production version, `dev` is for testing and integration, and short-lived feature branches are where development happens. Features reach `dev` by PR, and `dev` reaches `main` by PR when there is a release.
- Never modify `main` directly. Work on a feature branch and reach `dev` through a PR.
- Never have two people (or two agent sessions) committing to the same branch. If two people share one feature, cut a shared branch from `dev` and have each person branch from that shared branch.
- Before starting a feature: switch to `dev`, run `git pull` (the pull is not optional), then `git checkout -b <feature-branch>`. First push of a new branch needs `git push --set-upstream origin <feature-branch>`.
- Cut a sub-branch from your feature branch whenever you want to experiment. Throwing away a branch is cheap.

### Committing and pushing
- Run `git status` before every `git add` and before every commit. Never blanket-add (`git add .` or `commit -a`) without reading what is staged, since this is how `.env` files, build output, and large binaries get committed.
- Commit often. Commits are waypoints for your own work and a progress signal to teammates. JP's line: "You cannot over commit." Frequent small commits are fine because the PR is squashed on merge.
- Push several times a day. An unpushed commit exists on one disk only.
- Do not use `git stash`. Commit the work in progress on the branch instead, and use a new branch to try something risky. Stashes are easy to lose and tangle branches.
- To discard uncommitted work and return to the last commit: `git reset --hard`. This destroys uncommitted changes, so confirm with the user before running it on anything they might want.
- Git is a backup and communication tool, never a tool for blame or punishment. Write commit and PR text that way.

### Pull requests
- One feature per PR. Splitting a feature into several PRs by phase is encouraged, and each phase should be reviewable on its own.
- Open a draft PR early so the context is written down while it is fresh, then mark it ready when done.
- The PR description is the written history of the change. State the why as well as the what, and link the issue it closes.
- Before opening the PR, bring the branch up to date: commit everything, `git checkout dev && git pull`, switch back, `git merge dev`, resolve conflicts, commit, then `git status` and push. Do the final round of testing after this merge and before requesting review, so the PR merges cleanly and the tests describe what will actually land.
- Merge only as often as needed during development. Pulling `dev` into the branch is required before the PR, optional before that unless the feature needs the newer code.
- Create the PR with whichever tool is at hand: the GitHub web app, the `gh` CLI, or an editor plugin.

### Choosing a merge type
- Feature branch into `dev`: **squash and merge**. Many waypoint commits collapse into one meaningful commit, so use a Conventional Commit style title (SKILL.md §14).
- Promoting `dev` to a test or `main` branch: **merge commit**, which records that the promotion happened. Rebase and merge is an acceptable alternative here when a linear history is preferred.
- Delete the branch after merging. If a fix is needed later, cut a new branch from `dev`.

### Working with AI agents in Git
- Agents read and write the repo, so treat the repo as the shared memory: put plans, decisions, and context in files, issues, and PR descriptions rather than only in a chat.
- Agents are good at mechanical source-control work: resolving merge conflicts, rolling back a bad change, finding which commit introduced a bug, and cleaning up stale branches. Delegate these, but read the diff before pushing.
- AI makes mistakes, so expect to go back and fix earlier code. Hardware also fails, so backups and pushed branches matter. Team habits (branches, PRs, review) still apply when AI writes the code.

## Checklist
Starting work:
- [ ] `.gitignore` exists and covers env files and build output
- [ ] `main` is protected
- [ ] On `dev`, ran `git pull`, then created the feature branch
- [ ] Pushed with upstream set

Before opening the PR:
- [ ] `git status` clean, everything committed, nothing unexpected staged
- [ ] `dev` pulled and merged into the feature branch, conflicts resolved
- [ ] Tests, typecheck, and lint run after the merge
- [ ] PR template filled in with the why, how it was tested, and screenshots if UI changed
- [ ] Branch contains one feature, and the PR is a draft if not finished

After merge:
- [ ] Squash into `dev`, branch deleted

## Concepts worth knowing
- **Git vs GitHub:** git is the local, distributed version control engine that stores full history on your machine. GitHub is the hosted hub on top of it that adds issues, pull requests, and review, and acts as the shared source of truth.
- **Vocabulary:** a repository is the project folder plus the hidden `.git` history, a commit is a permanent snapshot with a message, a branch is an independent line of development, and a merge combines one branch into another.
- **Pull request:** a proposal to merge a branch that opens space for review and discussion before the code lands. It also leaves a written record of what changed, who changed it, and why. It is not meant to be punitive.
- **Why the remote is the backup:** local history is one disk failure away from gone, so frequent pushes are the cheapest insurance.
