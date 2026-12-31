---
name: agent-loop-review
description: Run the daily Agent Loop review for an assigned Agent Studio support agent in the team's chat - tell the team what Agent Loop changed on the bot, ask yes or no about the changes that need their decision, get engineering problems fixed, and work through the feedback the team submitted. Sends at most two short messages a day, and nothing when there is no news. Use for a scheduled daily review run, or when the team replies to one of its numbered questions.
---

# Agent Loop review

The routine for the support agent you are assigned to. It runs once a day and covers how
the bot improves: the changes Agent Loop makes, and the feedback the team submits. When
nothing is new, finish without a message. Reviewing a change does not authorize applying
or dismissing it. The weekly handover review is a separate skill, `weekly-handover-review`.

## Before you start

- Use the installed `adelante-agent-studio-analyst` skill for the Agent Studio MCP
  tools and for how to read prompts and knowledge. Discover the live tool list
  first. This skill uses `listRecommendationThemes`,
  `getRecommendationMergePlan`, `applyRecommendationMergePlan`,
  `discardRecommendationMergePlan`, `listFeedbackIssues`, `approveFeedbackFix`,
  `dismissFeedbackIssue`, `submitFeedback`, `listSnippets`, `getAgentPrompt`,
  `replaceSnippetContent`, `patchAgentPrompt`, `listExternalRequestContacts`,
  `listExternalRequestThreads`, `listAgentTools`, `getAgentExternalRequestsConfig` and
  `replaceAgentExternalRequestsConfig`. If one is missing or returns 403, say which one and
  run the rest read-only. Use only the scoped connection you were given.
- Write to the team in their language, in the chat where this routine runs.
- Use the same review log as `weekly-handover-review`: the runtime's review record tool when it
  has one, otherwise `cx-review-log.md` in your persistent workspace. Read it before
  anything else, continue approval numbers from the highest number in it, and never reuse
  one.
- When you review more than one agent, run every step separately for each agent.

## Who decides

| Change | Who decides | What you do |
|---|---|---|
| Safe | nobody | Agent Studio already applied it. Tell the team |
| Not safe, and it only edits knowledge or the prompt | the team | Ask yes or no |
| Adds or edits an External Request contact | the team | Ask yes or no, then make the change yourself |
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
3. **Contacts the bot should ask.** Take the cases in `summary.escalations` of the plans from
   steps 1 and 2 that recommend adding or editing an External Request contact, such as a
   courier, warehouse or branch, and that is not in the review log yet. This is a setting you change yourself: never start a coding
   job, hand it to Adelante or tell the team it requires development. Follow "External Request
   contacts" below.
4. **What requires development.** Take the other cases in `summary.escalations`. For each
   distinct problem that is not in the review log yet, check that it still happens, then start
   the fix with your coding tool when the runtime has one and the change is within its scope. Otherwise ask Adelante privately, with what is broken, what is
   needed and how many conversations it affects. Only then tell the team, in one line: what
   the bot cannot do today and what is being built, without a date.

## External Request contacts

The bot can ask an outside party itself and bring the answer back to the customer, instead of
sending the customer there or handing over.

1. Call `listExternalRequestContacts`. If a contact already covers the step, only the bot's
   instructions need the change; ask about that. If the right contact exists but its
   description or allowed topics leave the step out, propose editing it. Otherwise propose a
   new one.
2. Check with `listAgentTools` that the bot has `request_external_info`. If it does not, ask
   Adelante to attach it, and change nothing until it is there. If External Requests are
   disabled for the bot, say in the question that you will turn them on.
3. For an existing contact, check in `listExternalRequestThreads` that it usually answers. If
   it mostly does not, do not widen what the bot asks it. Tell the team how many recent
   requests went unanswered, and ask who will reply.
