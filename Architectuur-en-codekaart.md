# Architectuur en codekaart

[Terug naar de startpagina](https://github.com/simonvanieperen/nieuw-os/wiki)

**Bronstand:** `main` op [`6e429de98b5c`](https://github.com/simonvanieperen/nieuw-os/commit/6e429de98b5c692ccceaa12973818eecb1622062), gecontroleerd op 8 november 2026.

Nieuw OS gebruikt een eigen Rust-kernel, een eigen UEFI-loader en afzonderlijke systeemdiensten. Het eerste uitvoeringsdoel is x86_64 in QEMU. De projectopdracht behoudt een eigen implementatie; Rust/LLVM, firmware, emulatie en gecontroleerde bibliotheken zijn ontwikkelmiddelen. Zie de [projectinstructies](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md).

## Lagen en bevoegdheden

De loader draagt gecontroleerde bootinformatie over aan de kernel. De kernel beheert de privilegegrens, geheugen en processen. Een **capability** is een afgebakend recht op een bepaald object; **IPC** is berichtenverkeer tussen processen. De capability-engine verwerkt rechten en berichten zonder zelf gebruikerspointers te lezen. De [syscallgrens](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/kernel/src/m2/m3/m4.rs) valideert en kopieert de gebruikersgegevens afzonderlijk.

Diensten krijgen taakgebonden bevoegdheden. Het netwerk krijgt een eigen servicepad; het venstersysteem gebruikt aparte invoer- en weergaverechten. Apps krijgen hierdoor niet automatisch toegang tot de netwerkkaart, framebuffer, schijf of sleutels. Dit beschrijft de gekozen grenzen en aanwezige bouwstenen; volledige productafdwinging moet per acceptatiecriterium worden aangetoond.

Materiaal is het gegevens- en rechtenmodel. De shell volgt volgens de actuele opdracht herkenbare desktopconventies, met vensters, taakbalk en zoeken. Oudere voorstellen die een geheel onbekende desktop verplicht stellen, zijn niet de huidige productrichting.

## Waar vind je wat?

| Onderdeel | Ingang in de broncode | Verantwoordelijkheid |
|---|---|---|
| UEFI-loader | [`boot/loader/src/main.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/boot/loader/src/main.rs) | Firmwareoverdracht en gecontroleerde kernelstart. |
| Kernel | [`kernel/src/main.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/kernel/src/main.rs) | Bare-metalstart en selectie van native uitvoeringsprofielen. |
| Rechten en IPC | [`crates/capability-core/src/lib.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/crates/capability-core/src/lib.rs) | Procesgebonden rechten, delegatie, intrekking en begrensde berichten. |
| Documentopslag | [`services/volume/src/lib.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/services/volume/src/lib.rs) | Copy-on-write-volume, domeinen, revisies, collecties en herstelbare geschiedenis. |
| Sleuteldienst | [`services/keyring/src/lib.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/services/keyring/src/lib.rs) | Entropycontrole, sleutelafleiding en versleuteling met gepinde bibliotheken. |
| Netwerk | [`services/network-service/src/lib.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/services/network-service/src/lib.rs) · [`services/net-stack/src/lib.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/services/net-stack/src/lib.rs) | Begrensde gebruikersruimtedienst en Ethernet/IPv4/TCP-bouwsteen. |
| Native Materiaal | [`ui/native/README.md`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/ui/native/README.md) | Documentbediening, eigen renderer en lokale semantiek voor toegankelijkheid. |
| Venstersessie | [`sdk/examples/window-session/src/main.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/sdk/examples/window-session/src/main.rs) | Compositie, oppervlakken, invoer, klembord en wachten bij afwezig werk. |
| Appbouwstenen | [`sdk/README.md`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/sdk/README.md) | Runtimewrappers, getypeerde handles, clients en documentinterfaces. |
| NAS-onderzoek | [`services/nas/README.md`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/services/nas/README.md) | Node-hostproeven en Rust-bouwstenen voor verdere native aansluiting. |
| Quantumuitvoering | [`experiments/quantum/native/src/lib.rs`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/experiments/quantum/native/src/lib.rs) | Begrensde lokale qsim-adapter; afzonderlijk van de ruimere hostproef. |

## Belangrijke implementatiegrenzen

Het documentvolume gebruikt FNV-controlesommen om onbedoelde corruptie en onderbroken writes te herkennen. Dat levert geen encryptie, authenticiteit of rollbackbescherming op. De aanwezigheid van een sleuteldienst sluit het afzonderlijke criterium voor geauthenticeerde persoonlijke opslag niet automatisch.

De native netwerkacceptatie gebruikt een synthetische Ethernetpeer. De NAS-map bevat daarnaast een afzonderlijke hostproef met hybride TLS. Deze twee routes samen vormen nog geen volledig geïntegreerde, dagelijks bruikbare NAS- of internetvoorziening.

Voor quantum bestaat inmiddels native acceptatie van lokale softwaresimulatie. De native adapter begrenst een taak tot zes qubits, 64 gates en 4.096 shots. Dit is geen fysieke quantumprocessor of gemeten quantumversnelling. Zie [L02-acceptatie](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification/L02-ACCEPTANCE.md).

## Broncontrole en onderhoud

De gehoste Graphify-index wees tijdens deze controle naar dezelfde commit als `main`. Graphify is gebruikt om definities en bestandsrelaties te vinden; de relevante bestanden zijn vervolgens via GitHub gelezen. Sommige relaties ontbreken of zijn semantisch afgeleid. De graaf is geen runtimebewijs en geen volledige afhankelijkheidsanalyse.

Het [architectuuroverzicht](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/ARCHITECTURE.md) bewaart ook historische voorstellen. Lees implementatiecontracten daarom samen met actuele code, het [criteriumregister](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json) en het bijbehorende versiegebonden testbewijs. Bij een nieuwe bronstand moeten deze links en de beschreven grenzen opnieuw worden gecontroleerd.
