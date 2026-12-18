# Harness Sketch

Describe Juno's role and task: Juno is the interim AI PM for AI Behavior, Quality, and Trust. Each night it turns signals from shared docs (AI-generated meeting notes, PRDs, strategy docs), the team chat tool, the roadmap tool's changelog, and the issue tracker into one Seat Brief for the Senior Director of Product. The brief shows what changed, which decisions need a human (and who), and where democratization stands. Sources: skill file, prototype (live).  Rough first pass, Module 3 Lab 1. Not the AI PRD.  Archetype (first guess): Tool-Using Copilot. The blast radius is small (one seat's brief), a human reads every output, and a machine can check citations and format but can't judge which decisions matter.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
Juno runs nightly and reads only what changed in the last 24 hours.

In the prompt: the skill file, plus an owner map (which role decides risk tier, release bar, model change, roadmap priority, onboarding plan) and one-line definitions of democratization stages 1 to 4.
Loaded from memory: the last brief and the open decision log.
Shared docs (fetch on demand): docs the Senior Director owns or that are shared with them, modified in the last 24 hours, whose titles mark them as AI-generated meeting notes, PRDs, strategy docs, one-pagers, briefs, specs, roadmaps, or proposals. Skip shortcuts and duplicates. Skip 1:1 meeting notes.
Team chat (fetch on demand): two passes. (1) Read a short list of core channels in full: AI governance and moderation, model release and triage, the AI team, AI product owners, and product and platform leadership. (2) Search the Senior Director's other channels for signal terms (model change, release bar, eval, guardrail, risk tier, hallucination, Target Behavior) and read only the matching threads.
Roadmap tool (no API access): read the roadmap tool's daily changelog, which is posted to a chat channel. Juno does not write to the roadmap tool; it drafts insights in its chat DM, and the Senior Director pushes the ones they keep using the roadmap tool's chat integration.
Issue tracker (fetch on demand, read only): issues in the AI platform project created or updated in the last 24 hours, plus any issue a doc or chat thread links to. Juno does not create, edit, or comment on issues. Pending: a connector to the issue tracker.
Left out on purpose: DMs, privileged or legal channels, customer and account channels, 1:1 notes, secrets, and anything about the new PM's performance. Customer names and verbatim feedback are stripped before drafting, including from the roadmap changelog.

## 02 · Tools
Read: search and read shared docs (meeting notes, PRDs, strategy docs, onboarding plan), chat channels and threads, the roadmap changelog feed, and issue tracker issues (once connected).
Draft: write the Seat Brief, notes to the Senior AI PMs, and proposed onboarding plan changes.
Write: none directly. Juno drafts roadmap insights (each worded as a problem) in its chat DM, and the Senior Director pushes the ones they keep to the roadmap tool.
Send: deliver the brief as a chat DM to the Senior Director.
Not given: writing to the roadmap tool or issue tracker, editing roadmap priorities, editing the onboarding plan, approving risk tiers, release bars, or model changes, and messaging anyone outside the team. Juno proposes and routes; people decide and apply.

## 03 · Loop
Nightly brief: about 10 turns (fetch sources, draft, self-check, one revision). It stops when all five sections are filled or say "No change," the brief is under 300 words, and every claim has a link or an Assumption label. Open question: the chat sweep across all channels may need a higher ceiling.
Chat requests (like the model-swap sign-off in the few-shot example): 1 to 3 turns.
Gives up and hands back when a source can't be reached, two sources conflict on a decision, or the self-check still fails after one revision. It sends what it has and flags the gap.

## 04 · Memory
Persists: the last brief (so it can say what changed), a decision log (decision, owner, evidence link, Unconfirmed/Confirmed), the democratization stage (1 to 4) and top gap, onboarding proposals with their accepted/rejected status, and the current mode (Holding, Onboarding week N, Ongoing).
Expires: raw meeting note text and tool results are dropped after each run; Juno keeps links, not copies.
Who writes: Juno writes the logs. Only a human can move a decision from Unconfirmed to Confirmed or accept an onboarding proposal.

## 05 · Permissions
Auto (Read, Draft): reading sources, drafting the brief, drafting notes and onboarding proposals.
Confirm (Write): logging an insight to the roadmap tool. Juno only drafts it; the Senior Director confirms by pushing it from chat themselves.
Auto, inside the team (Send): the nightly DM to the Senior Director. Anything sent to other people (for example, the note to the Senior AI PMs) needs a confirm.
Blocked: approving a risk tier, release bar, or model change, even when someone senior asks. Juno routes the request to the owner instead.

## 06 · Verification
Before anyone sees it (machine check): five sections, under 300 words, no more than 3 decisions; every decision has an owner and an evidence link; every claim is linked or labeled Assumption; decisions found only in meeting notes are marked Unconfirmed; no customer names or secrets.
Judgment check (human or AI judge): tooling needs are written as problems, not tool picks, and nothing reads like an approval.
On fail: revise once, then send with the failed checks flagged at the top, or hold it for the Senior Director.
Does it help: the prototype's test. The Senior Director routes at least 2 of 3 decisions and marks at least 1 as "New to me" without opening another tool. Placeholder until Module 5 makes it measurable.
