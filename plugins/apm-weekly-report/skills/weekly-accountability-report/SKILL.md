---
name: weekly-accountability-report
description: Draft an APM's weekly accountability report from the author's own Slack activity, Jira sprint boards and past Confluence reports, as an editable draft with every unverified item flagged. Applies judgement to Sections 3 (Blockers & Decisions) and 4 (Stakeholder Touchpoints) so only high-value entries make the cut. Use every Friday, or when asked to draft, refresh, tighten or back-test a weekly report. Never publishes without an explicit go-ahead.
---

# Weekly accountability report (v1.2.0)

Turns a week of scattered work (chats, tickets, meetings) into a draft of the standard weekly report. The report is about **what the author did and the value it created**. A human reviews and publishes. This skill never submits, posts or publishes on its own.

Nothing here is company data. Replace the placeholders in angle brackets for your own team.

## First, read these
- `references/sections-3-and-4.md`: how to reason and write the two sections that carry the most weight (Blockers & Decisions, Stakeholder Touchpoints). Read it before drafting either section.
- `references/mistake-log.md`: mistakes already made while building this skill, with the rule that prevents each. Read before every run and add to it whenever the author corrects you.

## Inputs to confirm once
- Author's Slack user id, reporting manager, squad name, report template (Sections 1 to 7).
- The Jira projects or boards the report spans: `<BOARD_A>`, `<BOARD_B>`. Find the story points field for your site (a `customfield_xxxxx`).
- Where past reports live: Confluence space `<SPACE>`, parent page `<PARENT>`, title pattern `<Name> — Week NN — Mon DD, YYYY to Mon DD, YYYY`.
- Connected tools: Slack, Jira and Confluence (read access is enough), plus a place to write the draft. Each user connects their own accounts.

## Principles (do not break)
1. **Actor focus, without first person.** The report is about the author. Write verb-led past-tense fragments ("Asked...", "Raised...", "Followed up..."), choosing each verb by the ownership voice rule below. Other people's replies are evidence of outcome only. Never credit the author with a result that was not theirs, and never attribute another team's work or decision to the author.
2. **No inventing.** A claim needs Slack, Jira or the author's own answer behind it. Otherwise flag it for confirmation.
3. **Ask, don't guess.** Calls and meetings often leave no Slack trace. Do not pull meeting data (too noisy). For each last-week commitment without clear evidence, ask the author one short question.
4. **Roles come from Slack profiles.** Look up each person's title. If the profile and an earlier report disagree, use the author's wording and flag the mismatch. Never infer a person's pronouns from a name; use the name.
5. **Honest tone.** Specific and clear, never inflated. Slipped or partial work is stated plainly, with the reason and what the author did about it.
6. **Judgement over completeness.** Not every message or ticket earns an entry. Select, do not transcribe. Apply the value filter below.
7. **Filter.** Drop personal chats, greetings, bots, alert channels, people-management talk and anything not about delivery.
8. **Human approves.** Draft first. Publish only on the author's explicit go-ahead.
9. **Privacy.** Keep company-confidential detail out of anything outside the company's own tools. Use synthetic data when teaching or sharing this skill.

## Value filter (Sections 3 and 4)
Readers include senior stakeholders judging the author's value. Menial entries undercut that.

Keep an entry only if it:
- changed a decision, date, scope or risk; or
- unblocked, or is blocking, delivery to a bank, partner or release; or
- showed something the author delivered to a stakeholder outside the squad (demo, release, partner call).

Drop entries that are routine squad rhythm (standups, reminders, chasing updates), notices to the reporting manager (who reviews the report), ticket housekeeping or permissions, or anything already covered in another section (leave handover belongs in Section 6).

Test: if the Chief Product Officer would skim past it, it does not belong.

