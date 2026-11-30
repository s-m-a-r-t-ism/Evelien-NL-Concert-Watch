# Evelien's NL Concert Watch

Wekelijkse routine die controleert of Evelien's favoriete artiesten (muzikanten en comedians) optreden in Nederland, of in Düsseldorf, Parijs, Brussel, Londen of Oslo. De resultaten staan op [evelien.concerts.smartism.art](https://evelien.concerts.smartism.art).

Gebaseerd op [NL-Concert-Watch-MZ](https://github.com/s-m-a-r-t-ism/NL-Concert-Watch-MZ), maar volledig los daarvan: eigen repo, eigen artiestenlijst, eigen routine.

## Bestanden

- `concert-watch-state.json`: de gevolgde artiestenlijst, alle al gemelde optredens (`known_shows`) en het tijdstip van de laatste run. Wordt elke week bijgewerkt door de routine.
- `index.html`: de website, leest `concert-watch-state.json` in.
- `scheduled-task-prompt.md`: de prompt van de routine, ter documentatie.
- `CNAME`: custom domain voor GitHub Pages.

## Routine

De check draait als cloud-routine van Claude Code, elke zondag om 21:30 (Europe/Amsterdam), een half uur na de eigen NL Concert Watch. Er hoeft geen pc aan te staan. Beheren: [claude.ai/code/routines](https://claude.ai/code/routines/trig_01KeLAtmij9fxZNBndiBxiAb).

Artiesten toevoegen of verwijderen: pas `"artists"` aan in `concert-watch-state.json` (alfabetisch houden).

## Rapportage

De routine stuurt alleen een bericht naar de Claude-app (geen e-mail/Gmail-concepten) met nieuwe optredens sinds de vorige run, of een kort berichtje als er niets nieuws is. Evelien ziet alles op de website.
