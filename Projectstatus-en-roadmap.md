# Projectstatus en roadmap

[Terug naar de startpagina](https://github.com/simonvanieperen/nieuw-os/wiki)

**Gelezen bronstand:** `main` op [`6e429de98b5c`](https://github.com/simonvanieperen/nieuw-os/commit/6e429de98b5c692ccceaa12973818eecb1622062), gecontroleerd op 8 november 2026.

**De geregistreerde ontwikkelstand is 41 van 100 gewogen acceptatiepunten.** Deze wiki vat het bestaande [criteriumregister](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json) samen. De laatste beoordeling daarin dateert van 7 november 2026 en is gekoppeld aan integratiebron `69265f4b1d1220ea3eee6a9358ca09dc5a8b5e7d`. Het maken van deze wiki voegt geen productacceptatie of nieuwe testuitslag toe.

## Vaste productrubric

De score is een planningsmeter voor aantoonbaar gerealiseerde functies. Zij voorspelt geen resterende ontwikkeltijd en drukt geen veiligheidspercentage uit. Honderd punten staat voor het afgesproken volledige, dagelijks bruikbare en onderhoudbare OS op gedocumenteerde ondersteunde hardware.

| Productspoor | Behaald / totaal | Geaccepteerde criteria in het register |
|---|---:|---|
| Eigen kern en procesisolatie | 13 / 15 | K01–K05, K07 |
| Opslag en gegevensherstel | 13 / 15 | S01–S08 |
| Hardware, drivers en energie | 1 / 12 | H01 |
| Native Materiaal en toegankelijkheid | 4 / 15 | U01 |
| Internet en netwerkdiensten | 3 / 10 | N01 |
| Beveiliging, privacy en updates | 4 / 12 | B01, B03 |
| Apps, SDK en installatie | 2 / 8 | A01 |
| Persoonlijke NAS en meerdere apparaten | 0 / 5 | Geen |
| Lokale AI en quantum-runtime | 1 / 3 | L02 |
| Dagelijks gebruik en onderhoudbare release | 0 / 5 | Geen |
| **Totaal** | **41 / 100** | **Rubric v1** |

De bewijslinks en voorwaarden van ieder criterium staan in [`progress.json`](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json). Een gedeeltelijk werkende functie kan aanwezig zijn terwijl het bredere criterium nog openstaat.

## Wat de geaccepteerde onderdelen aantonen

**Kern en opslag.** Het register accepteert onder meer zelfstandige UEFI-boot, geheugen- en procesisolatie, capabilities/IPC, procesbeheer en resourcebeheer. Voor opslag zijn native blok-I/O, koud herstel, een domeingebonden catalogus, ruimtehergebruik, documentgeschiedenis en afhandeling van onzekere I/O geregistreerd. Meerdere processorkernen als volledig criterium K06 en back-up/export S09 blijven open.

**Native venstersessie.** [U01-acceptatie](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification/mature-session-20261102/U01-ACCEPTANCE.md) beschrijft twee geïsoleerde apps, invoerfocus, versleepbare vensters en behoud van concept en berekening bij compositorherstel. Dat sluit U02–U06 niet: dagelijkse bediening, volledige Materiaal-taken, toegankelijkheid, instellingen en gebruikersonderzoek hebben eigen eisen.

**Netwerk.** N01 betreft de native pakket- en transportstack met een gecontroleerde synthetische peer. [Het netwerkbewijs](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification/n01-native-service-20261102/README.md) beschrijft de geteste reikwijdte. Dagelijks internet, native geauthenticeerd transport en volledige netwerkrechten staan afzonderlijk open.

**Quantum.** [L02](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/verification/L02-ACCEPTANCE.md) accepteert een lokale softwaresimulator op het eigen OS, met afzonderlijke caller en jobdienst, annulering en resourcegrenzen. Dit bewijst geen fysieke QPU, quantumversnelling of bruikbare lokale systeem-AI; L01 blijft open.

## Open productgrenzen

Native geauthenticeerde persoonlijke opslag, de volledige vertrouwde distributieketen, onafhankelijke beveiligingscontrole en het volledige native privacycontract blijven open. B01 en B03 mogen daarom niet worden samengevat als “het hele OS is bewezen veilig”.

NAS-koppeling, automatische synchronisatie, meerdere apparaten en sleutelbeheer over die apparaten zijn nog geen geaccepteerd productspoor. [De NAS-documentatie](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/services/nas/README.md) onderscheidt hostproeven, Rust-bouwstenen en ontbrekend native uitvoeringsbewijs.

Fysieke hardwareondersteuning, langdurige stabiliteit en een onderhoudbare productrelease hebben afzonderlijke gates. Een geslaagde QEMU-proef op een bepaalde broncommit bewijst die eigenschappen niet. Oudere testresultaten blijven aan hun oorspronkelijke bron en profiel gebonden; deze wikicontrole heeft geen Rust-, QEMU- of hardwaretests opnieuw uitgevoerd.

## De bestaande roadmap volgen

Gebruik de repository als beslissende bron:

1. [PROJECT-STATE.md](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/PROJECT-STATE.md) voor het laatste checkpoint, bronversie, blokkades en hervatstap.
2. [progress.json](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json) en [PROGRESS.md](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/PROGRESS.md) voor criteria, gewichten, bewijs en berekening.
3. [FULL-TEST-RELEASE.md](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/FULL-TEST-RELEASE.md) voor de volledige releaseopdracht en acceptatievoorwaarden.
4. [ROADMAP.md](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/ROADMAP.md) voor de product- en ontwikkelroute.

Deze wiki maakt geen tweede roadmap en kent zelf geen punten toe. Bij een volgende beoordeling worden de bronstand, score en bewijsverwijzingen gezamenlijk bijgewerkt; historische checkpoints blijven herkenbaar als historie.