## Pipeline
| Step | Kind | What to do |
|---|---|---|
| 0 | Setup | Compute the week number and Monday to Friday dates; fill the metadata fields. |
| 1 | Fetch | Slack: search the author's own messages one day at a time (`from:<author> on:<date>`, page with the cursor). Include DMs, group chats, channels and threads. |
| 2 | Fetch | Jira: query each project's open sprint with quoted project keys, requesting summary, status, parent, type, assignee and story points. Summarise large outputs with a script (group by epic and status); never read them raw. Also search tickets created since Monday to catch blockers raised late. |
| 3 | Fetch | Confluence: find last week's report. Its Section 6 becomes this week's Section 2. Read the last two published reports and match their register. |
| 4 | Group | Turn message fragments into conversations (channel, thread, person, topic). |
| 5 | Filter | Drop non-delivery content (principle 7), then apply the value filter. |
| 6 | Classify | Tag each conversation: chase status, clarify requirement, escalate risk, coordinate, unblock, set target or decision, run a ceremony. Questions and follow-ups are valid evidence of proactive work. |
| 7 | Entry | Build one entry per workstream: issue, what the author did, outcome, people (with roles), next step. Merge repeated conversations about one issue. |
| 8 | Assemble | Fill Sections 1 to 6 (mapping below). Write Sections 3 and 4 using `references/sections-3-and-4.md`. |
| 9 | Ask | List items to verify and ask the author in one batch. Always include one question about meetings and calls with no Slack trace (partner demos, deployment huddles, bank calls), since they often carry the week's Section 4 touchpoints and the outcome of Section 2 commitments. |
| 10 | Check | Every claim backed; roles checked; every blocker that has a Jira ticket carries its link; a blocker with no ticket (chasing a bank or waiting on a reply, with no implementation behind it) shows `N/A` in the ticket cell, stays in Section 3, is left out of Section 5, and never gets an invented or nearest-epic link; statuses match evidence; no blocker copied forward from last week unless this week's evidence shows the author acting on it; follow-up fields never blank; tone honest. Then run these list checks: (a) write out the tickets linked in Section 3 and the tickets listed in Section 5 and compare them in both directions, they must be identical (blockers marked `N/A` are not part of this comparison); (b) every row of last week's Section 6 has a row in Section 2; (c) each Section 3 action cell is about 25 words or fewer; (d) every person in the Section 4 Stakeholder column has a name and a role; (e) for each Section 2, 3, 4 and 6 row, find the verb and apply the ownership voice rule: a word that claims a decision, meeting or result with no evidence of the author's own action is reworded to show what she did (and the stronger version moved to Items to Verify), and every "not yet seen" or "awaiting" line is re-checked against the latest messages. |
| 11 | Hand over | Give the author the draft. After edits, refresh Section 1 from Jira just before submission. |

## Section mapping
| Section | Source |
|---|---|
| Metadata | Computed: week number, Monday to Friday range, submission date. |
| 1. Sprint snapshot | Jira, all boards, as of Friday of the report week. If the run happens later, use each ticket's status history to reconstruct Friday. Status can usually be rebuilt that way, but sprint membership often cannot (many Jira searches have no "sprint was in" query), so tickets moved out of or into the sprint after Friday are missed. When membership cannot be rebuilt, say so in a line above the table: the date the data was read, what was rebuilt and what was not, and that totals may differ from the Friday view. If the previous report was a day-1 view of a newly started sprint, match that view (the new sprint) rather than the sprint that just closed, and show a closed sprint separately only if asked. Planned state carried from last report; actual state counted by status with story points (`6 tasks · 9 pts. 6 Done (9 pts)`). Carry forward the reporting context (environment, interim definition of done, capacity, ticket accuracy) and flag what changed. |
| 2. Promise vs delivered | Every row of last week's Section 6, including rows marked carried, matched to Slack and Jira evidence plus the author's answers for gaps. A commitment that also appears as a blocker in Section 3 still gets its own row here. Do not drop a row because its evidence is missing: mark it to confirm. |
| 3. Blockers & Decisions | This week's evidence only. See `references/sections-3-and-4.md`. |
| 4. Stakeholder Touchpoints | Consolidated engagements with outcomes. The Stakeholder column names each person with their role, as past reports do (`Full Name (Role)`), because this section records who the author engaged. See `references/sections-3-and-4.md`. |
| 5. Documentation & standards | Carry the standing rows forward. In the row "All blockers raised and tracked in Jira", list only the ticketed blockers that appear in this week's Section 3; blockers with `N/A` as their ticket are not listed. Never carry over last week's tickets and never write "plus this week". |
| 6. Next week's commitments | Open items from Section 2 and unresolved blockers, each with a measurable definition of done (date or named owner where one exists) and a Jira link. Account for planned leave and name who covers. |
| 7. Manager feedback | Leave blank for the manager. |

