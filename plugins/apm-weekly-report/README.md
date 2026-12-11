# apm-weekly-report

A Claude plugin that drafts an APM weekly accountability report from your own Slack activity, Jira sprint boards and past Confluence reports. It writes Sections 3 (Blockers & Decisions) and 4 (Stakeholder Touchpoints) with judgement, so only high-value entries make the report. It produces a draft only. You review and publish.

## What you need
- Claude Code or Claude with plugin support.
- Your own connected accounts: Slack, Atlassian (Jira and Confluence). Read access is enough.
- Your team's report template and the location of past reports.
- Permission under your company's rules on AI tools and sensitive data. Check before use.

## Install
Marketplace install, from a repository that holds this plugin and `.claude-plugin/marketplace.json`:

```
/plugin marketplace add <owner>/<repo>
/plugin install apm-weekly-report@apm-skills
```

Local install, from a copy of this folder:

```
/plugin marketplace add ./path/to/repo-containing-this-plugin
/plugin install apm-weekly-report@apm-skills
```

Skill-only install (for Claude apps that accept a skill upload): upload `weekly-accountability-report.zip`, which contains the skill folder with `SKILL.md` and its `references/`.

## Set up for your team
Open `skills/weekly-accountability-report/SKILL.md` and fill the placeholders in angle brackets: `<BOARD_A>`, `<BOARD_B>`, `<SPACE>`, `<PARENT>`. Tell Claude your Slack user id, your manager and your report template on first run.

## Use
Ask: "Draft my weekly report for this week." Claude fetches your Slack messages and Jira sprint data, finds last week's report, drafts the sections, and asks you one batch of questions. It does not publish until you say so.

## Improve it
Every correction from you goes into `references/mistake-log.md`, and lasting lessons go into `SKILL.md`. Share improvements back so every APM benefits.

## Safety
- Read-only on Slack, Jira and Confluence. It publishes a Confluence page only on your explicit go-ahead.
- Keep company-confidential detail out of anything shared outside the company's own tools.
- Use synthetic data when teaching or demoing the skill.
