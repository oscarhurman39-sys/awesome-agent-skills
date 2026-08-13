Good instinct to check first. I searched your installed skills, the live VoltAgent/awesome-agent-skills index (~1,500 skills, fetched fresh today), Anthropic's official `anthropics/skills` collection, and a GitHub-wide `SKILL.md` code search. Here's what exists:

## Candidates found

| Skill | Author | What it does | Fit for you |
|---|---|---|---|
| [phuryn/release-notes](https://github.com/phuryn/pm-skills/tree/main/pm-execution/skills/release-notes) | Paweł Huryn (pm-skills, 25k-star repo, MIT) | Generates user-facing release notes from tickets, PRDs, git logs, or changelogs; outputs categorized markdown (New Features / Improvements / Bug Fixes / Breaking Changes / Deprecations) with audience-aware tone | **Closest match.** Takes ticket-style input and produces changelog-style output, but it's PM-oriented and doesn't fetch GitHub issues itself — you'd feed it exported issue content |
| [garrytan/document-release](https://officialskills.sh/garrytan/skills/document-release) | Garry Tan | Updates project docs to match what was just shipped | Adjacent — docs sync, not issue-driven changelog generation |
| [NVIDIA/NemoClaw/nemoclaw-contributor-update-docs](https://github.com/NVIDIA/skills/tree/main/skills/NemoClaw) | NVIDIA | Scans recent git commits and drafts docs for release prep | Commit-driven, project-specific, not general changelog |

Nothing in Anthropic's official collection (it's document/design/API tooling only), and nothing in your currently installed skills covers this (`triage-issue` and `dedupe` work with GitHub issues, but for labeling and duplicate detection).

## Vetting note

I read `phuryn/release-notes`'s actual SKILL.md before recommending it: instructions stay on-topic, no hidden network calls, credential access, or session hooks. The parent repo is actively maintained and MIT-licensed, so you can adapt it freely.

## My take

**Your exact idea — "GitHub issues → changelog" as a self-contained skill that pulls the issues itself — doesn't exist yet.** The closest thing (phuryn/release-notes) handles the *writing* half well but not the *GitHub-fetching* half, and it's framed for PMs working from tickets/PRDs rather than repo maintainers cutting a release.

So you have two reasonable paths:

1. **Adapt instead of reinvent**: install `phuryn/release-notes` and pair it with `gh issue list --state closed --search "milestone:X"` in your workflow. Cheapest option if the writing quality is what you cared about.
2. **Build yours anyway** — it fills a real gap. If you scope it as "fetch closed issues/PRs for a milestone or tag range via `gh`, classify them, emit Keep-a-Changelog format," that's meaningfully different from anything indexed. Since the repo is MIT, you could even borrow phuryn's categorization/tone guidance as a starting point (with attribution).

If you go with option 2 and it gains some real usage, I can help you submit it to awesome-agent-skills later (they require demonstrated community use before listing — brand-new skills get declined, so build first, publish the repo, submit once it has traction).

Want me to install and test `phuryn/release-notes` against one of your repos, or start scaffolding your own skill?
