# A Practical Introduction to Agile Project Management

Source: JP Burford, Innovation Sprint Lab lecture, September 15, 2026. Slides: https://innovationsprintlab.com/slides/2026-09-15-agile-project-management.pdf. Shared publicly with the author's permission.

## When to load this
Load when planning work for a small team: writing or ordering a backlog, sizing and prioritizing issues, planning or wrapping up a sprint, running standups or retros, or deciding what to cut when time runs short. Also load when asked to set up GitHub Issues or Projects as the team's tracker.

## Rules

### Work in short iterations with something to show
- Treat Agile as a mindset: expect change, deliver value early and often, and use feedback to decide what to build next. The aim is to build the right product, not to follow a ceremony.
- Run time-boxed sprints. Scrum sprints are usually 2 to 4 weeks, and a two-week sprint suits a very small team.
- End every sprint with a fully working application that brings value to the user. At each sprint review there must be something to demo, even if small.
- Prefer working software over documents as the measure of progress. Keep docs lean, but do write the design down (see the issue rules below).
- Keep it simple. Cut anything that does not serve the sprint goal.

### Negotiate scope, not schedule or people
- JP's framing is that Scrum is a negotiation: the schedule is fixed, the resources are fixed, and features are where you negotiate.
- When a sprint is running late, cut or defer features from the sprint backlog. Do not stretch the date and do not assume more people.
- Defer by moving items back to the product backlog, not by deleting them.

### Backlogs and issues
- Keep one product backlog: the single master list of features, fixes, and enhancements, ordered by priority, with one owner who decides the order. In a one to three person startup the founder (or whoever talks to customers) owns it.
- At sprint planning, pull a subset into the sprint backlog. That is the commitment for the sprint, and the team owns the plan for how to build it.
- Use GitHub Issues and GitHub Projects as the tracker unless the repo already uses something else (Jira, Trello, and Azure DevOps are the same idea). Keep the board visible so anyone can see what is planned, in progress, and done.
- Store the design for each piece of work in its GitHub issue (what, why, approach, acceptance criteria). When implementing, read the issue first and build from it. This keeps context in the repo instead of in someone's head or a chat window.
- Give every issue a size and a priority. Order issues by dependency first, then size, then priority, so blocked work does not start early.

### Sizing scale (T-shirt sizes)
- XS: half a day
- S: one day
- M: two to three days
- L: one week
- XL: one sprint
- XXL: two sprints
- XXXL: four sprints
- Anything XL or larger is too big to commit as one sprint item. Break it down into S to L issues before it enters a sprint, unless it is deliberately the whole sprint.

### Priority scale
- Low: nice to have, not needed.
- Medium: needed, but can wait.
- High: needed as soon as possible.
- Emergency: needed now, so it interrupts the sprint. Use it rarely and say what gets dropped to make room.

### Ceremonies (keep them light)
- **Sprint planning:** at the start of the sprint, decide what the team commits to and how it will be built.
- **Daily scrum:** 15 minutes. Each person answers: what did I do yesterday, what will I do today, any blockers. For a solo founder or an agent session, the equivalent is a short written status plus the blockers.
- **Sprint review:** demo the finished increment to stakeholders or users and collect feedback. It is a feedback session, so ask for reactions and write them into the backlog.
- **Sprint retrospective:** look back at the sprint: what went well, what did not, and what to change next time. Take notes during the sprint so the retro does not rely on memory, and turn at least one finding into a concrete change.
- Anything that blocks the team (an impediment) gets removed fast, since removing impediments is the Scrum Master's core job.

### Using AI in project management
JP showed a personal set of agent commands. Reproduce the habits, not the exact names:
- Write the design doc into a GitHub issue before coding, and read it back before implementing.
- At sprint start, generate a sprint plan (backlog) plus a short non-technical sprint summary for non-engineers.
- Reorganize issues by dependency, size, and priority.
- Each morning, check that the day's planned issues are current against the code and ready to build, and show status with a burndown chart for the sprint.
- Append retro notes as the sprint goes.
- At sprint end, produce a sprint summary report, release notes, and the retrospective document.

## Checklist
Sprint kickoff:
- [ ] Backlog ordered by priority, each item sized and prioritized
- [ ] Items that are XL or bigger broken down
- [ ] Sprint backlog chosen to fit the fixed time and people
- [ ] Each sprint issue has its design written in the issue
- [ ] Sprint summary written in plain language

During the sprint:
- [ ] Daily status: done, doing, blocked
- [ ] Retro notes appended as things happen
- [ ] Scope cut, not the date, when behind

Sprint end:
- [ ] Working increment is deployed and demoable
- [ ] Review feedback written into the backlog
- [ ] Release notes and retrospective written, with at least one change adopted

## Concepts worth knowing
- **Waterfall vs Agile:** waterfall is linear, each phase 100% done before the next, so it is simple but rigid, slow, and risky because the customer sees the product only at the end. Agile grew out of that frustration and delivers in small slices to get feedback early.
- **Agile Manifesto values:** individuals and interactions over processes and tools, working software over comprehensive documentation, customer collaboration over contract negotiation, responding to change over following a plan.
- **Selected principles:** satisfy the customer through early and continuous delivery, welcome changing requirements, deliver working software frequently, keep a sustainable pace, favor face-to-face conversation, and regularly reflect and adjust.
- **Agile family:** Kanban is a visual board that limits work in progress and delivers continuously. Scrum is an iterative framework built on sprints, and over 80% of Agile teams use Scrum or a hybrid, per the State of Agile report JP cited. Extreme Programming focuses on engineering practices such as pair programming and test-driven development.
- **Three pillars of Scrum:** transparency (everyone sees the work and progress), inspection (check progress and variances regularly), adaptation (adjust the process or product when inspection finds problems).
- **Roles:** the Product Owner owns the "what" and the backlog order. The Scrum Master is a servant-leader who facilitates events and removes impediments. The Development Team is a self-organizing, cross-functional group of 3 to 9 who owns the "how". A tiny startup combines roles, but the decisions still need a named person.
- **Artifacts:** the product backlog, the sprint backlog, and the increment (the usable "done" software produced in a sprint).
- **Fear of failure:** JP's advice to students was to stop being afraid to mess up. Ship something small, expect mistakes, and iterate.
