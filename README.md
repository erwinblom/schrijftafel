# Schrijftafel

**Een lokale werkplek om in Markdown te schrijven en je teksten te beheren.**

![Schrijftafel met voorbeeldtekst](Onderdelen/screenshot.png)

**[Download de Schrijftafel](https://github.com/erwinblom/schrijftafel/releases/download/v1.4.1/schrijftafel.zip)** — pak de ZIP volledig uit en open `▶ Begin hier.html` in Chrome of Edge.

Gratis · Geen account · Geen installatie · Je documenten blijven op je computer

> **Klaar voor gebruik, en te personaliseren.** Het werkt zoals het is. Wil je het naar je eigen hand zetten, dan kan dat ook. [Spring naar: maak het van jezelf](#maak-het-van-jezelf).

Een lokale Markdown-werkplek met opgemaakte editor, bestandsbeheer en Focus. Rood, zwart en wit. Je documenten blijven op je eigen computer. Geen account, AI, API-sleutel, server of installatie.

## Beginnen

1. Pak de volledige ZIP uit op een vaste plek op je computer.
2. Open **▶ Begin hier.html in Google Chrome of Microsoft Edge** op je computer (rechtermuisknop → Open met).
3. Kies **+ Project toevoegen**, selecteer een werkmap en geef toestemming. Je nieuwe project wordt meteen geselecteerd. Herhaal dit om meer projecten toe te voegen.
4. Open links een Markdown-bestand en kies **Bewerken**.

Houd de HTML, scripts, stijlbestanden en de map `vendor` bij elkaar. Je hoeft niets te installeren of te starten. De projectkeuze volgt de geopende mappen en hun directe submappen. De zijbalk toont je eigen mapnamen, zonder voorgeschreven werkwijze.

**Begin met [lees-dit-eerst.txt](lees-dit-eerst.txt).** Dit is de zelfstandige offline versie, zonder AI-schrijfpartner.

## Meegeleverde demo

De map **Schrijftafel** in deze download bevat drie bruikbare voorbeeldprojecten:

- **Mijn notities** — je week voorbereiden en ideeën verzamelen.
- **Een project plannen** — een doel uitwerken, acties afvinken en besluiten bijhouden.
- **Leren en bewaren** — een leervraag onderzoeken en bronnen en ontdekkingen bewaren.

Klik op **+ Project toevoegen** en kies deze meegeleverde map **Schrijftafel**. De drie submappen verschijnen vanzelf in de projectkeuze. **Schrijftafel — alles** toont het geheel. Begin met **00 - Begin hier.md**. Alle inhoud is oefenmateriaal dat je mag aanpassen.

## Wat kun je ermee

### Schrijven

- Kies **Markdown** om de brontekst te plakken of bewerken; **Visueel** toont weer de opgemaakte editor. Bewaren doe je met **Opslaan**.

- Bewerk de opgemaakte tekst: vet, cursief, doorhalen en koppen H1–H3.
- Voeg opsommingen, genummerde lijsten, afvinkbare taken, citaten, code en horizontale lijnen toe.
- Voeg gewone links, links naar documenten, afbeeldingen en YouTube-links in.
- **Opslaan** bewaart Markdown en keert terug naar de leesweergave. Zonder wijzigingen is de knop grijs.
- **Annuleren** vraagt bevestiging als je niet-opgeslagen wijzigingen weggooit.
- Extra documentgegevens bovenaan een bestand blijven behouden bij opslaan en worden niet in de Schrijftafel getoond.
- Documentlinks zijn aanklikbaar; terugverwijzingen staan onderaan het document.

**Sneltoetsen:** ⌘/Ctrl+B vet, ⌘/Ctrl+I cursief, ⌘/Ctrl+S opslaan, ⌘/Ctrl+E bewerken, ⌘/Ctrl+K zoeken. Escape sluit zoeken of annuleert bewerken.

### Meer, Focus en mappen

- **Meer** is beschikbaar tijdens lezen én bewerken: naam wijzigen, verplaatsen naar een eigen map, definitief verwijderen na bevestiging. Verwijderen gaat niet via de prullenmand.
- **Focus:** verbergt de zijpanelen bij lezen én schrijven. Met Focus sluiten kom je terug.
- **Inhoud tonen:** aanklikbare inhoudsopgave bij documenten met meerdere koppen.
- **Nieuw:** bestand of map maken in een zelfgekozen doelmap.
- **Mappen:** meerdere mappen openen, vernieuwen, loskoppelen of de Schrijftafel leegmaken. Loskoppelen en leegmaken verwijderen je documenten niet.
- Zoek op bestandsnaam en inhoud, wissel lichte/donkere weergave en versleep de rand van de zijbalk.
- Projectkeuze, uitgeklapte mappen, laatst geopend document en gekoppelde mappen worden lokaal onthouden waar de browser dit toestaat. Opnieuw toestemming geven kan nodig zijn. Bewaar de uitgepakte app op een vaste plek.
- Verborgen mappen en `node_modules` worden overgeslagen. Een `.ignore` in de geopende hoofdmap kan extra bestanden en mappen uitsluiten.

### Startmap per project

Bij **Nieuw** wordt Inbox voorgesteld binnen het geselecteerde project. De map wordt pas bij het eerste document aangemaakt en blijft daarna ook leeg zichtbaar. Kies onder **Nieuw item in** een andere bestaande map voor een eenmalige bestemming, of vink **Onthoud deze bestemming** aan om die keuze voor dit project te bewaren. De voorkeur blijft lokaal in deze browser. Bij **Alle bestanden** kies je zelf een bestemming.

### Vorige versie herstellen

Bij opslaan van wijzigingen bewaart Schrijftafel eerst de vorige tekst in `.werkbank-herstel` naast het document. Kies **Meer → Vorige versie herstellen**, bekijk de kopie en kies **Deze versie terugzetten**. Ook bij terugzetten blijft de vervangen versie bewaard. Bij een mislukte herstelkopie wordt het origineel niet overschreven.

Kopieën blijven lokaal en worden niet automatisch opgeruimd. Na hernoemen of verplaatsen blijven eerdere kopieën op hun oorspronkelijke plek; ze verschijnen niet onder de nieuwe naam. Dit is versieherstel, geen prullenbak voor verwijderde bestanden.

Bij de eerste opening toont Schrijftafel automatisch `00 - Begin hier.md` (of `Begin hier.md`) in de hoofdmap, als dat bestand bestaat. Daarna wordt het laatst geopende document hervat.

De meegeleverde Begin hier-uitleg verschijnt al bij het openen van `▶ Begin hier.html`, zonder maptoestemming. Na het koppelen van een werkmap hervat Schrijftafel je document. Bij wijzigingen aan de meegeleverde uitleg werkt `node Onderdelen/scripts/embed-introduction.cjs` de ingebouwde versie bij.

De ZIP bevat vier ingangen: **lees-dit-eerst.txt**, **▶ Begin hier.html**, **Schrijftafel** en **Onderdelen**. Laat deze bij elkaar staan. Ondersteunende bestanden, waaronder AGENTS.md, zitten in Onderdelen/Documentatie. De sortering in Finder of Verkenner blijft afhankelijk van je instellingen.

## Maak het van jezelf

Joost Plattel maakte de oorspronkelijke Markdown Browser. Ik bedacht wat ik voor mijn eigen schrijfwerk nog miste en werkte de aanvullingen met AI uit. Nu mag jij verder: andere knoppen, een eigen werkwijze of iets wat ik nog niet heb bedacht. Met of zonder AI als bouwmaatje. Begin met een kopie en één kleine aanpassing; controleer daarna openen, bewaren en heropenen. De oorspronkelijke credits en licenties blijven staan.

**Zonder AI:** open `Onderdelen/style.css` in een teksteditor. Bovenaan staan de kleuren van de donkere en de lichte weergave. Verander een waarde, bewaar en herlaad de pagina. Er is geen bouwstap: wat je opslaat, werkt meteen.

**Met AI als bouwmaatje:**

1. Maak een kopie van de hele uitgepakte map. Houd je werkende versie apart.
2. Open de kopie in een AI-werkomgeving zoals Codex of Claude Code. Of geef een chat de complete map.
3. Vraag één verandering. Controleer daarna openen, bewaren en heropenen met de meegeleverde demo.

Kopieer deze opdracht:

> Dit is Schrijftafel. Ik ben geen programmeur. Lees eerst AGENTS.md en de README. Ik gebruik [Mac/Windows/Linux]. Mijn wens: [één verandering]. Werk in een kopie, behoud wat volgens AGENTS.md heel moet blijven en vertel wat je werkelijk hebt getest. Geef het complete aangepaste project terug als je mijn map niet kunt bewerken. Publiceer of verstuur niets.

In de download staat `AGENTS.md` in `Onderdelen/Documentatie`.

**Ideeën, van makkelijk naar ambitieus:**

1. Een andere accentkleur of een ander lettertype voor je tekst.
2. Je eigen naam in de kop.
3. Een woordenteller of leestijd bij je document.
4. Een eigen knop in de opmaakbalk, bijvoorbeeld voor een vaste alinea.
5. Sjablonen voor nieuwe documenten, zoals een weekplanning of verslag.
6. Een exportknop naar Word of PDF.

## Waar blijft mijn werk

Je documenten staan als gewone Markdown-bestanden in de map die je zelf kiest. Lees [PRIVACY.md](PRIVACY.md) voor lokale opslag en externe media.

### Offline en media

Editor, zoeken, mapbeheer en lokale afbeeldingen werken zonder internet. Een ingevoegde afbeelding vanaf je computer (maximaal 2 MB) wordt in de Markdown-tekst opgenomen en reist met het bestand mee.

Afbeeldingen via een webadres vragen internet en worden bij weergave van de tekst geladen. Een YouTube-link blijft een gewone link in Markdown; de speler maakt pas verbinding na klikken op **YouTube-video afspelen**. Zonder internet blijft de rest van de Schrijftafel bruikbaar. Geen analytics of automatische AI-aanroepen.

## Grenzen

- Chrome en Edge op desktop zijn de doelbrowsers. Firefox, Safari en mobiel ondersteunen deze mapbediening niet volledig.
- Geopende hoofdmappen moeten verschillende namen hebben. Kies anders een gezamenlijke bovenliggende map.
- Interne links verwijzen naar documentpaden. Hernoemen of verplaatsen past bestaande verwijzingen niet automatisch aan.
- Relatieve afbeeldingspaden in al bestaande documenten worden niet via de gekozen map opgelost. Gebruik Afbeelding toevoegen om een lokale afbeelding mee te bewaren.
- Bij opslaan wordt gecontroleerd of de brontekst elders veranderd is. Bij verschil blijft je bewerking in de editor staan en wordt het bestand niet overschreven. Dit is geen editor voor gelijktijdige samenwerking.
- Hernoemen/verplaatsen kopieert eerst, controleert de inhoud en het origineel, en verwijdert daarna de bron. Bij een fout kunnen beide bestanden blijven staan.
- Opgemaakt bewerken kan de Markdown-notatie normaliseren (bijvoorbeeld lijsttekens en witruimte). Maak voor eerste gebruik een proefmap of back-up, zeker bij documenten met bijzondere HTML.
- Grote mappen kosten meer tijd om te doorzoeken.

## Waarom ik dit deel

Ik ben geen programmeur en geen designer. Met AI maak ik tools en skills die ik zelf nodig heb. Ik deel ze om te laten zien wat er nu mogelijk is, je enthousiast te maken en je op gang te helpen. Gebruik dit als vertrekpunt: bouw erop voort en maak het passend bij jouw werk, smaak en wensen.

## Licentie en credits

### Gebouwd op het werk van Joost Plattel

Schrijftafel bouwt voort op de **Markdown Browser van [Joost Plattel](https://github.com/jplattel)**. Zijn browser vormt de oorspronkelijke basis; Erwin Blom heeft die met AI verder ontwikkeld tot deze Nederlandstalige Schrijftafel met projectkeuze, bestandsbeheer en visueel en Markdown-bewerken.

Het auteursrecht op het oorspronkelijke werk blijft bij Joost Plattel. Het auteursrecht op de beschermde toevoegingen en wijzigingen ligt bij Erwin Blom en eventuele andere bijdragers. Daarom vermeldt de licentie beide namen. De software wordt verspreid onder de [MIT-licentie](LICENSE).

- [Joost Plattel op GitHub](https://github.com/jplattel)
- [De oorspronkelijke Markdown Browser (HTML-bestand)](https://files.jplattel.nl/2026/03/X0dnV6.html)
- [Joosts toelichting: A file is the app](https://jplattel.nl/post/2026-03-10-a-file-is-the-app/)
- [Herkomst, toestemming en licenties](HERKOMST.md)

Dank aan Joost voor de basis en zijn toestemming om deze doorontwikkeling te delen.

Schrijftafel heette eerder Markdown Werkbank. De nieuwe naam maakt duidelijk waar deze zelfstandige tool voor bedoeld is: schrijven en je teksten beheren.

### Ontwikkeling en distributie

Geen buildstap. Alle benodigde bibliotheken zitten in `vendor`, met hun licenties. De licenties per onderdeel staan in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). De applicatie is beschikbaar onder de [MIT-licentie](LICENSE), met toestemming en naamsvermelding van oorspronkelijke maker Joost Plattel. Zie [HERKOMST.md](HERKOMST.md). Publiceren op GitHub is niet nodig om lokaal te werken.

De browserproef staat in `tests/smoke.cjs`. Met Node, Playwright en Chrome beschikbaar: `node tests/smoke.cjs`. Dit zijn alleen ontwikkelgereedschappen, geen gebruiksvereisten. De proef opent de app via `file://` en gebruikt gesimuleerde maphandles. De echte browserdialoog voor maptoestemming moet bij eerste gebruik apart worden gecontroleerd.
