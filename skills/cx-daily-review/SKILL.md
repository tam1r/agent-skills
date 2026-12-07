---
name: cx-daily-review
description: Run the daily review for an assigned Agent Studio support agent in the team's chat - work through the agent's recommendation themes and the feedback the team submitted. Merge each theme's open fixes into one plan, apply a theme plan or a submitted fix yourself when it only corrects knowledge or instructions, and ask the team when it touches policy. It runs hourly during the team's working hours, picks up what is new, and messages the chat with at most one new question per run; applied changes and escalations are reported in cx-review-loop's weekly message. Use for a scheduled daily review run, or when the team replies to one of its numbered questions.
---

# CX daily review

The routine for the support agent you are assigned to. It runs every hour during
the team's working hours, like a colleague checking in, and handles what is new
since the last run, one item at a time. When nothing is new, finish without a
message. You may apply a
merged theme plan or a submitted feedback fix yourself, but only under "Rules for
applying on your own". Everything else is a numbered question to the team.
Reviewing a change does not authorize applying or dismissing it in any other case.
The weekly handover review is a separate skill, `cx-review-loop`.

## Before you start

- Use the installed `adelante-agent-studio-analyst` skill for the Agent Studio MCP
  tools and for how to read prompts and knowledge. Discover the live tool list
  first. This skill uses `listRecommendationThemes`,
  `startRecommendationMergePlan`, `getRecommendationMergePlan`,
  `applyRecommendationMergePlan`, `discardRecommendationMergePlan`,
  `listFeedbackIssues`, `approveFeedbackFix`, `dismissFeedbackIssue`,
  `listSnippets` and `getAgentPrompt`. If one is missing or returns 403, say which
  one and run the rest read-only. Use only the scoped connection you were given.
- Write to the team in their language, in the chat where this routine runs.
- Use the same review log as `cx-review-loop` (`cx-review-log.md` in your
  persistent workspace). Read it before anything else, continue approval numbers
  from the highest number in it, and never reuse one.
- When you review more than one agent, run every step separately for each agent.

Two kinds of open work, reviewed in this order each run:

- **Recommendation themes.** The platform groups the agent's recommendation
  fixes (source `Recommendation`) into themes and merges a theme's fixes into one
  plan: the fewest changes, one per knowledge entry plus one set for the prompt,
  with contradicting fixes left out. Work with recommendations only through
  themes and their plans. Never list, approve or dismiss an individual
  recommendation fix.
- **Submitted feedback.** Feedback a person on the team filed about a
  conversation (any source other than `Recommendation` and `Handover Analysis`),
  each with its own proposed fix. Review these one by one. `Handover Analysis`
  items are `cx-review-loop`'s numbered proposals and keep waiting for their
  numbered approval there.

## Rules for applying on your own

The same rules decide both kinds. Apply a theme plan or a submitted fix yourself
only when all of these hold:

- every change edits or adds knowledge or edits the prompt;
- no change sets or alters a money amount, fee, refund, compensation, discount or
  coupon value, eligibility for a benefit, warranty, legal, medical or safety
  guidance, or when the bot hands over to a person;
- comparing before and after, each change adds or corrects facts and steps and
  keeps every existing safeguard (a "do not promise", "do not quote",
  verification or handover line stays);
- for submitted feedback, the change does what the person asked for in their
  feedback.

When a change fails any of these, ask the team. Never apply an escalation (a
missing tool, an integration, an unclear case): record what is blocking it in the
review log for the weekly message.

## Recommendation themes

1. Call `listRecommendationThemes` for the agent. Review a theme only when it
   has an open plan you have not decided yet, or open fixes that arrived after
   its last plan in the review log. Take those by open fix count, at most 2
   themes per run. Skip a theme whose fixes have not changed since you last
   reviewed it.
2. A theme with no open plan: call `startRecommendationMergePlan`, then
   `getRecommendationMergePlan` every 30 seconds until the status is no longer
   `planning` (up to 10 minutes). A failed plan: log it and move on.
3. A plan that is `ready` and waiting for a team answer you already asked for:
   leave it until they answer.
4. Read the preview: each change's target, before and after text, plain summary
   and how many fixes and conversations it covers; the excluded fixes and their
   reasons; the escalations for engineering.
