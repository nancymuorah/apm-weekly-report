# apm-weekly-report

A Claude plugin that drafts an Associate Product Manager's weekly accountability report from your own Slack activity, Jira sprint boards and past Confluence reports. It writes the Blockers & Decisions and Stakeholder Touchpoints sections with judgement, so only high-value entries make the report. Draft only: you review and publish.

## Install

In Claude Code:

```
/plugin marketplace add OWNER/apm-weekly-report
/plugin install apm-weekly-report@apm-skills
```

Replace `OWNER` with the GitHub account that hosts this repository.

No plugin support? Download `dist/weekly-accountability-report.zip` and upload it where your Claude app accepts a skill file.

## Before you use it
- Connect your own Slack and Atlassian (Jira and Confluence) accounts. Read access is enough.
- Fill the placeholders in `plugins/apm-weekly-report/skills/weekly-accountability-report/SKILL.md`: boards, Confluence space and parent page.
- Check your company's rules on AI tools and sensitive data. This repo contains no company data. Keep it that way when you contribute.

Full details: [plugin README](plugins/apm-weekly-report/README.md).

## Contribute
Every correction goes in `references/mistake-log.md`. Lasting lessons go in `SKILL.md`. Open a pull request with synthetic examples only.

## Licence
MIT.
