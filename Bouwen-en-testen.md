# Bouwen en testen

[Home](Home) · [Ontwikkelwerkwijze](Ontwikkelwerkwijze)

Deze pagina geeft een instaproute voor het bouwen en testen van de eigen x86_64-kernel met UEFI en QEMU. De commando's zijn gecontroleerd tegen broncommit [`6e429de9`](https://github.com/simonvanieperen/nieuw-os/commit/6e429de98b5c692ccceaa12973818eecb1622062), op 8 november 2026. Voor deze wiki zijn geen builds of VM-tests uitgevoerd.

## Ontwikkelomgeving

De basisroute gebruikt Python 3, Git, QEMU voor x86_64 en een passend OVMF CODE/VARS-paar. De roottoolchain is vastgezet op Rust **1.90.0**, met `rustfmt`, `clippy`, `x86_64-unknown-uefi` voor de loader en `x86_64-unknown-none` voor de kernel. Linux-hosttests hebben ook een werkende C-linker nodig; de beschreven Windowsroute gebruikt MSVC. Controleer aparte workspaces altijd op hun eigen vereisten. [Toolchain][toolchain] · [Omgevingshandleiding][development]

Gebruik de bestaande ontwikkelomgeving. Bij ontbrekende firmware kunnen `OS_OVMF_CODE` en `OS_OVMF_VARS` naar twee bestanden uit dezelfde passende firmwarebuild wijzen. Zet geen globale Cargo-target voor de gehele repository: hosttests en de twee cross-targets hebben verschillende functies.

## 1. Bron en gereedschappen controleren

Voer de opdrachten vanuit de repositoryroot uit. De voorbeelden gebruiken `python3`; op de beschreven Windowsroute heet de opdracht `python`.

```sh
git status --short
git branch --show-current
git rev-parse HEAD
python3 -B tools/preflight.py --strict --strict-host-tests
```

Bewaar bestaand werk en noteer de broncommit. Preflight inventariseert de gereedschappen en vereiste targets; exitcode 2 betekent dat de geselecteerde vereisten ontbreken. Een geslaagde inventaris is nog geen succesvolle build of boot. [Preflight][preflight]

## 2. De basisboot uitvoeren

```sh
python3 -B tools/build.py
python3 -B tools/run.py --smoke
```

De eerste opdracht bouwt de eigen UEFI-loader en ELF-kernel en inspecteert de artifacts. De tweede draait de eindige M1-rooktest. Succes vereist de verwachte kernelmarkers, de juiste QEMU-uitkomst en geen time-out. Deze basisroute beoordeelt bootgedrag; gebruik voor de desktop en diensten hun afzonderlijke profielen. [Buildscript][build] · [Bootrunner][run]

## 3. Een passende acceptatieproef kiezen

De bredere basisbootproef start met:

```sh
python3 -B tools/test.py
```

Deze omvat hosttests, koude starts en negatieve bootgevallen. De bewuste hangproef gebruikt een echte time-out van ongeveer 60 seconden. Het script herstelt daarna de gewone basisbuild. Alleen `status: completed` en `passed: true` in zijn rapport tellen als volledig geslaagde suite. [Bootacceptatie][test]

Voor de bestaande native opslagrooktest:

```sh
python3 -B tools/build.py --kernel-feature milestone-m6c
python3 -B tools/run_m6c.py --case normal --smoke
```

Deze route gebruikt synthetische wegwerpvolumes. De volledige M6c/M6d-gate, crashproeven en bewijsregistratie staan in de [ontwikkelhandleiding][development].

De gewone desktopbuild gebruikt `--kernel-feature native-window-session`; het afzonderlijke `native-window-session-probe`-profiel hoort bij de geautomatiseerde herstelproef. Volg voor die uitgebreidere route het [U01-acceptatiedossier][u01] en de huidige workflow, inclusief de daar vereiste firmware- en ROM-paden.

## Bewijs bewaren

Voer suites met gedeelde buildoutputs achtereenvolgens uit. Gebruik afzonderlijke worktrees voor onafhankelijk parallel werk en houd schrijvende VM-images buiten synchronisatiemappen. Koppel geen echte hostschijven aan deze proeven.

Bewaar per run broncommit, configuratie, exacte opdracht, exitstatus, logs en artifacthashes. Bestaande bewijsarchieven mogen niet door een nieuwe uitvoering worden overschreven. Hosttests, een cross-build, een QEMU-run en een fysieke hardwaretest blijven afzonderlijke bewijsniveaus. De [teststrategie][strategy] en [actuele CI-configuratie][ci-live] bepalen welke aanvullende controles bij een wijziging horen.

[toolchain]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/rust-toolchain.toml
[development]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/DEVELOPMENT.md
[preflight]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/tools/preflight.py
[build]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/tools/build.py
[run]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/tools/run.py
[test]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/tools/test.py
[u01]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification/mature-session-20261102/U01-ACCEPTANCE.md
[strategy]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/TEST-STRATEGY.md
[ci-live]: https://github.com/simonvanieperen/nieuw-os/blob/main/.github/workflows/ci.yml
