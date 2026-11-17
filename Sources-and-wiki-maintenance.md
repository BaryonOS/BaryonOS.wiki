# Sources and wiki maintenance

[← Home](Home)

**This wiki helps readers find the project sources; contracts, progress and test evidence are maintained in the main repository.** It does not introduce a second criteria register or a different release brief.

## Source baseline for this edition

| Item | Recorded baseline |
|---|---|
| Canonical repository | `BaryonOS/BaryonOS`, formerly `simonvanieperen/BaryonOS` and `simonvanieperen/nieuw-os` |
| Current authority links | `main`; repository file targets checked against [`b718f6bafdfc4927d3b7acfe786e67dcb8f88eec`](https://github.com/BaryonOS/BaryonOS/commit/b718f6bafdfc4927d3b7acfe786e67dcb8f88eec) on 17 November 2026 |
| Historical code and evidence baseline | [`6e429de98b5c692ccceaa12973818eecb1622062`](https://github.com/BaryonOS/BaryonOS/commit/6e429de98b5c692ccceaa12973818eecb1622062), reviewed on 8 November 2026 |
| English translation | 9 November 2026; historical technical evidence preserved |

Links containing `main` lead to the current authority for changeable contracts, status, progress, roadmap and commands. Fixed commit links identify historical code or evidence; they do not assert current acceptance. Current scores and criterion states are deliberately not copied into this Wiki. Earlier editions remain in its existing Git history.

## Which source answers which question?

| Question | Authoritative project source |
|---|---|
| What are the brief and working conventions? | [AGENTS.md](https://github.com/BaryonOS/BaryonOS/blob/main/AGENTS.md) |
| Which licensing terms and notices apply? | [LICENSING.md](https://github.com/BaryonOS/BaryonOS/blob/main/LICENSING.md) |
| How can a vulnerability be reported? | [SECURITY.md](https://github.com/BaryonOS/BaryonOS/blob/main/SECURITY.md) |
| Where does the work stand, and what is the next step? | [PROJECT-STATE.md](https://github.com/BaryonOS/BaryonOS/blob/main/docs/PROJECT-STATE.md) |
| Which features contribute to the score? | [progress.json](https://github.com/BaryonOS/BaryonOS/blob/main/docs/progress.json) and [PROGRESS.md](https://github.com/BaryonOS/BaryonOS/blob/main/docs/PROGRESS.md) |
| When is the full test release accepted? | [FULL-TEST-RELEASE.md](https://github.com/BaryonOS/BaryonOS/blob/main/docs/FULL-TEST-RELEASE.md) |
| What is the technical and product route? | [ROADMAP.md](https://github.com/BaryonOS/BaryonOS/blob/main/docs/ROADMAP.md) |
| Which data and privacy requirements apply? | [LOCAL-PRIVACY-CONTRACT.md](https://github.com/BaryonOS/BaryonOS/blob/main/docs/LOCAL-PRIVACY-CONTRACT.md) |
| Which project decisions have authority? | [DECISIONS.md](https://github.com/BaryonOS/BaryonOS/blob/main/docs/DECISIONS.md) |
| Which commands and gates apply to a change? | [DEVELOPMENT.md](https://github.com/BaryonOS/BaryonOS/blob/main/docs/DEVELOPMENT.md), [CODEX-WORKFLOW.md](https://github.com/BaryonOS/BaryonOS/blob/main/docs/CODEX-WORKFLOW.md) and [workflow files](https://github.com/BaryonOS/BaryonOS/tree/main/.github/workflows) |
| What was actually executed? | Source-bound reports under [docs/verification/](https://github.com/BaryonOS/BaryonOS/tree/main/docs/verification); retain each report's own source and profile |

The README and project state retain historical sections. Check the date, current criteria, relevant code and associated acceptance bundle together. Current execution context is at the top of `docs/PROJECT-STATE.md`; a pinned historical checkpoint must never be labelled latest or current.

## Role of Graphify

The hosted Graphify connection was used for the original code map. Results are a static representation of the indexed source. A discovered relationship is not an executed test; a missing relationship does not prove that no dependency exists. Check the index commit and relevant source files before building on the map. The [current project conventions](https://github.com/BaryonOS/BaryonOS/blob/main/AGENTS.md) specify the hosted graph and prohibit a second local index.

## Updating the wiki

1. Determine the source commit and read the current checkpoint, relevant decisions and criterion register.
2. Update the affected existing pages in clear English; preserve compatibility slugs and the distinction between design, host prototype, native execution and physical acceptance.
3. Link changeable claims to their canonical repository source on `main`. Do not maintain a second score, accepted-ID list, status register or roadmap here. Keep historical code and test evidence pinned and explicitly labelled historical.
4. Check Home navigation, compatibility targets, repository file links and readability. Update the existing sidebar or footer when needed.
5. Save a descriptive change in the existing Wiki repository after review. Its Git history preserves earlier editions; no replacement Wiki or copied page tree is required.

GitHub supports the Wiki editor and the Wiki's separate Git repository. See the [GitHub guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

## References

Baryon OS project. (2026). *Project documentation and source code*. [Canonical repository](https://github.com/BaryonOS/BaryonOS); authority pointers reviewed against commit `b718f6bafdfc4927d3b7acfe786e67dcb8f88eec` on 17 November 2026. Historical code-map baseline: [commit `6e429de98b5c692ccceaa12973818eecb1622062`](https://github.com/BaryonOS/BaryonOS/tree/6e429de98b5c692ccceaa12973818eecb1622062).

GitHub. (n.d.). *Adding or editing wiki pages*. GitHub Docs. Retrieved 8 November 2026, from https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages
