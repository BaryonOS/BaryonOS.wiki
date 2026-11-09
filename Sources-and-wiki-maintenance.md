# Sources and wiki maintenance

[← Home](https://github.com/simonvanieperen/BaryonOS/wiki)

**This wiki helps readers find the project sources; contracts, progress and test evidence are maintained in the main repository.** It does not introduce a second criteria register or a different release brief.

## Source baseline for this edition

| Item | Recorded baseline |
|---|---|
| Repository | `simonvanieperen/BaryonOS`, formerly `simonvanieperen/nieuw-os` |
| Branch consulted | `main` |
| Source commit | [`6e429de98b5c692ccceaa12973818eecb1622062`](https://github.com/simonvanieperen/BaryonOS/commit/6e429de98b5c692ccceaa12973818eecb1622062) |
| Documentation date | 8 November 2026 |
| English translation | 9 November 2026; existing technical evidence preserved |
| Progress assessment in the source | 7 November 2026; its own source binding is stated in `docs/progress.json` |

The wiki uses fixed commit links for substantive references. Links containing `main` explicitly lead to the latest state, which may later differ from this edition.

## Which source answers which question?

| Question | Authoritative project source |
|---|---|
| What are the brief and working conventions? | [AGENTS.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md) |
| Where does the work stand, and what is the next step? | [PROJECT-STATE.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/PROJECT-STATE.md) |
| Which features contribute to the score? | [progress.json](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json) and [PROGRESS.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/PROGRESS.md) |
| When is the full test release accepted? | [FULL-TEST-RELEASE.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/FULL-TEST-RELEASE.md) |
| What is the technical and product route? | [ROADMAP.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/ROADMAP.md) |
| Which data and privacy requirements apply? | [LOCAL-PRIVACY-CONTRACT.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/LOCAL-PRIVACY-CONTRACT.md) |
| What was actually executed? | Source-bound reports under [docs/verification/](https://github.com/simonvanieperen/BaryonOS/tree/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification) |

The extensive README and project state contain historical sections. An old sentence about a missing desktop or exclusively host-based quantum execution may therefore have been superseded. Check the date, current criteria, relevant code and associated acceptance bundle together.

## Role of Graphify

The hosted Graphify connection was used to locate the code structure and relevant components. Results are a static representation of the indexed source. A discovered relationship is not an executed test; a missing relationship does not prove that no dependency exists. Check the index commit and relevant source files before building on the map. The project convention is to avoid maintaining a second local Graphify index. [Graphify conventions](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md)

## Updating the wiki

1. Determine the new source commit and read the current checkpoint, relevant decisions and criteria register.
2. Update only the affected wiki pages; preserve the distinction between design, host prototype, native execution and physical acceptance.
3. Update the source commit, documentation date and changed evidence links together. Existing test evidence remains bound to its original source.
4. Check page navigation, file links and readability. Update the sidebar when pages change.
5. Save a descriptive wiki change. Changes can be retrieved through the page history.

GitHub supports editing through the wiki editor and through the wiki's separate Git repository. The first page is created on GitHub; the wiki can then be cloned. [GitHub guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)

## References

Baryon OS project. (2026). *Project documentation and source code* (commit `6e429de98b5c692ccceaa12973818eecb1622062`; originally published as Nieuw OS). GitHub. https://github.com/simonvanieperen/BaryonOS/tree/6e429de98b5c692ccceaa12973818eecb1622062

GitHub. (n.d.). *Adding or editing wiki pages*. GitHub Docs. Retrieved 8 November 2026, from https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages
