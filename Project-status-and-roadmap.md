# Project status and roadmap

[Back to the home page](https://github.com/simonvanieperen/BaryonOS/wiki)

**Source baseline reviewed:** `main` at [`6e429de98b5c`](https://github.com/simonvanieperen/BaryonOS/commit/6e429de98b5c692ccceaa12973818eecb1622062), checked on 8 November 2026. English translation: 9 November 2026.

**The recorded development status is 41 out of 100 weighted acceptance points.** This wiki summarises the existing [criteria register](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json). Its most recent assessment is dated 7 November 2026 and is bound to integration source `69265f4b1d1220ea3eee6a9358ca09dc5a8b5e7d`. Creating or translating this wiki adds no product acceptance or new test results.

## Fixed product rubric

The score is a planning measure of demonstrably delivered functionality. It does not predict the remaining development time or express a security percentage. One hundred points represents the agreed complete, maintainable OS suitable for daily use on documented supported hardware.

| Product track | Achieved / total | Accepted criteria in the register |
|---|---:|---|
| Independent kernel and process isolation | 13 / 15 | K01–K05, K07 |
| Storage and data recovery | 13 / 15 | S01–S08 |
| Hardware, drivers and power | 1 / 12 | H01 |
| Native Materiaal and accessibility | 4 / 15 | U01 |
| Internet and network services | 3 / 10 | N01 |
| Security, privacy and updates | 4 / 12 | B01, B03 |
| Apps, SDK and installation | 2 / 8 | A01 |
| Personal NAS and multiple devices | 0 / 5 | None |
| Local AI and quantum runtime | 1 / 3 | L02 |
| Daily use and a maintainable release | 0 / 5 | None |
| **Total** | **41 / 100** | **Rubric v1** |

The evidence links and conditions for each criterion are recorded in [`progress.json`](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json). A partially working feature may exist while its broader criterion remains open.

## What the accepted components demonstrate

**Kernel and storage.** The register accepts independent UEFI boot, memory and process isolation, capabilities/IPC, process management and resource management, among other functions. Recorded storage acceptance covers native block I/O, cold recovery, a domain-bound catalogue, space reuse, document history and uncertain-I/O handling. Full multicore criterion K06 and backup/export S09 remain open.

**Native window session.** [U01 acceptance](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification/mature-session-20261102/U01-ACCEPTANCE.md) describes two isolated apps, input focus, draggable windows, and preservation of the draft and calculation during compositor recovery. This does not close U02–U06: daily interaction, complete Materiaal tasks, accessibility, settings and user research have separate requirements.

**Networking.** N01 covers the native packet and transport stack with a controlled synthetic peer. [Network evidence](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification/n01-native-service-20261102/README.md) describes the tested scope. Daily internet use, native authenticated transport and complete network permissions remain separate open criteria.

**Quantum.** [L02](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification/L02-ACCEPTANCE.md) accepts a local software simulator on the independent OS, with a separate caller and job service, cancellation and resource limits. This does not demonstrate a physical QPU, quantum acceleration or useful local system AI; L01 remains open.

## Open product boundaries

Native authenticated personal storage, the complete trusted distribution chain, independent security review and the full native privacy contract remain open. B01 and B03 therefore must not be summarised as proof that the entire OS is secure.

NAS integration, automatic synchronisation, multiple devices and key management across those devices are not yet an accepted product track. [The NAS documentation](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/services/nas/README.md) distinguishes host probes, Rust building blocks and missing native execution evidence.

Physical-hardware support, long-term stability and a maintainable product release have separate gates. A successful QEMU probe on a particular source commit does not demonstrate those properties. Earlier test results remain bound to their original source and profile; this wiki review did not rerun Rust, QEMU or hardware tests.

## Follow the existing roadmap

Use the repository as the authoritative source:

1. [PROJECT-STATE.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/PROJECT-STATE.md) for the latest checkpoint, source version, blockers and next step.
2. [progress.json](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json) and [PROGRESS.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/PROGRESS.md) for criteria, weights, evidence and calculation.
3. [FULL-TEST-RELEASE.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/FULL-TEST-RELEASE.md) for the complete release brief and acceptance conditions.
4. [ROADMAP.md](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/ROADMAP.md) for the product and development route.

This wiki does not create a second roadmap or award points itself. At the next assessment, the source baseline, score and evidence references must be updated together; historical checkpoints remain clearly identified as historical.
