# Privacy en beveiliging

[← Home](https://github.com/simonvanieperen/nieuw-os/wiki)

**Het ontwerp combineert bruikbare internetfuncties met expliciete bevoegdheden, lokale sleutelcontrole en een vaste beveiligingsbasis.** De onderstaande afspraken zijn producteisen; zij zijn niet allemaal al integraal native gerealiseerd.

Bronstand: 8 november 2026, [`6e429de`](https://github.com/simonvanieperen/nieuw-os/commit/6e429de98b5c692ccceaa12973818eecb1622062). Het bindende [privacycontract, revisie 4](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/LOCAL-PRIVACY-CONTRACT.md) is leidend.

## Waar mogen gegevens staan?

| Opslagplaats | Afspraak |
|---|---|
| Eigen apparaat | Lokale kerntaken blijven zonder netwerk of externe opslag werken. |
| Eigen NAS | Expliciet koppelen en de identiteit controleren; inhoud en gevoelige namen/metadata worden vóór overdracht versleuteld. |
| NAS van vrienden of familie | Dezelfde scheiding tussen inhoudssleutels en opslagbeheer; eigen namespace en toegekende quota. |
| Externe opslagprovider | Optioneel en expliciet gekozen; ontvangt uitsluitend client-side versleutelde, ondoorzichtige objecten en geen Nieuw-OS-inhoudssleutels. |

Een onbereikbare bestemming leidt tot een zichtbare pauze, niet tot een stille verhuizing naar een andere provider. Het ontwerp sluit verplichte leverancierscloud, sleutelbewaring door de provider, stille relay/fallback en externe OS-telemetrie uit. Encryptie verbergt niet automatisch bestandsgroottes, timing of verbindingsmetadata en garandeert geen beschikbaarheid. [Privacycontract, §1–2.4](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/LOCAL-PRIVACY-CONTRACT.md)

## Wie mag wat?

De **gebruiker** houdt de inhoudssleutels en bepaalt de gekoppelde opslag. De **NAS-beheerder** mag uitnodigen, quota instellen, toegang intrekken en kopieën op zijn eigen NAS verwijderen zonder decryptiesleutel of toestemming van de gast. Dat geeft geen leesrecht op inhoud en geen wisrecht op de lokale bestanden van andere apparaten.

Een **transportdienst** krijgt alleen de bevoegdheid om toegestane versleutelde objecten naar de gekoppelde identiteit te vervoeren. De zichtbare naam, een IP-adres of hetzelfde wifi-netwerk is geen bewijs van identiteit. Bestaande toestemming geldt voor de gekoppelde identiteit en afgesproken reikwijdte; een nieuwe identiteit of ruimer recht vereist een nieuwe beslissing. [Privacycontract, §2](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/LOCAL-PRIVACY-CONTRACT.md)

## Apps, AI en de Security Floor

Installatie van een app verleent geen algemene toegang tot documenten, NAS, netwerk, camera, microfoon of systeembeheer. Een *capability* is een begrensd gebruiksrecht voor een bepaalde handeling of bron. Rechten moeten daadwerkelijk aan de gecontroleerde grens worden afgedwongen.

De **Security Floor** is de vaste beveiligingsbasis: proces- en kernelisolatie, geheugenbescherming, capability-afdwinging, sleutelisolatie, pakket-/update-authenticiteit en bescherming van niet-gedeelde gegevens. Een gebruiker kan gegevensdeling verruimen of aanvullende privacyuitleg uitschakelen; dat schakelt deze basis niet uit.

Ingebouwde **systeem-AI** moet lokaal op het eigen apparaat draaien, zonder direct of gedelegeerd netwerkrecht. Modellen en updates krijgen afzonderlijke downloadpaden. Een ontbrekend model of onvoldoende middelen leidt tot een lokale beperking, niet tot cloudinferentie. Dit is een ontwerpvereiste; de volledige lokale AI-productfunctie staat nog open. [Privacycontract, §3–4](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/LOCAL-PRIVACY-CONTRACT.md) · [Actueel criteriumregister](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/docs/progress.json)

## Grenzen van bescherming en bewijs

Een app die zowel een document mag lezen als een externe server mag benaderen, kan dat document mogelijk versturen. Intrekking stopt toekomstige gecontroleerde operaties en haalt eerder toegestane externe kopieën niet terug. Een handtekening bewijst herkomst onder een sleutel, niet de betrouwbaarheid van de app.

Het project onderscheidt native componentbewijs van hostproeven voor NAS-opslag en hybride TLS. Een geslaagde loopbackproef bewijst geen complete native NAS-dienst of veilig internetproduct. Ook postkwantum-sleuteluitwisseling, postkwantumauthenticatie, fysieke quantumuitvoering en een lokale quantumsimulator zijn afzonderlijke zaken. Gebruik de [projectstatus](https://github.com/simonvanieperen/nieuw-os/wiki/Projectstatus-en-roadmap) en exacte bewijsbundels voor implementatiestatus.

Claims zoals ‘onkraakbaar’, ‘volledig formeel bewezen’, ‘quantumproof’ of ‘werkt op elk apparaat’ zijn geen vastgestelde projecteigenschappen. [Projectafspraken](https://github.com/simonvanieperen/nieuw-os/blob/6e429de98b5c692ccceaa12973818eecb1622062/AGENTS.md)
