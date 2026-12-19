# Hiring Skill

Use `$hiring-skill` to tailor a LaTeX résumé to a job posting and draft outreach for relevant people at the company.

## What's included

- [`SKILL.md`](.agents/skills/hiring-skill/SKILL.md) tells Codex how to match job requirements to evidence in your résumé, revise the LaTeX while preserving the template, and flag gaps separately.
- The same workflow can shortlist up to three people from public professional sources and draft a message for each relevant contact for you to review and send.
- The repository contains the skill instructions and this README. It requires Codex. Web access is needed to research links and contacts, and a local LaTeX toolchain is optional for compilation and layout checks.

## Install in Codex

Clone the repository or download it using **Code → Download ZIP** on GitHub.

```bash
git clone https://github.com/Aniraai/codex-hiring-skill.git
```

Choose how you want to use the skill.

| Scope | Setup |
| --- | --- |
| This repository | Open the checkout in Codex. The included `.agents/skills/hiring-skill/` directory is already in the location Codex scans. |
| Another project | Copy the entire `.agents/skills/hiring-skill/` directory into that project's `.agents/skills/` directory. |
| All your projects | Copy the entire `.agents/skills/hiring-skill/` directory into `~/.agents/skills/` on macOS or Linux, or `%USERPROFILE%\.agents\skills\` on Windows. |

Open the target project in Codex and select `$hiring-skill` in your prompt. If the skill doesn't appear after you copy it, restart Codex. See the [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills) for discovery and setup details.

## Use the skill

Provide a job posting or paste the job description, and attach your master résumé or point Codex to your `.tex` file.

> $hiring-skill Tailor my résumé at resume.tex to the job description below. Keep it to one page, flag requirements I can't substantiate, and draft one short message to a relevant recruiter.

By default, the skill returns tailored LaTeX, the most important job requirements with supporting evidence or gaps, and outreach drafts when relevant contacts can be verified. For a résumé-only edit, say so in your prompt.