## Writing rules
- Outcome first. One or two sentences per cell, about 25 words or fewer in the Section 3 Action Taken column. If a row needs more, it is probably two issues or carries process detail the reader does not need. No process narration.
- Name people with their roles in Section 4. In other sections follow how past reports do it, and never quote message text.
- Verb-led past-tense fragments. No first person.
- **Ownership voice (the author's chosen style).** The author's work is assessed on ownership, so reports show what she drove, not only that she chased. Show ownership by naming what she did to move the work, never by taking credit for what someone else did. Back-tests showed the main faithfulness risk is a verb that credits the author with another person's decision or action, or states an outcome the sources do not show.
  - Ownership verbs are welcome where the sources show she did the work: drove, owned the follow-up, pushed for, brought to a decision, kept moving, unblocked. Say how: "Drove the decision by asking for it and chasing it", "Owned the follow-up with <role> until the fix was confirmed".
  - Plain action verbs need only her own message or ticket: asked, requested, raised (she is the Jira reporter), shared, relayed, followed up, chased, joined, flagged, replied, proposed.
  - Words that claim a decision, a meeting or a result (set, decided, convened, secured, established, escalated, ensured, led) need evidence she did that thing: she made the decision, sent the invite, got the result. If a manager, another team or a partner set the direction, called the meeting, arranged the session, wrote the document or did the work, say so and show her part: "Relayed the direction set by <role>", "Drove access by asking <role> for sessions and joining them", "Joined the session arranged by <role>".
  - If the author asked or was asked but nothing shows it was done, write the ask ("Asked for ...") and do not state the outcome.
  - Never state an outcome (removed, deployed, confirmed, closed, agreed, signed off) unless a Jira status or a message shows it.
  - If a stronger claim might be true but only a meeting or DM could show it, keep the evidenced wording in the draft and put the stronger version in Items to Verify as a question to the author. Her answer can then upgrade it.
  - Standing blockers: a blocker still open from last week belongs in Section 3 again when this week's evidence shows the author acting on it (chasing, escalating, following up). Do not copy a blocker forward when this week has no evidence of her acting on it; list it under Items to Verify instead.
  - Every line saying something is "not yet seen", "no reply" or "awaiting" must be re-checked against the last messages in that thread and channel before the draft is handed over. If a reply exists, say what it said.
- Blocker and decision rows open with a bold headline: `System or party: the problem and its impact.`
- No em dashes in prose. The only em dashes are those fixed by the template (title pattern and the "Yes — ..." follow-up label).
- No inflated claims, corporate jargon or generic PM language. Do not sacrifice accuracy for impressive wording.
- Keep open questions out of the report body. Put them in one short note above the draft, or an "Items to Verify Before Submission" list after Sections 3 and 4.

## Publishing to Confluence (only on explicit go-ahead)
Create the page in HTML under `<PARENT>`. Use status lozenges exactly as past reports do:
`<span data-type="status" data-color="green" data-status-style="bold">Done</span>`

| Meaning | Colour | Label |
|---|---|---|
| On track, done, delivered | green | On Track, Done, Delivered |
| In progress, partial, follow-up required | yellow | In Progress, Partial, Yes — Next Week |
| Blocker | red | Blocker |
| Decision | blue | Decision |
| At risk, no follow-up | neutral | AT RISK, No Follow-up |

Use `<time datetime="YYYY-MM-DD">` for dates and an `@` mention for the reporting manager. Strip internal draft notes and confirm tags before publishing. Check how a past report is built first, because exported markdown drops lozenges and dates.

## Known pitfalls
- Slack keyword search across the whole company returns unrelated alerts. Always start from the author's own messages.
- Slack search returns single messages, 20 per page. Page by day.
- Jira search output is very large; summarise with a script.
- JQL: quote project keys that are reserved words (for example `"ADD"`).
- Markdown exports of Confluence pages drop fields. Do not treat blank exported fields as omissions.
- Ticket counts change when people leave and tickets are reassigned.
- "Delivered" must match the commitment as written, including its definition of done. If a dependency outside the author's control blocked part of it, use "Partial" and name the dependency.
- Confirm the full attendee list and full names for any meeting before writing it up.

## Back-test (to prove the skill works)
Pick a past week. Draft Sections 2 to 4 and 6 from Slack and Jira only. Compare with the report actually submitted: threads covered, anything the draft found that the report missed, anything it claims that is unsupported. Record the result in the run log.

## Run log
Add one line per run: week, what was learned, what changed in this skill.

- v1.1.0, back-test 1 (a week the skill had been built against, so not held-out): found every Section 3 item the author kept, but kept extra blockers whose outcome lived in meetings, missed meeting-only touchpoints, listed fewer tickets in Section 5 than in Section 3, ran Section 3 cells to 50 to 80 words, left out a carried commitment in Section 2, and read Jira after sprint end. Changes: list checks added to step 10, Section 4 names with roles, Friday snapshot rule, carried-row rule, meetings question in step 9.
- v1.1.0, held-out back-tests 2 and 3 (two different weeks): all list checks passed on both, and Section 3 action cells stayed near 25 words. Findings: Section 1 totals differ from the author's view when sprint membership cannot be rebuilt; blockers with no ticket had no fallback; operations and scope calls were placed in Section 4 where the author files them as Section 3 decisions or blockers (placement rule not yet decided, to be set with the author and tested on a further unseen week); process commitments (checks, reviews) were missed in Section 6. Changes in v1.1.1: membership-limit statement and day-1 view rule for Section 1, no-ticket fallback in step 10.
- v1.2.0 (not yet tested): faithfulness scoring of the three held-out drafts (278 claims) found 3 Unsupported and 23 Stretch, almost all verbs stronger than the evidence (a manager's direction written as the author's, another person's meeting invite written as convened, an ask written as a result) and one stale "reply not yet seen". The author then said the strong, ownership-showing verbs are deliberate (her work is assessed on ownership), and a re-sort showed only 4 of the 23 credited her with someone else's decision or action. Changes: an ownership-voice rule in Writing rules (show ownership by naming what she drove; never credit her with another person's decision, meeting or result; never state an outcome the sources do not show), principle 1 examples, list check (e) in step 10, and a clearer standing-blocker rule (a blocker open from last week returns to Section 3 when this week's evidence shows her acting on it). The author also clarified that blockers with no ticket (chasing a bank, waiting on a reply) show N/A, stay in Section 3 and are not listed in Section 5, so the v1.1.1 placeholder-epic fallback was removed and the Section 3 versus Section 5 check compares ticketed blockers only. Published as a test branch for a side-by-side comparison with v1.1.1; not tested on held-out weeks in this form.

## Before sharing
Each user connects their own Slack, Atlassian and doc accounts. Check your company's rules on AI tools and sensitive data. Keep the pipeline read-only on Slack, Jira and Confluence.
