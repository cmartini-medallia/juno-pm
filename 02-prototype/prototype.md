# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**[Juno Seat Brief prototype](https://cmartini-medallia.github.io/juno-pm/02-prototype/)** · source: [`index.html`](index.html)

A low-fidelity, single-page prototype with fictional sample content. No real company, people, or customer data.

## What it demonstrates

**The weekly Seat Brief, delivered as a chat direct message, is enough for the Senior Director of Product to act on decisions without opening another tool.**

The brief follows the skill file's format (Bottom line, Decisions needed, Democratization, Logged and proposed, Onboarding) and shows the skill file's key rules in action:

- **Juno routes, it doesn't decide.** A feature PM's request to sign off a model swap shows up as a decision routed to its owners, with the gaps Juno found (no Target Behavior doc, an eval with scores but no review of actual outputs).
- **AI-generated meeting notes stay "Unconfirmed"** until the Senior Director confirms the decision.
- **Juno proposes, people apply.** An onboarding plan change can be accepted or rejected; Juno never edits the plan itself.
- **Tooling gaps are logged as problems**, not tool picks ("feature teams can't compare model outputs side by side").

**Assumption under test:** the Senior Director routes at least 2 of 3 decisions from the message and marks at least 1 as "New to me," without opening another tool. A counter at the top tracks this live and shows when the assumption holds.

## Debrief

<!-- Draft: edit these to reflect your own experience building and testing the prototype. -->

- **What worked:** _Draft:_ Keeping the brief inside a chat message made the decisions fast to act on, and the live counter turned a fuzzy goal ("is the brief useful?") into a pass/fail test. Showing a routed sign-off request made the "Juno drafts; humans decide" boundary concrete.
- **What broke / felt like a toy:** _Draft:_ All content is hard-coded, so it shows the format, not whether Juno can produce a good brief from real signals. "Route to owner" only changes a label; nothing is sent. Evidence links and "Open in roadmap tool" are placeholders.
- **What I'd change next pass:** _Draft:_ Generate the brief from a small set of sample inputs (tickets, meeting notes, roadmap ideas) using the skill file, so the test covers Juno's judgment, not just the layout. Add the Onboarding view for the new PM's first weeks, and log each action to measure how often decisions are routed versus dismissed.
