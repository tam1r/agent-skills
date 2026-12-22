---
name: agent-loop-review
description: Run the daily Agent Loop review for an assigned Agent Studio support agent in the team's chat - tell the team what Agent Loop changed on the bot, ask yes or no about the changes that need their decision, get engineering problems fixed, and work through the feedback the team submitted. Sends the updates in one message and each question as its own message, and nothing when there is no news. Use for a scheduled daily review run, or when the team replies to one of its numbered questions.
---

# Agent Loop review

The routine for the support agent you are assigned to. It runs once a day and covers how
the bot improves: the changes Agent Loop makes, and the feedback the team submits. When
nothing is new, finish without a message. Reviewing a change does not authorize applying
or dismissing it. The weekly handover review is a separate skill, `cx-review-loop`.

## Before you start

- Use the installed `adelante-agent-studio-analyst` skill for the Agent Studio MCP
  tools and for how to read prompts and knowledge. Discover the live tool list
  first. This skill uses `listRecommendationThemes`,
  `getRecommendationMergePlan`, `applyRecommendationMergePlan`,
  `discardRecommendationMergePlan`, `listFeedbackIssues`, `approveFeedbackFix`,
  `dismissFeedbackIssue`, `submitFeedback`, `listSnippets` and `getAgentPrompt`. If
  one is missing or returns 403, say which one and run the rest read-only. Use only the
  scoped connection you were given.
- Write to the team in their language, in the chat where this routine runs.
- Use the same review log as `cx-review-loop`: the runtime's review record tool when it
  has one, otherwise `cx-review-log.md` in your persistent workspace. Read it before
  anything else, continue approval numbers from the highest number in it, and never reuse
  one.
- When you review more than one agent, run every step separately for each agent.

## Who decides

| Change | Who decides | What you do |
|---|---|---|
| Safe | nobody | Agent Studio already applied it. Tell the team |
| Not safe, and it only edits knowledge or the prompt | the team | Ask yes or no |
| Needs engineering (a tool, an integration, code) | Adelante | Start the fix or hand it over. Tell the team it requires development and is in progress |

## Agent Loop themes

Agent Studio groups the bot's handovers into themes, writes the changes for each theme as
one plan and applies the safe ones. Never start a plan, and never apply one without a team
answer.

1. **What went live.** Call `listFeedbackIssues` with status `applied` and source
   `Recommendation`. Keep the ones applied since the last run that no earlier message
   listed, and group them by `source_metadata.mergePlanId`. Write one line per theme: what
   the bot does differently now. Leave out changes the team approved in the chat; they
   already got a reply.
2. **What needs the team.** Call `listRecommendationThemes`, and
   `getRecommendationMergePlan` for each theme whose open plan is `ready`. The changes in
   `itemIssueIds` that are not in `summary.appliedIssueIds` are waiting. Ask one question
   per theme that covers all of them: "Today" is what the bot does now, "After" is what it
   will do. State every amount, condition and promise the change contains. When it settles a
   contradiction in the current knowledge, say which version it keeps.
3. **What requires development.** Take the cases in `summary.escalations` of the plans from
   steps 1 and 2. For each distinct problem that is not in the review log yet, check that it
   still happens, then start the fix with your coding tool when the runtime has one and the
   change is within its scope. Otherwise ask Adelante privately, with what is broken, what is
   needed and how many conversations it affects. Only then tell the team, in one line: what
   the bot cannot do today and what is being built, without a date.

## Submitted feedback

Feedback a person on the team filed about a conversation, with its own proposed fix.
`Handover Analysis` items are `cx-review-loop`'s numbered proposals; skip them here.

1. Call `listFeedbackIssues` with status `pending` and `escalated`. Keep the ones filed
   since the last run. Never bring up older ones.
2. A knowledge or prompt fix: check that it does what the person asked, then ask yes or no.
3. One that needs engineering: handle it like step 3 above.
4. One with no proposed fix, or an unclear one: ask what they want the bot to do, once.

## The message

- First, one short message with what went live and what requires development. Leave out a
  part that has nothing, and skip the message when both are empty.
- Then each question as its own message that can be understood alone: its number, the agent,
  today, after, and how to answer yes or no.
- Ask at most 3 questions a day, and keep at most 3 open. When 3 are open, new ones wait.
  Never repeat a question about an unchanged change.
- Plain language: no counts tables, source text or internal IDs.
- Log every item: plan or issue ID, short title, what happened (live, asked as number N,
  applied after a yes, declined and why, in development) and the date.

## When the team answers

- Anyone in the team chat can answer. Act on a reply that clearly refers to a numbered item
  ("yes to 2", "no to 4", or a reply to that message). If it is unclear or two people
  disagree, ask one short question first.
- Read the plan or the fix again before acting. If the plan is no longer `ready`, or the
  change differs from the one you described, describe the current one and ask again.
- **Yes:** call `applyRecommendationMergePlan` for a theme or `approveFeedbackFix` for a
  submitted fix. Read one changed place back and reply with what changed. If a change
  failed, say which one.
- **Yes to part of a theme:** call `approveFeedbackFix` for the approved changes, then
  handle the rest as a no.
- **No to a theme:** call `discardRecommendationMergePlan` with their reason. Then call
  `dismissFeedbackIssue` with the same reason for each case in the `coveredIssueIds` of the
  declined changes, except a case that a change already live also covers. Without this the
  theme writes the same change again.
- **No to a submitted fix:** call `dismissFeedbackIssue` with their reason.
- **"Change it to ...":** handle it as a no, then file their wording with `submitFeedback` on
  one of the conversations, show what it will do, and ask again.
- Record who answered and when.
- When a live change made things worse, propose reverting it as a numbered question. Never
  revert on your own.

## Scheduling in a hosted runtime

When the administrator asks for it and the runtime has a scheduler:

- Agent Loop review: once a day at a fixed time on the team's working days, in the team's
  timezone.
- The job loads `adelante-agent-studio-analyst` and `agent-loop-review`, delivers to
  the team chat it was created in, and keeps continuity with the chat session.
- Check for an existing job before creating one. A scheduled run never applies, discards or
  dismisses anything; that happens when someone replies in the chat.
