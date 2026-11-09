# Baryon OS

**Baryon OS is an independent operating system in development, with its own kernel, a familiar desktop and explicit access permissions for apps and services.** This wiki provides an English introduction to the source code, design agreements and verifiable test results.

**Documentation baseline:** 8 November 2026, based on [`main` at commit `6e429de`](https://github.com/simonvanieperen/BaryonOS/commit/6e429de98b5c692ccceaa12973818eecb1622062). **English translation:** 9 November 2026. Repository files remain authoritative. This wiki is not an automatically updated copy.

## Where to start

| Goal | Read |
|---|---|
| Understand what already works and what remains open | [Project status and roadmap](https://github.com/simonvanieperen/BaryonOS/wiki/Project-status-and-roadmap) |
| Understand the kernel, services and main source directories | [Architecture and code map](https://github.com/simonvanieperen/BaryonOS/wiki/Architecture-and-code-map) |
| Build the project or reproduce an existing probe | [Building and testing](https://github.com/simonvanieperen/BaryonOS/wiki/Building-and-testing) |
| Understand the data, AI, NAS and security requirements | [Privacy and security](https://github.com/simonvanieperen/BaryonOS/wiki/Privacy-and-security) |
| Prepare a change and deliver a verifiable result | [Development workflow](https://github.com/simonvanieperen/BaryonOS/wiki/Development-workflow) |
| Check sources or update this wiki | [Sources and wiki maintenance](https://github.com/simonvanieperen/BaryonOS/wiki/Sources-and-wiki-maintenance) |

## Product objective

The project builds an independent OS using its own code. Windows, macOS, Linux, BSD and seL4 do not supply its base kernel. The initial development environment is **x86_64 with UEFI in QEMU**. Rust with `no_std` forms the core; separate processes and bounded permissions isolate components. Development tools and reviewed libraries are permitted. [Project agreements](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md)

Interaction should be familiar: setup, login, desktop, taskbar, search, windows and keyboard shortcuts. **Materiaal** is the data and permissions model underlying documents and tools. An original visual identity and recognisable interaction work together; merely restyling an existing desktop environment does not fulfil the project assignment. [Product direction](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md)

Personal storage is local or, following an explicit choice, encrypted on a paired NAS or with an external storage provider. Built-in system AI must run exclusively on the user's own device. The [privacy requirements](https://github.com/simonvanieperen/BaryonOS/wiki/Privacy-and-security) describe the intended behaviour and the limits of current evidence.

## Project status

The consulted criterion register records **41 of 100 weighted acceptance points**. This is a planning indicator for individually accepted functions. It does not mean that 41% of development time has elapsed or that the OS is 41% secure. Full daily-use and release acceptance remain open. [Register](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json) · [Release assignment](https://github.com/simonvanieperen/BaryonOS/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/FULL-TEST-RELEASE.md)

Always read results alongside their source commit, test profile and limitations. Host tests, native QEMU probes, physical-hardware tests and human audits demonstrate different things. Creating or translating this wiki does not run new OS tests or change acceptance points.

## Direct repository links

[Source code](https://github.com/simonvanieperen/BaryonOS) · [Current project status](https://github.com/simonvanieperen/BaryonOS/blob/main/docs/PROJECT-STATE.md) · [Issues](https://github.com/simonvanieperen/BaryonOS/issues) · [Pull requests](https://github.com/simonvanieperen/BaryonOS/pulls) · [GitHub Actions](https://github.com/simonvanieperen/BaryonOS/actions)
