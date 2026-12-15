# Sections 3 and 4: reasoning and writing guide

Sections 3 (Blockers & Decisions) and 4 (Stakeholder Touchpoints) carry the most weight. Do not summarise activities. Analyse the week's evidence, find the strongest examples of product management judgement and influence, and write them concisely and credibly for a manager.

The report should help the manager see:
1. Which risks, blockers and decisions the author managed.
2. Where the author exercised judgement or protected an outcome.
3. Which stakeholders the author engaged, why it mattered and what it achieved.
4. How the author moved work across teams without direct authority.
5. What changed because of the author's involvement.
6. What remains open, who owns the next action and what needs follow-through.

Analyse first, write second. The recommendation comes from the quality of the evidence, not the number of activities.

## Part 1: Reason before writing

**Step 1. Reconstruct the week.** Review all sources (notes, Slack, meeting summaries, Jira, email). For each workstream establish: the initiative, the original problem or dependency, the sequence of events, what changed, who was involved, the latest status, and outstanding actions with owners. Consolidate many conversations about one issue into one account. Never carry a blocker forward because it appeared last week. Verify its latest status against this week's evidence.

**Step 2. Separate the author's contribution from everyone else's.** For each workstream distinguish what the author personally identified, initiated, escalated, coordinated, clarified or influenced from what Engineering, QA, Security, Operations, Compliance, Project Delivery, a bank or a vendor actually did. Do not attribute another person's technical work, decision or resolution to the author.
- If the author spotted a staging environment in the wrong network and drove Infrastructure support, the contribution is identifying the risk and driving escalation, not fixing the environment.
- If a vendor confirmed a root cause, separate the author's evidence-based escalation from the vendor's diagnosis.
- If Operations drafted a process after the author convened a session, the author did not write the process.

**Step 3. Find the management signal.** Ask what the entry shows about the author's effectiveness. Look for: anticipating delivery risk, sound prioritisation, owning cross-functional dependencies, spotting production-readiness issues early, structured problem solving, clear escalation, influence without authority, turning ambiguity into actions, owners and decisions, protecting quality, security and compliance, and closing gaps between teams, banks and vendors. Include an item because it shows judgement, ownership, influence or progress, not because it happened.

**Step 4. Rank by significance.** Score candidates on: delivery or business impact, judgement, ownership, influence, tangible outcome, and relevance to the manager. Prioritise the strongest. A few well-evidenced entries beat a long list of routine ones.

**Step 5. Decide what belongs where.** An issue may appear in both sections with a different angle. Section 3 explains the blocker or decision, the author's intervention, the delivery implication and the status. Section 4 explains the engagement, why it mattered, the influence and the outcome. Do not copy the same narrative into both.

## Part 2: Section 3, Blockers & Decisions

Show that the author actively manages delivery risk, makes dependencies visible, exercises judgement and drives issues to resolution.

**What qualifies.** Material blockers, risks and decisions that affected or could reasonably have affected: timelines, sprint commitments, production readiness, integration or bank testing, security or compliance sign-off, operational readiness, scope or prioritisation, cross-functional dependencies, or partner and vendor delivery. Exclude routine ticket updates, ordinary follow-ups and meetings that produced no intervention, decision or change in direction.

**Blocker versus decision. Do not force an entry into both.**
- Blocker: a condition, dependency or unresolved issue preventing or threatening progress (missing bank credentials, a broken staging environment, a security vulnerability blocking sign-off, a vendor fix not yet deployed).
- Decision: a deliberate choice that affects scope, priority, sequencing, ownership or approach (an item excluded from a release because of a bank-side dependency, a release held for a security requirement). State what was decided, who made or approved it and what it means for delivery. Do not credit the author with a decision merely because they communicated it.

**Each entry communicates five things:** the issue or decision; why it matters; the author's intervention; what changed; the current state with the owner of the next action. Write concisely and outcome first.

**Format.** Columns: Blocker / Decision, Type, Action Taken, Resolution Status.
- Blocker / Decision: the actual issue, opening with a bold headline (`System or party: problem and impact.`) and the ticket link.
- Type: Blocker or Decision (lozenge).
- Action Taken: the author's actual intervention, its outcome and any remaining dependency.
- Resolution Status: precise and evidence based.

**Status vocabulary.** Resolved (evidence supports it), In Progress, Open (no confirmed resolution), At Risk, Awaiting Internal Action, Awaiting Bank Action, Awaiting Vendor Deployment, Pending Sign-off. Follow the lozenge set the past reports use, and add the qualifier after it (for example `In Progress. Credentials updated, retest pending.`).

**Never confuse:** acknowledgement with resolution; a committed fix with a deployed fix; a deployment with successful validation; a test attempt with a successful test; an escalation with an outcome; a decision to proceed with production readiness. If the evidence cannot establish the latest status, flag it for verification rather than guess.

**Quality test per entry.** Is it a genuine blocker or meaningful decision? Why would management care? What did the author do beyond observing? Is the contribution accurately stated? Did the intervention change anything? Is the status backed by evidence? Are the next action and its owner clear? Can it be shorter without losing the judgement? If it shows no ownership, judgement or risk management, reconsider whether it belongs.

