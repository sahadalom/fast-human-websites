# fast-human-websites

A skill that teaches any AI agent to build fast, responsive websites that look and feel human-made — not AI-generated.

## What it is

`skill.md` is a playbook for an AI coding agent (Claude, Antigravity, or any agent that reads skill files). Give it to your agent before it builds a website, and the agent will build by these rules:

- **Design:** light surfaces, one deep primary color + one warm accent, one font — and a hard ban on the usual AI look (no purple-blue gradients, no lorem ipsum, no fake testimonials, no fake badges).
- **Speed:** the PageSpeed 100 recipe — inline critical CSS, load heavy code only where it is needed, measure with real Lighthouse.
- **UX:** dopamine done honestly — instant tap feedback, visible progress, forgiving streaks, confetti at most once per session, no fake urgency.
- **Trust:** honest claims only, real content, free value first, and trust pages (About, Contact, Editorial Policy, Corrections).
- **SEO & AI search:** segmented sitemaps, schema that still works, robots.txt for AI crawlers, llms.txt.
- **Method:** audit the whole site first, fix per place — never apply a fix everywhere blindly. Verify with independent full-scope checks.
- **Accessibility:** roles, labels, contrast, focus, reduced motion, 44px tap targets.

## How to use it

1. Copy `skill.md` into your agent's skills folder (for example Claude Code skills, Antigravity skills, or any agent that reads Markdown skill files).
2. Tell the agent to follow the skill when it builds or rebuilds a website.
3. Check the work against the verification checklist at the end of `skill.md` before you call it done.

## Where it comes from

Distilled from building [PharmExamPro](https://pharmexampro.com) — a live PTCB exam-prep site (Next.js, 1,724 questions) that scores 100/100/100/100 on Google PageSpeed, mobile and desktop. The skill contains the knowledge, not the site: no code, no content, and no business data from PharmExamPro is in this repo.

## Tested

A fresh agent following only this skill built a demo landing page (a fictional CDL permit-prep site) with a working 10-question diagnostic, honest pricing, and zero console errors. 5 of 9 verification checks passed on the first run; the skill was then fixed from the test findings (a hard Next-button placement rule, a sitemap note for one-page demos, and a dark-mode contrast check).

## License

MIT — see [LICENSE](LICENSE). Use it, share it, improve it.
