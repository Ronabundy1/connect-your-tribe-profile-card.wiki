# Analyse en Ontwerp van Visitekaartje met WHOIS FDND API

## Aanpak WHOIS API

1. Ga naar de WHOIS FDND API: [https://whois.fdnd.nl](https://whois.fdnd.nl).
2. Zoek jouw *id* op in de person lijst: [https://whois.fdnd.nl/docs/person](https://whois.fdnd.nl/docs/person).
3. Gebruik jouw *id* in het admin formulier en vul de ontbrekende gegevens in: [https://whois.fdnd.nl/admin](https://whois.fdnd.nl/admin). In het ‘bio’ veld kan je ook HTML elementen gebruiken.
4. Ga naar de GET person pagina om jouw gegevens in JSON te bekijken: [https://whois.fdnd.nl/docs/person](https://whois.fdnd.nl/docs/person).

## Aanpak Analyse

1. Lees de rest van deze uitleg door en stel vast welke stappen je gaat nemen om jouw kaartje te herontwerpen.

## Ontwerpen

1. Maak een schets voor jouw visitekaartje nieuwe stijl, denk aan alle lessen uit *Semester 1: The Static Web*.
2. Maak een *breakdown* met goede HTML tags en wat hints over CSS en eventueel JS voor interactie.
3. Geef met een afwijkende kleur aan welke gegevens uit whois.fdnd.nl komen.

## Bouwen

### Aanpak bouwfase

1. Maak de nieuwe HTML versie van jouw visitekaartje door de `.ejs` bestanden in `/views/` en misschien`/views/partials` aan te passen. Zet de verwijzing naar CSS even uit en check door je server te starten met `npm start` even of je wijzigingen goed doorgevoerd zijn.
2. Maak de nieuwe CSS versie van jouw visitekaartje door de `.css` bestanden aan te passen en check even of je wijzigingen goed doorgevoerd zijn.
3. Pas op basis van de uitleg in het college, met behulp van de `Fetch API` de aanroep naar `whois.fdnd.nl` in `server.js` aan, en check of er geen foutmeldingen ontstaan.
4. Voer stapje voor stapje de gegevens uit de REST API door in jouw visitekaartje, check na elke stap of alles nog werkt.
5. Blijf stapje voor stapje werken, stel vragen aan klasgenoten, op discord of aan een docent als je er niet uit komt.

### Materiaal bouwfase

- [Using the Fetch API @ MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [Documentatie voor res.render() @ expressjs.com](https://expressjs.com/en/4x/api.html#res.render)
- [Embedded JavaScript templating @ ejs.co](https://ejs.co/)

## Integreren

### Aanpak integreerfase

1. Check nog een laatste keer of alles lokaal werkt door je server op te starten.
2. *Commit* en *Push* jouw project naar GitHub
3. Meld je met behulp van GitHub aan bij [cyclic.sh](https://www.cyclic.sh/)
4. Klik op [Deploy](https://app.cyclic.sh/#/deploy) en selecteer het tabblad *Link Your Own* om jouw project te publiceren.
5. Zoek de juiste repository, *connect-your-tribe-profile-card* als je niets hernoemd hebt. Cyclic importeert jouw code en voert `npm start` uit.
6. Er wordt een unieke naam voor jouw project gegenereerd, de naam van het voorbeeld is `https://wandering-hare-overshirt.cyclic.app/`.
7. Open je visitekaartje in je browser, check of alles werkt en voer daarna deze url in bij jouw repository op GitHub. Op deze manier kan je snel naar jouw visitekaartje navigeren.
8. (Optioneel) De naam die cyclic genereert is best awkward. Je kunt een eigen domeinnaam koppelen maar dit kost je € 7,50 per jaar (€ 0,99 eerste jaar). Als je uitleg wilt volg je het *Nerd* klasje aankomende weken waarin we dat gaan doen.

### Materiaal integratiefase

- [Cyclic Hosting](https://www.cyclic.sh/)


## Testen

### Aanpak testfase

1. Laat jouw visitekaartje testen door een paar klasgenoten.
2. Maak aantekeningen van de test, wat valt ze op?
3. Schiet issues in voor je testbevindingen.
4. Ben je tevreden met het resultaat? Zo niet herhaal dan bovenstaande stappen.

### (Optioneel) A11Y test

1. Test jouw visitekaartje in de [w3c validator](https://validator.w3.org/).
2. Voer een lighthouse accessibility test uit, vergeet niet de handmatige tests!
3. Documenteer je bevindingen in je wiki.
4. Schiet eventuele aandachtspunten in als issue.

## Criteria

Deze opdracht is done als:
- [ ] Je hebt je visitekaartje gemaakt met Node
- [ ] Je kaartje gebruikt gegevens uit de REST API op whois.fdnd.nl
- [ ] Je kaartje is gepubliceerd via cyclic.sh
- [ ] Het eindresultaat en iteratieve werkwijze is gedocumenteerd in de Wiki