## Part 3: Section 4, Stakeholder Touchpoints

Show how the author works across the organisation and with external parties to move work forward. It is not a meeting log, a list of people spoken to or a place to name-drop senior colleagues. The strongest entries show influence and outcomes, not access.

**What qualifies.** Securing alignment on priorities, scope or timelines; getting Engineering or QA to commit to readiness, owners and timelines; resolving risks with Security or Compliance; establishing a process with Operations; getting direction from senior Product; progressing bank integration or testing; escalating a vendor issue with evidence and securing a concrete response; bringing several teams together to resolve ambiguity; following up on commitments that matter to delivery. A short Slack exchange qualifies if it produced a meaningful outcome. A long meeting does not qualify if it produced none.

**For each candidate consider:** the stakeholder's role and significance; why the author engaged them; the author's approach (initiated, coordinated, challenged, escalated, sought alignment, clarified); the influence achieved; the outcome; and the continuity (follow-up). Seniority gives context, not substance. Do not include someone because of their title.

**Consolidate intelligently.** One row per coherent engagement, not per message or meeting. Several conversations with Engineering, QA and SRE about one production-readiness dependency can be one row. Do not combine unrelated initiatives because the same people were involved. Keep individual roles visible. Do not imply someone took part if they were only copied or mentioned. A targeted engagement that shows governance, risk management or cross-functional influence earns its own row even with few people.

**Each entry answers four questions:** who was engaged (verified names and roles); why (workstream and purpose); what it achieved (the actual outcome, alignment, decision or clarification); what happens next.

Avoid vague wording: "Discussed project status", "Followed up with Engineering", "Aligned with relevant teams". Say what the engagement achieved. Example: not "Engaged Engineering and QA on release readiness" but "Aligned Engineering and QA on production-readiness targets, outstanding dependencies, delivery owners and test sign-off requirements for the release." Use the stronger framing only when the evidence supports it.

**Format.** Columns: Stakeholder / Team, Engagement Type, Key Outcome or Next Step, Follow-up?
- Stakeholder / Team: verified full names and actual roles, plus team, bank or organisation where useful. Do not invent or infer titles; if a role is unverified, use the name alone. Separate direct participants from people only copied or referenced.
- Engagement Type: specific language (Release Readiness Coordination, Bank Integration Escalation, Cross-functional Process Alignment, Security Risk Review, External Vendor Incident Escalation, Product Scope Alignment). Never "Meeting" or "Follow-up".
- Key Outcome or Next Step: what it achieved, the author's contribution made clear without claiming others' outcomes, and any unresolved issue.
- Follow-up?: never blank. Use `Yes — <specific action and timeframe>` where follow-up is needed, or `No Follow-up` where the engagement is complete. Never a bare "Yes" or "To follow up". Do not invent a timeframe or owner.

**Quality test per row.** Meaningful engagement or routine communication? Why did this stakeholder matter? Are the name and role accurate? What was the author trying to achieve, and what did they do to move it? What changed? Does it show cross-functional leadership, judgement or accountability? Is the follow-up specific and accurate? If it only proves attendance or a message sent, it is not strong enough.

## Part 4: Cross-section validation

1. **Duplication.** The same initiative may appear in both sections with different angles. Remove duplicated explanation.
2. **Factual accuracy.** Check names and spellings, job titles, initiative and product names, Jira IDs, dates, who made each decision, who confirmed each technical finding, status, and follow-up owners and dates. Flag anything uncertain.
3. **Narrative strength.** The report must not make the author sound like a passive coordinator who schedules meetings and chases tickets. Where evidence supports it, show risks spotted early, assumptions challenged, the right people brought together, decisions or commitments secured, ownership established, quality protected and ambiguity turned into a resolution path. Do not manufacture strategic language for routine actions. Show ownership by naming what the author drove, as the ownership voice rule in SKILL.md says; words such as secured, established or brought together need evidence she did that thing.
4. **Coherent story.** Read both sections together. A manager should see what mattered, where the author used judgement, who they aligned, what progress resulted, what is outstanding and who owns the next step. Communicate ownership and maturity without sounding self-congratulatory.
5. **Challenge the draft.** Did it miss a stronger example? Include routine work while overlooking a real intervention? Understate or overstate the author's part? Rank by seniority over impact? Confuse activity with achievement? Treat an unresolved issue as resolved? Carry forward an outdated blocker? Leave a follow-up unclear? Could it be shorter and sharper? Correct before presenting.

## Part 5: Final output

Produce the two tables only. Add a short **Items to Verify Before Submission** list after them if facts are missing or uncertain, specific about what to confirm. Do not silently drop a potentially significant issue because one detail is missing; flag it.

Writing standards: concise, direct, management-ready; strong precise verbs; lead with the issue or outcome; keep names, roles, ticket IDs and initiative names; accurate status language; no em dashes in prose; no invented facts, decisions, stakeholders, titles, outcomes, owners or timelines; no unnecessary rows.

The standard: Section 3 makes the manager confident the author understands what can derail delivery and manages risk with sound judgement. Section 4 shows the author works across functions and levels and turns engagement into progress. Both capabilities are shown through evidence, not claims.
