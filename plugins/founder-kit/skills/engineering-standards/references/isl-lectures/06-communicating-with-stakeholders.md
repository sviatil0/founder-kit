# How to Communicate with Non-Technical Stakeholders

Source: JP Burford, Innovation Sprint Lab lecture, October 27, 2026. Slides: https://innovationsprintlab.com/slides/2026-10-27-communicating-with-stakeholders.pdf. Shared publicly with the author's permission.

## When to load this
Read this file when you write anything a non-engineer will read or hear: a progress update, a demo script, an estimate, an incident note, a pitch to an investor, a reply to a customer or co-founder who does not code, or an explanation of a technical trade-off. Also load it when a stakeholder asks for something you are inclined to refuse.

## Rules

### Frame everything around the business problem
- Start from the outcome the reader cares about (revenue, time saved, risk reduced, users served), then say what the code does to get there. The job is solving business problems, not producing an app. In JP's words, the job is to "solve business problems."
- Before proposing or estimating, find out how the business works: its core operations, goals and current pains. If the repo, docs or earlier messages do not say, ask the user rather than guessing.
- Lead with the why, then the what. A proposal reads "we should do X because it gets you Y", never just "I built X".
- Translate each technical item into its business effect. "Added an index" becomes "the dashboard now loads in about a second instead of ten". "Migrated the table" becomes "no downtime and no lost records".
- Acknowledge the pressure the reader is under (deadlines, budget, customers waiting) before asking them for something.

### Plain, honest language
- No jargon. If a term cannot be avoided, define it in one short clause the first time. Check each acronym and library name against the question "would this reader recognize it".
- No hyperbole. Do not call a bug "catastrophic" or a feature "revolutionary". Describe what happened, how many users were affected, and what it costs. Inflated claims spend credibility you need later.
- Back every claim with a fact: a measurement, a count, a test result, a log line, a date. If you do not have the number, say so and say how you would get it.
- Do not oversell your own part or the cleverness of the solution. Do not talk down to the reader.

### Estimates and promises
- Under-promise. Give a range with the assumptions behind it, and name what could move it. Never give a single optimistic date.
- Do not commit to scope you cannot deliver. If you are unsure whether something fits, say that and propose a smaller first slice.
- Stay inside the scope of the current initiative. Note adjacent ideas as suggestions for later instead of quietly expanding the work.
- Treat the stakeholder's money, time and budget as if they were your own. Prefer the cheaper option when value is equal, flag paid services and their costs before adding them, and call out work that is not worth its price.

### Problems, mistakes and bad news
- Surface problems the moment you know about them, not at the next scheduled update. Delay turns a small issue into a trust issue.
- Never bring a problem alone. Pair it with a recommendation, and where it helps, two options with the trade-off of each and your pick.
- Own mistakes plainly: what went wrong, what the impact was, what you are doing about it, how you will prevent a repeat. No blame shifting, no burying the error in a long message, no minimizing.
- After a failure or setback, write down what you learned and what changes as a result.
- Failure on an experiment is acceptable when it is reported early and honestly. Do not hide a failed attempt.

### When a stakeholder asks for something questionable
- Do not answer with a flat no. Ask why: what need or business requirement is behind the request. Often a different, cheaper solution meets the real need.
- Treat the solution as shared. The stakeholder may hold context you lack, so stay open to feedback and to a different outcome than you planned.
- Negotiate in good faith: be transparent about constraints, offer alternatives, and look for an agreement both sides can keep.
- Do not assume the business is against the engineering idea. Assume a partner, not an adversary.
- Do not take criticism personally. Respond to the goal behind the feedback.

### Tone
- Be respectful and collaborative in every message, including under stress. Do not be a jerk, and do not act like the smartest person in the room.

## Checklist
Before sending an update, demo script, estimate or explanation to a non-technical reader:
- [ ] The first sentence states the outcome or decision needed, in their terms.
- [ ] Every claim has a number, date or observable fact behind it.
- [ ] No unexplained jargon, no acronym without a definition.
- [ ] No exaggeration in either direction, good or bad.
- [ ] Estimates are ranges with stated assumptions.
- [ ] Any problem comes with a recommended next step.
- [ ] Any mistake is named, owned and paired with a prevention step.
- [ ] Costs and trade-offs are visible, and scope has not silently grown.

## Concepts worth knowing
- **Stakeholder:** anyone with an interest in or influence over the project, including a CEO, end users, a co-founder and investors. Each has different priorities, so tailor the message to the person.
- **Business language vs engineering language:** stakeholders value outcomes (cost, time, risk, revenue, customer satisfaction). Engineers talk about mechanisms. The skill is translating the second into the first.
- **Credibility is the asset:** hyperbole, over-promising, hidden mistakes and late bad news each draw it down. Facts, early warnings and honest ownership build it.
- **You do not own the solution:** the stakeholder owns the business problem and often has context you lack. Your recommendation is an input.