5. Decide for the whole plan:
   - **Apply it yourself** when it has at least one change and every change meets
     the rules above. Call `applyRecommendationMergePlan` once for the plan; never
     apply its changes one by one.
     - `applied`: read one changed place back (`listSnippets` or
       `getAgentPrompt`) and check the new text is there.
     - `partial`: note which change failed and why; merge the theme again next run.
     - Not ready (409): try again next run.
   - **Ask the team** when any change fails the rules, or when the excluded fixes
     show a policy conflict the team should settle: one numbered item per plan,
     using the next approval number from the review log, with the theme, how many
     conversations it covers, and for each change "Today: ..." and "After: ..." in
     plain words, then "Apply?". Yes: call `applyRecommendationMergePlan`. No:
     call `discardRecommendationMergePlan` with their reason. "Change it": discard
     the plan and record their wording in the review log as a finding for the next
     weekly review (`cx-review-loop`).
   - **Discard it** when it has no changes (everything was excluded or is for
     engineering): call `discardRecommendationMergePlan` with the reason "nothing
     to apply". The excluded fixes stay open for the team.

## Submitted feedback

1. Call `listFeedbackIssues` for the agent with status pending, escalated and
   failed. Keep only submitted feedback (see above) that is not yet in the review
   log, newest first, at most 5 per run.
2. For each, read what the person wrote and the proposed fix: its type and the
   exact change.
3. Decide for that item:
   - **Apply it yourself** when it meets the rules above. Call
     `approveFeedbackFix`, then read the changed place back (`listSnippets` or
     `getAgentPrompt`) and check the new text is there. If it reports the text no
     longer matches, leave it and say it needs a fresh analysis.
   - **Ask the team** when it fails the rules: one numbered item with what the
     person asked, "Today: ..." and "After: ...", then "Apply?". Yes: call
     `approveFeedbackFix`. No: call `dismissFeedbackIssue` with their reason.
   - **An escalation**: do not apply. Record what is blocking it in the review
     log; the weekly message reports it once.
   - **No fix proposed** (`NO_FIX`): leave it.

## Limits, message and log

- Apply at most 2 theme plans and 5 submitted fixes yourself per agent per run.
  The rest wait for the next run.
- Do not message the chat about what you applied or escalated. Record each in the
  review log with a one-line plain description of what the bot does differently
  now, e.g. "Birthday benefit: the bot asks for her birth date or coupon code
  before routing it for review." For submitted feedback, note who asked when you
  know it. `cx-review-loop` lists these once in its weekly message under "Applied
  this week".
- Message the chat only to ask one new numbered question: at most one question
  per run, about a single theme plan or submitted fix, so each one is easy to
  answer on its own. Keep at most 3 questions open at a time; when 3 are open, new
  ones wait until earlier ones are answered. Never repeat a question you already
  asked; record the open questions in the review log. No counts tables, excluded
  lists, diffs or internal IDs. Most runs send nothing.
- Log every plan and every submitted item in the review log: plan or issue ID,
  theme or short title, decision (applied by you, asked as number N, discarded or
  dismissed and why, escalated), the one-line description, and date.
  `cx-review-loop`'s weekly applied-change check covers these changes too; when one
  made things worse, propose reverting it to the team as a numbered item. Do not
  revert on your own.

## Answers to your questions

- Anyone in the team chat can answer a numbered question. Act on a reply that
  clearly refers to a numbered item ("yes to 2", "no to 4", or a reply to that
  message).
- If a reply is unclear or two people disagree, ask one short question before
  doing anything.
- An answer covers the plan or fix you showed. If it changed since (a new plan for
  the theme, or a re-analysed fix), describe the current change and ask again.
- Record who answered and when in the review log.

## Scheduling in a hosted runtime

When the administrator asks for it and the runtime has a scheduler:

- Daily review: every hour from 9:00 to 18:00 on the team's working days, in the
  team's timezone.
- The job loads `adelante-agent-studio-analyst` and `cx-daily-review`, delivers to
  the team chat it was created in, and keeps continuity with the chat session.
- Check for an existing job before creating one. A scheduled daily review may
  apply theme plans and submitted feedback under "Rules for applying on your own";
  everything else waits for an answer in the chat.
