Good instinct to check — yes, changelog-generation skills already exist, and one of them does almost exactly your "GitHub issues → changelog" idea. Here's what I found.

## Closest match to your exact idea

**[peinan/dotfiles — `changelog` skill](https://github.com/peinan/dotfiles/blob/master/src/.claude/skills/changelog/SKILL.md)**
Generates a Keep a Changelog-format `CHANGELOG.md` from **GitHub Issues**, git tags, milestones, and commit history. It classifies changes using GitHub labels first (falling back to conventional-commit prefixes) and maps them to Added/Changed/Fixed/etc. with issue references and version comparison links. Caveats: it lives inside someone's personal dotfiles repo (not packaged for distribution) and the skill text is written in Japanese — so it's a great reference implementation to crib from, but not a drop-in install.

## Well-packaged alternatives (commit/PR-driven rather than issue-driven)

- **[AlemTuzlak/skills — `changelog`](https://github.com/AlemTuzlak/skills)** (~39 stars) — probably the most polished standalone option. Takes a git range (`/changelog v1.4.0...v1.5.0`) or a PR number, outputs Keep-a-Changelog-style release notes in user-facing language, optionally runs `gh release create`. Installable via the Claude Code plugin marketplace (`/plugin marketplace add alemtuzlak/skills`) or dropped into `.claude/skills/` / `.agents/skills/` (works with Copilot CLI, Cursor, Codex, Gemini too).
- **[sp-daewoon/chronicle](https://github.com/sp-daewoon/chronicle)** — a 6-skill docs-lifecycle plugin (ADR, changelog, release, devlog, index, claude-md). Its `changelog` + `release` skills maintain Keep a Changelog entries and generate release notes from the changelog, ADRs, and commits. Zero-dependency, installs via plugin marketplace. Doesn't read GitHub issues directly.
- **[Flagrare/agent-skills](https://github.com/Flagrare/agent-skills)** — full dev-cycle skill set (ticket intake, code review, PR writing, changelogs).
- **[jing11223344/claude-changelog-skill](https://github.com/jing11223344/claude-changelog-skill)** — minimal, git-history-only changelog generator.
- **[phuryn/pm-skills — `release-notes`](https://github.com/phuryn/pm-skills/tree/main/pm-execution/skills/release-notes)** — the one entry already in your local awesome-agent-skills list. PM-flavored: turns tickets (Jira/Linear), git logs, or existing changelogs into user-facing release notes ("lead with the user benefit"). Not GitHub-issue-specific.

Also worth knowing: `tushaarmehtaa/tushar-skills` and `tomique34/claude-skill-creator` both include changelog-related skills (changelog audits / changelog-to-newsletter), and nothing changelog-related exists in Anthropic's official `anthropics/skills` repo. I couldn't check the skills.sh registry directly — it's blocked by the network egress proxy here — so there may be additional entries there worth a quick manual look (`npx skills` search or skills.sh in a browser).

## So, reinventing the wheel?

Partially. The **general "generate a changelog" wheel definitely exists** — if commits/PRs as the source are fine, I'd just install AlemTuzlak's skill or chronicle and move on.

But your specific angle — **issues as the primary source** (issue labels → categories, issue titles → entries, milestones → versions) — is only covered by that one unpackaged, Japanese-language dotfiles skill. So if issue-driven generation is the point, there's a real gap for a clean, distributable version. If you build it, I'd suggest:

1. Reading peinan's SKILL.md first (label-priority classification and the Keep a Changelog mapping are already worked out)
2. Differentiating clearly in your description: "from GitHub **issues** and milestones" — not commits — so it doesn't look like a duplicate of the existing ones
3. Packaging it as a standalone repo with a SKILL.md at a standard path so it's installable via the plugin marketplace / `npx skills add`

Want me to pull down peinan's skill and AlemTuzlak's as starting references, or scaffold the new skill directly?
