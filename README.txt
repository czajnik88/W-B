COMMANDER 114 WEIGHT & BALANCE — PWA

Obsah:
- index.html: kalkulačka
- manifest.webmanifest: nastavení instalovatelné aplikace
- sw.js: offline cache
- icons/: ikony aplikace

DŮLEŽITÉ:
PWA nelze standardně nainstalovat přímo z HTML souboru otevřeného přes file://.
Pro instalaci na Androidu musí být soubory dostupné přes HTTPS (nebo localhost).
Po nahrání na HTTPS web otevři adresu v Chrome a zvol:
Menu ⋮ → Instalovat aplikaci / Přidat na plochu.

Jednoduché možnosti hostingu: GitHub Pages nebo Netlify. Nahraj celý obsah této složky,
ne samotný ZIP. Po prvním otevření se aplikace uloží do cache a její kalkulačka pak
funguje i offline.

Bezpečnostní upozornění:
Jde o pomocnou kalkulačku, nikoli schválený nástroj pro provoz letadla.
Před letem ověř vstupy a výsledek podle schválené dokumentace konkrétního letadla.
