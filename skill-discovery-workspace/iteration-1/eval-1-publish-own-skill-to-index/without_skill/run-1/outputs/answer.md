# Getting your job-scraper skill listed on Awesome Agent Skills

The index you mean is **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)**. I read its `CONTRIBUTING.md` and README quality-standards section, and checked their PR history for duplicates. Here's the full picture.

## How the index works

It's a **links-only curated list** — they don't host skills. Your skill keeps living in its own repo; you just add one line to their `README.md` via PR. All submissions are hand-reviewed, and they explicitly decline things that don't meet the quality bar.

## The requirements

From `CONTRIBUTING.md`:

1. **Public repository with a working skill**
2. **Documentation** — a README or `SKILL.md`
3. **Author/org prefix in the entry name** — e.g. `yourhandle/job-scraper`
4. **Description of 10 words or fewer** — no paragraphs
5. **Real community usage** — this is the one they stress most. Brand-new skills are rejected outright; the README says "Please don't submit skills you created 3 hours ago." Since you're getting real users, you clear this bar — but be ready to point at evidence (stars, installs, issues/PRs from users, posts about it).

They also publish quality criteria your `SKILL.md` should meet:

| Area | What they want |
|------|----------------|
| Description | Third person; says *what* it does and *when* to use it, with specific matchable keywords |
| Progressive disclosure | Frontmatter under ~100 tokens; skill body under 500 lines; large docs loaded on demand |
| Paths | No hard-coded absolute paths (`/Users/alice/...`); use relative paths or `$HOME` |
| Tools | Request only the tools the skill needs — no blanket `"tools": ["*"]` |

## One thing to sort out first

Your job-scraper currently lives inside your `ai-job-search` workspace repo, which contains your personal candidate profile, CVs, and cover letters. For the listing you need a **public repo** where the skill is the product. I'd suggest either:

- Extracting the skill into its own repo (e.g. `yourhandle/job-scraper-skill`), with a clean `SKILL.md`, install instructions, and zero personal data; or
- Publishing a sanitized public version of the workspace and linking directly to the skill's folder (deep links to a skill path within a repo are common in the list).

Before submitting, scrub for: personal info, absolute paths, and any credentials/config specific to your machine. If the description in your `SKILL.md` mentions your local portal CLIs, generalize it so it makes sense to a stranger.

## The process

1. **Search existing PRs and issues first** (open *and* closed) — they ask for this. I already checked: there's no listed job-scraper duplicate. Closest neighbors are `santifer/career-ops` and `Paramchoudhary/ResumeSkills` in the "Productivity and Collaboration" section, and two closed job-related PRs (`landedjobs/ai-job-hunt-os` #839, `liepin-jobs` #247) that didn't make it — worth skimming those for why they were declined.
2. **Fork the repo** and edit `README.md`.
3. **Add your entry at the end of the matching subcategory** under "Community Skills". For a job-scraper, that's **Productivity and Collaboration** (where the other career/job-search skills live). Format:

   ```markdown
   - **[yourhandle/job-scraper](https://github.com/yourhandle/job-scraper)** - Scrape and deduplicate job postings from LinkedIn and local boards
   ```

   (Keep the description to 10 words or fewer — mine above is at the limit; trim to taste.)
4. **Verify the link works** from an incognito window.
5. **Open a PR titled** `Add skill: yourhandle/job-scraper`. In the PR body, briefly note the real-world usage — that's what their review keys on.

## Summary checklist

- [ ] Skill in its own public repo with `SKILL.md`, no personal data
- [ ] `SKILL.md` meets their quality criteria (third-person description, <500 lines, no absolute paths, scoped tools)
- [ ] Evidence of real users you can cite in the PR
- [ ] One-line entry, ≤10-word description, added to end of "Productivity and Collaboration"
- [ ] PR title: `Add skill: yourhandle/job-scraper`

Want me to help extract the skill into a standalone public repo and draft the `SKILL.md` + PR? I can also sanity-check it against their quality criteria before you submit.
