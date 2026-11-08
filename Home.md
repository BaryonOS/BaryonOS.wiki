# Nieuw OS

**Nieuw OS is een zelfstandig besturingssysteem in ontwikkeling, met een eigen kernel, herkenbare desktop en expliciete toegangsrechten voor apps en diensten.** Deze wiki biedt een Nederlandse ingang naar de broncode, ontwerpafspraken en controleerbare testresultaten.

**Documentatiestand:** 8 november 2026, gebaseerd op [`main` op commit `6e429de`](https://github.com/simonvanieperen/nieuw-os/commit/6e429de98b5c692ccceaa12973818eecb1622062). De bestanden in de repository blijven leidend. Deze wiki is geen automatisch bijgewerkte kopie.

## Waar begin je?

| Je wilt… | Lees… |
|---|---|
| Weten wat het project al kan en wat nog openstaat | [Projectstatus en roadmap](https://github.com/simonvanieperen/nieuw-os/wiki/Projectstatus-en-roadmap) |
| De kernel, diensten en belangrijkste codemappen begrijpen | [Architectuur en codekaart](https://github.com/simonvanieperen/nieuw-os/wiki/Architectuur-en-codekaart) |
| Zelf bouwen of een bestaande proef reproduceren | [Bouwen en testen](https://github.com/simonvanieperen/nieuw-os/wiki/Bouwen-en-testen) |
| De afspraken over data, AI, NAS en beveiliging begrijpen | [Privacy en beveiliging](https://github.com/simonvanieperen/nieuw-os/wiki/Privacy-en-beveiliging) |
| Een wijziging voorbereiden en controleerbaar opleveren | [Ontwikkelwerkwijze](https://github.com/simonvanieperen/nieuw-os/wiki/Ontwikkelwerkwijze) |
| Bronnen controleren of deze wiki bijwerken | [Bronnen en wikibeheer](https://github.com/simonvanieperen/nieuw-os/wiki/Bronnen-en-wikibeheer) |

## Het productdoel

Het project bouwt een eigen OS op eigen code. Windows, macOS, Linux, BSD en seL4 leveren geen basiskernel. De eerste ontwikkelomgeving is **x86_64 met UEFI in QEMU**. Rust met `no_std` vormt de kern; afzonderlijke processen en begrensde bevoegdheden scheiden onderdelen. Ontwikkeltools en gecontroleerde bibliotheken zijn wel toegestaan. [Projectafspraken](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md)

De bediening moet vertrouwd zijn: instellen, aanmelden, een bureaublad, taakbalk, zoeken, vensters en sneltoetsen. **Materiaal** is het gegevens- en rechtenmodel achter documenten en gereedschappen. Een eigen huisstijl en herkenbare bediening gaan samen; een bestaande desktopomgeving opnieuw aankleden voldoet niet aan de projectopdracht. [Productrichting](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md)

Persoonlijke opslag is lokaal of, na expliciete keuze, versleuteld op een gekoppelde NAS of bij een externe opslagprovider. Ingebouwde systeem-AI moet uitsluitend op het eigen apparaat werken. De [privacyafspraken](https://github.com/simonvanieperen/nieuw-os/wiki/Privacy-en-beveiliging) beschrijven het gewenste gedrag en de grenzen van het huidige bewijs.

## Stand van het project

Het geraadpleegde criteriumregister staat op **41 van 100 gewogen acceptatiepunten**. Dit is een planningsmeter van afzonderlijk aanvaarde functies. Het betekent niet dat 41% van de ontwikkeltijd voorbij is of dat het OS voor 41% veilig is. De volledige dagelijkse gebruiks- en releaseacceptatie is nog open. [Register](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json) · [Releaseopdracht](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/FULL-TEST-RELEASE.md)

Lees resultaten steeds samen met hun broncommit, testprofiel en beperkingen. Een hosttest, een native QEMU-proef, een fysieke hardwaretest en een menselijke audit bewijzen verschillende zaken. Het toevoegen van deze wiki voert geen nieuwe OS-tests uit en verandert de acceptatiepunten niet.

## Rechtstreeks naar de repository

[Broncode](https://github.com/simonvanieperen/nieuw-os) · [Actuele projectstatus](https://github.com/simonvanieperen/nieuw-os/blob/main/docs/PROJECT-STATE.md) · [Issues](https://github.com/simonvanieperen/nieuw-os/issues) · [Pull requests](https://github.com/simonvanieperen/nieuw-os/pulls) · [GitHub Actions](https://github.com/simonvanieperen/nieuw-os/actions)
