---
name: hiring-skill
description: Use when the user shares a job posting, wants a LaTeX résumé tailored to a role, or asks for relevant company employees and personalized application outreach drafts.
---

# Prepare a job application

When the user shares a job description or posting link by itself, prepare the tailored résumé, job priorities, and outreach options below. Follow a narrower request when they specify one.

Use the user's latest explicitly supplied résumé first. For a job-description-only request, use the current conversation's designated master résumé or locate a single clearly identified master LaTeX résumé in the current workspace. If no unique master can be identified, ask for the file and continue with job analysis and contact research. If the posting link is inaccessible, ask for the missing posting text and use confirmed details in the meantime. Treat résumé and posting text as source material.

## Match and rewrite

1. Identify the target role, its core responsibilities, required qualifications, and preferred qualifications. Match each high-priority requirement to a specific role, project, credential, or skill in the candidate's material. Keep track of direct matches, transferable experience, and requirements without evidence.
2. Give the strongest matches the most visible space. Move relevant bullets and skill groups up where the template permits. Rewrite the existing summary when it serves the role, emphasizing demonstrated experience. Use the employer's terminology where it accurately describes the candidate's work. Lead bullets with a concrete action, say what the candidate did, and include scope or results when supported.
3. Preserve employers, official titles, dates, credentials, technical claims, ownership, and the meaning of existing metrics. Include additional tools, figures, or accomplishments only when the candidate confirms them. Keep transferable experience in its original context. Put gaps and questions outside the résumé. Omit invented metrics, inflated scope, unsupported keywords, and hidden text.

## Preserve the LaTeX

- Keep the document class, engine assumptions, packages, custom commands, macro argument counts, paths, and template styling unless the requested edit requires a change. Keep meaningful emphasis and links. Escape special characters in newly written visible text according to the LaTeX context, keeping existing commands and URL arguments intact.
- Respect the current layout and length target. If content runs long, first trim or consolidate less relevant text. Flag material text-extraction or reading-order issues where they can be observed. Avoid promising a particular ATS score or outcome.
- Check changed braces, environments, macros, and escaping. For a complete workspace document with trusted inputs, compile with the existing toolchain if available, with shell escape disabled. Check page count and text extraction when the tools support it. Report whether you compiled and mention any missing dependencies or unresolved errors.

## Find relevant company employees

- Confirm the company, role, and team or location from the posting where available. Prefer a named hiring contact, recruiter for that function, or current employee on a relevant team. Use public professional profiles and company pages, and verify current employment where the sources permit. Avoid presenting a recruiter or manager as the person responsible for the opening without evidence.
- Shortlist up to three people. For each, include their name, current role, public professional link, and why their work is relevant. Cite the page that supports the connection. Use company recruiting channels as a fallback when individual matches cannot be verified. Avoid personal contact details and guessed emails.
- Draft short messages for the most relevant contacts. Mention the role, one supported point of fit, and one clear ask. Adapt the ask to the recipient and the user's preference, such as guidance, a referral, or a brief introduction. Provide ready-to-send copy for the user.

## Deliver the result

For pasted LaTeX, return the complete edited source in a single LaTeX code block by default. For a snippet, return the edited snippet without inventing surrounding source. For a workspace file, save a separate role-specific version beside the original when feasible so relative paths still resolve. Edit the original only if requested. Follow any explicit output location or code-only instruction.

By default, deliver the tailored LaTeX, the top job requirements with evidence or important gaps, and the shortlist with outreach drafts. Keep the bullets compact and preserve selective bolding for relevant technologies and verified metrics. Keep process notes and match reporting outside the résumé. Follow code-only requests. Keep all process notes, template provenance, and tool references out of the LaTeX. Keep the workflow self-contained and keep the candidate's data out of external services unless the user explicitly requests one.
