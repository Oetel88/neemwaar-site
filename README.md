# neemwaar.app

Statische website voor de app Neemwaar: homepage en privacyverklaring. Gehost via GitHub Pages
(branch `main`, map `/`), domein in `CNAME`. Geen build-stap, geen cookies, geen statistieken.

Na een wijziging in `style.css` het `?v=`-nummer in beide HTML-bestanden ophogen, anders tonen browsers
nog tot 10 minuten de oude opmaak bij de nieuwe pagina.

Houd de privacyverklaring (`privacy.html`) gelijk met wat de app doet; Google controleert hem voor de
Drive-koppeling.

## Schermafbeeldingen

`img/` bevat schermen uit de app met verzonnen voorbeeldgegevens (geen echte opdrachtgevers of patiënten).
Ze komen uit `test/site_screenshots/` in de app-repo:

```sh
SITE_SHOTS=/tmp/shots flutter test test/site_screenshots/site_screenshots_test.dart
```

Daarna verkleinen naar 720 px breed als WebP; de factuur-PDF (`factuur.pdf`) als afbeelding via `pdftoppm`.

## app-config.json

Regels die de app ophaalt (hoogstens elke 6 uur, zonder gebruikersdata). Zonder dit bestand of bij een fout is
alles gratis en is er geen verplichte update. Velden:

- `minBuild`: Play-versiecode waaronder de app alleen nog een updatescherm toont.
- `paidMode`: `true` zet betalen aan.
- `earlyUserCutoff`: `"JJJJ-MM-DD"`; wie de app op of vóór deze datum voor het eerst gebruikte, blijft gratis.
- `trialDays`: gratis dagen vanaf het eerste gebruik, als `paidMode` aan staat.
- `freeUntil`: `"JJJJ-MM-DD"`; tot en met deze datum is het voor iedereen gratis.
