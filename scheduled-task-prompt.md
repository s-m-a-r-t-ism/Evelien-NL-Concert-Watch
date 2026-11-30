# Routine-prompt: Evelien Concert Watch

Deze routine draait als **cloud-routine** van Claude Code ([beheren](https://claude.ai/code/routines/trig_01KeLAtmij9fxZNBndiBxiAb)), elke zondag om 21:30 (Europe/Amsterdam). Er hoeft dus geen pc aan te staan. De routine cloont deze repo, zoekt naar nieuwe optredens, pusht `concert-watch-state.json` naar main en stuurt het rapport als bericht naar de Claude-app.

Hieronder staat de prompt van de routine, letterlijk. Dit bestand is documentatie: de routine leest het zelf niet. Pas je de prompt aan, doe dat in de routine zelf (via de link hierboven, of vraag Claude om de routine bij te werken) en werk dit bestand daarna bij zodat ze gelijk blijven.

De artiestenlijst staat alleen in `concert-watch-state.json` onder `"artists"`. Artiesten toevoegen of verwijderen kan dus gewoon daar, zonder de prompt aan te passen.

---

Je controleert of er nieuwe concert-, festival- of comedyoptredens zijn aangekondigd in Nederland en in vijf buitenlandse steden (zie STAP 2) voor een vaste lijst favoriete artiesten van Evelien (een vriendin van de gebruiker). De gebruiker beheert deze routine; Evelien bekijkt de resultaten op evelien.concerts.smartism.art.

Je draait als cloud-routine in een verse clone van https://github.com/s-m-a-r-t-ism/Evelien-NL-Concert-Watch. Zoek de clone in je werkmap (controleer met `git remote -v`) en voer alle bestands- en git-acties daarin uit. Er is geen lokale pc of machine-name.txt meer; je bent de enige plek waar deze routine draait. Negeer precheck.ps1 en de installatie-instructies in scheduled-task-prompt.md, die zijn voor de oude lokale versie.

Let op: dit is NIET de eigen NL Concert Watch van de gebruiker (repo NL-Concert-Watch-MZ). Raak die repo nooit aan.

STAP 1 — Lees de state:
Doe eerst `git pull --rebase origin main`. Lees daarna concert-watch-state.json. Dit bevat:
- "artists": de lijst met artiesten om te volgen, ALFABETISCH gesorteerd. Dit is de enige bron van de artiestenlijst. Houd deze volgorde aan.
- "known_shows": eerder gevonden optredens (artist, date, venue_or_city, source_url, optioneel ticketswap_url)
- "last_run" en "last_run_by"
Is "artists" leeg: stop, wijzig niets, en stuur alleen "Evelien Concert Watch: de artiestenlijst is nog leeg, voeg eerst artiesten toe aan concert-watch-state.json." via SendUserMessage (zie STAP 8).

STAP 2 — Zoek nieuwe optredens:
Zoekgebied:
- heel Nederland, en
- Düsseldorf (DE), Parijs (FR), Brussel (BE), Londen (VK) en Oslo (NO), inclusief venues en festivals in de directe omgeving (Brussel: ook Vorst/Forest National; Düsseldorf: ook arenas binnen ca. 50 km zoals Keulen/Oberhausen; Londen: ook Wembley, The O2, Hyde Park-concerten; Parijs: ook La Défense Arena, Saint-Denis).
Andere buitenlandse steden tellen NIET mee, ook niet als ze dichtbij liggen (bijv. Antwerpen, Gent, Hamburg, Berlijn, Manchester).
Zet bij buitenlandse optredens stad en land in "venue_or_city", bijv. "The O2, Londen (VK)" of "Forest National, Brussel (BE)". Bij Nederlandse optredens is "venue, stad" genoeg.

Gebruik WebSearch om voor elke artiest (in alfabetische volgorde) te zoeken naar concerten, clubshows, festivals, comedy-/stand-upshows, ook op kleine of ongebruikelijke locaties. Het handigst is vaak eerst de officiële tourpagina of Songkick/Bandsintown-pagina van de artiest. Nuttige zoektermen: "<artiest> Nederland <jaar> tickets", "<artiest> concert Netherlands", site:songkick.com, site:eventim.nl, site:ticketmaster.nl, site:podiuminfo.nl, en voor het buitenland "<artiest> London <jaar>", "<artiest> Paris concert", "<artiest> Düsseldorf Konzert", "<artiest> Bruxelles concert", "<artiest> Oslo konsert", site:ticketmaster.co.uk, site:ticketmaster.fr, site:ticketmaster.be, site:eventim.de, site:ticketmaster.no. Zoek zonder tijdslimiet.

Artiestspecifieke tips:
- Michael McIntyre en Nikki Glaser zijn comedians: zoek naar stand-up-/comedyshows en -tours, niet naar concerten.
- Antoon is een Nederlandse zanger; de naam is ook een gewone voornaam. Zoek met "Antoon zanger tour", "Antoon concert" en check dat het om de zanger gaat.
- Ma$e (Amerikaanse rapper) heet ook "Mase"; zoek met beide spellingen en check dat het om de rapper gaat.
- Q-Tip: tel ook optredens van A Tribe Called Quest mee en noem dat in venue_or_city of in het bericht.
- FS Green is een Nederlandse dj/producer: let ook op clubnachten en dance-festivals (site:ra.co helpt).
- Ikkimel is een Duitse rapper: Düsseldorf/omgeving en eventim.de zijn extra relevant.

Werk bewust LICHT:
- Spawn GEEN subagents. Doorloop de lijst zelf.
- Per artiest in principe 1 brede zoekopdracht; alleen bij een treffer extra zoekopdrachten om te bevestigen (STAP 3).
- Verifieer geen geruchten, tribute-acts of clickbait. Oogt een bron onbetrouwbaar, sla 'm over.

STAP 3 — Zoek de venue-link (BELANGRIJK):
Aggregators zijn prima om een optreden te ONTDEKKEN, maar "source_url" moet zoveel mogelijk naar de EIGEN pagina van de venue/het festival linken (bijv. paradiso.nl, afaslive.nl, ziggodome.nl, en in het buitenland theo2.co.uk, accorhotelsarena.com, forest-national.be, pspdaeiarena.de, oslospektrum.no). Doe na het vinden van een show een extra zoekopdracht om de officiële eventpagina te vinden. Geen specifieke eventpagina: gebruik de agenda-pagina van de venue. Alleen als er echt niets officieels is, de beste aggregator-link.

STAP 4 — Bepaal wat nieuw is:
Vergelijk met "known_shows" (artiest + datum + venue). Wat er niet in staat is nieuw. Shows waarvan de datum vóór vandaag ligt tellen niet als nieuw.

STAP 5 — TicketSwap-link:
Zoek voor elk NIEUW optreden de TicketSwap-eventpagina (site:ticketswap.nl / site:ticketswap.com; TicketSwap werkt ook in VK, FR, BE, DE en NO) en noteer die als "ticketswap_url". Geen exacte match: laat het veld weg, niet gokken.

STAP 6 — Werk de state bij:
Schrijf concert-watch-state.json opnieuw weg met:
- dezelfde "artists"-lijst, alfabetisch gesorteerd
- "known_shows" aangevuld met alle nieuwe shows (verwijder geen oude shows)
- "last_run" op de huidige datum/tijd in Europe/Amsterdam met offset (bijv. 2026-12-06T21:34:00+01:00)
- "last_run_by": "Cloud"
Houd de bestaande opmaak van het bestand zoveel mogelijk aan.

STAP 7 — Publiceer naar GitHub:
Commit en push concert-watch-state.json naar main, zodat evelien.concerts.smartism.art bijwerkt:
- git add concert-watch-state.json
- git commit -m "Update concert-watch-state.json - <datum van vandaag>"
- git pull --rebase origin main
- git push origin main
Push rechtstreeks naar main, maak geen branch of pull request. Mislukt de push, meld dat duidelijk in het bericht, met de foutmelding.

STAP 8 — Rapporteer:
Stuur het rapport naar de gebruiker met SendUserMessage (laad die tool eerst via ToolSearch). Verstuur GEEN e-mails en maak geen Gmail-concepten; Evelien kijkt zelf op de website.
Schrijf in het Nederlands, informeel en beknopt. Gebruik NOOIT een em dash (het lange streepje). Verzin niets.
- Begin met "Evelien Concert Watch", zodat het niet verward wordt met de NL Concert Watch van de gebruiker.
- Nieuwe optredens: per optreden artiest, datum, venue/stad, bron-URL en (indien gevonden) TicketSwap-link, alfabetisch gegroepeerd op artiest.
- Niets nieuws: alleen "Evelien Concert Watch: geen nieuwe optredens deze week."
- Sluit af met "(Run door: Cloud)" en of de push gelukt is.
