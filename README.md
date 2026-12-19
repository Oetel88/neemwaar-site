# neemwaar.app

Statische website voor de app Neemwaar: homepage en privacyverklaring. Gehost via GitHub Pages
(branch `main`, map `/`), domein in `CNAME`. Geen build-stap, geen cookies, geen statistieken.

Houd de privacyverklaring (`privacy.html`) gelijk met wat de app doet; Google controleert hem voor de
Drive-koppeling.

## app-config.json

Regels die de app ophaalt (hoogstens elke 6 uur, zonder gebruikersdata). Zonder dit bestand of bij een fout is
alles gratis en is er geen verplichte update. Velden:

- `minBuild`: Play-versiecode waaronder de app alleen nog een updatescherm toont.
- `paidMode`: `true` zet betalen aan.
- `earlyUserCutoff`: `"JJJJ-MM-DD"`; wie de app op of vóór deze datum voor het eerst gebruikte, blijft gratis.
- `trialDays`: gratis dagen vanaf het eerste gebruik, als `paidMode` aan staat.
- `freeUntil`: `"JJJJ-MM-DD"`; tot en met deze datum is het voor iedereen gratis.