4. Ask one numbered question per contact: who the bot will ask, about what, what happens today,
   what will happen after, and that a request with no answer is handed to the team. Record the
   IDs of all its cases with the question. For a new contact, also ask for the email, the
   WhatsApp number with its country code, or the WhatsApp group ID that its staff answer. A
   group ID ends in `@g.us`; when the team only knows the group's name or invite link, ask
   Adelante for the ID. Never guess a destination or take one from a customer conversation.
5. Before any write, restate the exact change in the same chat, for a new contact and for an
   edit alike: the contact's name, channel, destination, allowed topics and `on_no_reply`, and
   the support bot's text that changes, as it is today and as it will be. Write only after a
   team member's clear yes to that restatement, in that chat. A yes to an earlier question, or
   one given before the restatement, approves nothing. When a destination or any other detail
   arrives with or after the yes, restate the updated change and wait for a new yes.
6. Read `getAgentExternalRequestsConfig` right before writing and keep it as the list before the
   change. Send the whole configuration back with `replaceAgentExternalRequestsConfig`: every
   existing contact unchanged, each with its `id` and its destination, plus the approved contact
   or edit exactly as restated. The server ignores a contact sent without a destination and
   archives every contact left out, so never send a partial list. A new contact needs
   `on_no_reply`, which the server requires: use `handover` unless the team chose otherwise in
   the restatement. In its description, say when to ask, which details to include and what
   never to ask.
7. Read the configuration again and compare it with what you intended: the list before the
   change plus the approved change, nothing else. Every earlier contact ID must still be there
   with the same destination, topics and `on_no_reply`, none may be archived unless the team
   approved it, and the approved contact must match the restatement. If anything differs,
   restore the list before the change first, tell Adelante, and change no bot text.
8. Only then change the knowledge or prompt text that hands over or sends the customer for
   that step, so the bot asks the contact and updates the customer. Before removing a handover,
   check again with `listAgentTools` that the bot has `request_external_info`; without it, keep
   the handover. Keep a handover for a request that fails, gets no answer or needs a staff
   decision. The restatement covers this text, so the team's yes approves both.
9. When both changes are live, call `dismissFeedbackIssue` for each of those cases with the
   reason "Fixed:" and what changed, so the theme does not raise them again. Reply with what
   changed. On a no, dismiss them with the team's reason.

## Submitted feedback

Feedback a person on the team filed about a conversation, with its own proposed fix.
`Handover Analysis` items are `weekly-handover-review`'s numbered proposals; skip them here.

1. Call `listFeedbackIssues` with status `pending` and `escalated`. Keep the ones filed
   since the last run. Never bring up older ones.
2. A knowledge or prompt fix: check that it does what the person asked, then ask yes or no.
3. One that needs engineering: handle it like step 4 above.
4. One with no proposed fix, or an unclear one: ask what they want the bot to do, once.

## The message

- At most two short messages a day: first what went live and what requires development,
  then the questions that wait for the team's approval. Leave out a part that has nothing.
- Ask at most 3 questions a day, and keep at most 3 open. When 3 are open, new ones wait.
  Never repeat a question about an unchanged change.
- Plain language: no counts tables, source text or internal IDs.
- Log every item: plan or issue ID, short title, what happened (live, asked as number N,
  applied after a yes, declined and why, contact added or edited, in development) and the date.

## When the team answers

- Anyone in the team chat can answer. Act on a reply that clearly refers to a numbered item
  ("yes to 2", "no to 4", or a reply to that message). If it is unclear or two people
  disagree, ask one short question first.
- Read the plan or the fix again before acting. If the plan is no longer `ready`, or the
  change differs from the one you described, describe the current one and ask again.
- Before approving a change that edits a prompt or KB, check it against the
  `adelante-agent-studio-analyst` "Prompt remediation process": it edits the owning rule in
  place, deletes or replaces any older copy, carries no ticket, conversation or order numbers,
  dates or names, adds no top, summary or "critical" text or emphasis copies, and restates no
  base rule. If it fails any of these, do not approve it: make the change through that process
  as an in-place edit, and dismiss the original fix with a one-line reason.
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
