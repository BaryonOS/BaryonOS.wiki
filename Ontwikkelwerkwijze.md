# Ontwikkelwerkwijze

[Home](Home) · [Bouwen en testen](Bouwen-en-testen)

Nieuw OS gebruikt kleine, herleidbare wijzigingen met expliciete interfaces en brongebonden testbewijs. Deze leesingang is opgesteld op 8 november 2026 vanuit [`6e429de9`](https://github.com/simonvanieperen/nieuw-os/commit/6e429de98b5c692ccceaa12973818eecb1622062). De actuele repository-instructies en contracten blijven leidend. [Projectinstructies][agents]

## Begin bij de actuele werkstand

Leg branch, HEAD en `git status --short` vast voordat je iets wijzigt. Behoud onafgemaakt werk. Lees daarna de README, het bovenste checkpoint in `docs/PROJECT-STATE.md`, het privacycontract en de volledige releaseopdracht. Zoek relevante besluiten, implementatiecontracten en lokale `AGENTS.md`-bestanden bij de betrokken mappen.

| Bron | Functie |
|---|---|
| [AGENTS.md][agents] | Werkwijze, architectuurgrenzen en verantwoordelijkheden |
| [PROJECT-STATE.md][state] | Bronversie, uitgevoerde controles, open werk en hervatstap |
| [FULL-TEST-RELEASE.md][release] | Volledige productopdracht en vereiste acceptatie |
| [PROGRESS.md][progress] | Betekenis en onderhoud van de vaste ontwikkelrubric |
| [TASK-TEMPLATE.md][task] | Afbakening van één uitvoerbare taak |

Oudere onderzoeks- en statusdocumenten blijven historische bronnen. Een oude formulering over ontbrekende functionaliteit moet tegen de huidige code en het nieuwste bewijs worden gecontroleerd.

## Eén taak, één eigenaar

Geef iedere taak een concreet doel, basiscommit, toegestane bestanden, interface-eigenaar, te behouden invariant en positieve én negatieve acceptatiecriteria. Een invariant is een voorwaarde die ook bij fouten geldig moet blijven, bijvoorbeeld dat een app nooit rechten op het opslagdomein van een andere app krijgt.

Werk op een korte branch of afzonderlijke worktree. Verdeel onafhankelijk werk over agents met gescheiden schrijfgebieden. Eén integrator beheert gedeelde interfaces, samenvoeging en het voortgangsregister. Een tweede AI-review is een extra controle, geen onafhankelijke menselijke audit. [Taakcontract][task] · [Samenwerking][workflow]

## Graphify gebruiken

Gebruik uitsluitend de **gehoste Graphify-MCP** voor `simonvanieperen/nieuw-os`. De graaf helpt definities, callers/callees, bestandsafhankelijkheden, impact en gekoppelde tests vinden. Raadpleeg vóór codewijzigingen `recall` met de betrokken paden; leg een duurzaam besluit of gevonden valkuil daarna vast met een zelfstandige `remember`-notitie.

Graphify volgt de geïndexeerde stand van `main`. Controleer indexcommit, dekking en resultaten tegen de echte bestanden van je werkbranch. Een ontbrekende graafrelatie bewijst niet dat er geen afhankelijkheid bestaat. Gebruik tekstzoeken voor letterlijke strings, configuratie en niet-geïndexeerde bestanden. Maak geen lokale Graphify-index. [Graphify-afspraken][agents]

## Van wijziging naar controleerbaar resultaat

1. Lees de bestaande implementatie en beschrijf de verwachte verandering bij normaal gebruik én fouten.
2. Implementeer een afgebakende stap. Behoud isolatie, capabilitycontrole en andere bestaande beveiligingsgrenzen.
3. Draai passende gerichte controles en de vereiste integratie- of native gates op de gecombineerde bron. Een geslaagde compilatie bewijst geen boot; een VM-proef bewijst geen fysiek hardwaregedrag.
4. Leg opdracht, broncommit, configuratie, exitstatus, relevante logs en artifacthashes vast. Benoem niet-uitgevoerde controles en bekende defecten expliciet.
5. Laat de hoofdagent het checkpoint en de bestaande voortgangsbeoordeling onderhouden. Alleen volledig aangetoond criteriumbewijs levert punten op.

Gebruik de [huidige workflowbestanden][ci-live] voor veranderlijke CI-commando's en runnerinstellingen. De [gecontroleerde CI-snapshot][ci] bevat afzonderlijke host- en QEMU-jobs; deze wiki verklaart hun actuele uitvoeringsstatus niet groen. De [teststrategie][strategy] beschrijft de grenzen per bewijslaag.

## Integratie en onderhoud

Nieuwe PR's beginnen als concept. Bewaar kleine commits, controleer inhoudsbehoud en volg bestaande branchregels. CI-wachttijd hoeft onafhankelijk vervolgwerk niet stil te leggen; een binnenkomende fout gaat vóór nieuw werk op dezelfde branch. Releases, infrastructuur en fysieke apparaatwrites hebben afzonderlijke grenzen. [Git-afspraken][agents]

Houd deze wiki als leesingang: koppel uitleg aan de bronbestanden, vermeld de onderzochte versie en werk verouderde samenvattingen bij. Een wikiwijziging levert op zichzelf geen nieuwe OS-acceptatiepunten op en vervangt geen roadmap of bewijsarchief.

[agents]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md
[state]: https://github.com/simonvanieperen/nieuw-os/blob/main/docs/PROJECT-STATE.md
[release]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/FULL-TEST-RELEASE.md
[progress]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/PROGRESS.md
[task]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/TASK-TEMPLATE.md
[workflow]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/CODEX-WORKFLOW.md
[ci-live]: https://github.com/simonvanieperen/nieuw-os/tree/main/.github/workflows
[ci]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/.github/workflows/ci.yml
[strategy]: https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/TEST-STRATEGY.md
