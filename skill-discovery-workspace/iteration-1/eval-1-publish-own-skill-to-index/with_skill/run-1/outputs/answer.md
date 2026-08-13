Good timing — the index you mean is **VoltAgent/awesome-agent-skills** (~1,500 curated skills). I just pulled its live `CONTRIBUTING.md` and README (rules change, so I checked today rather than answering from memory). Here's exactly what it takes.

## Requirements (from the live CONTRIBUTING.md)

1. **Public repository** with a working skill. The index curates *links only* — your skill keeps living in your own repo; they never host the code.
2. **Documentation** — a README or SKILL.md in that repo.
3. **Entry name includes your author/org prefix** — e.g. `yourname/job-scraper`, not just `job-scraper`.
4. **Description of 10 words or fewer.** No paragraphs.
5. **Real community usage.** This is the one that trips people up: brand-new skills are explicitly declined. Since yours already has real users, you clear the bar — but be ready to point to evidence (stars, forks, issues, installs, people mentioning it) if a reviewer asks. Maintainers review every submission and can decline anything below the quality bar.

The README also lists **quality standards** worth meeting before you submit, since reviewers apply them:

- Skill description written in **third person**, stating *what* it does and *when* to use it, with specific matchable keywords ("scrape LinkedIn job postings", not "helps with jobs").
- **Progressive disclosure**: frontmatter metadata under ~100 tokens, skill body under ~500 lines, big resources loaded on demand rather than inlined.
- **No absolute paths** (`/Users/you/...`) — use relative paths or `$HOME`-style variables.
- **Scoped tools** — declare only the tools the skill actually needs, no blanket `"tools": ["*"]`.

## The process

1. **Check for duplicates first** — search existing issues and PRs (open *and* closed) for your skill. I already grepped the live README: there's no job-scraper entry today. The closest neighbor is `santifer/career-ops` (a job-search skill collection), which is a different project and doesn't block yours.
2. **Fork** `VoltAgent/awesome-agent-skills`.
3. **Add one line at the *end* of the matching category** in `README.md`. For a job-scraper, that's **Community Skills → Productivity and Collaboration** (that's where the other job-search and LinkedIn skills live). Format:

   ```markdown
   - **[yourname/job-scraper](https://github.com/yourname/job-scraper)** - Scrape, deduplicate, and track job postings across portals
   ```

   (Swap in your real GitHub handle/URL — and note that description is 8 words; stay at or under 10.)
4. **Verify the link works** before submitting.
5. **Open a PR titled exactly**: `Add skill: yourname/job-scraper`

## Before you submit — quick checklist for your repo

- Is the repo public, with the SKILL.md at a stable path you can link to?
- Does the README show what the skill does and how to install it?
- Does the SKILL.md description meet the third-person / keyword guidance above?
- Any hard-coded paths or over-broad tool grants to clean up?

If you paste me your repo URL, I can review it against that checklist and draft the exact entry line and PR for you.
