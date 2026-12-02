# Fluxline

Gioco di conquista territorio in stile neon, scritto in HTML5 + JavaScript e pensato per il telefono.

## Come provarlo

Apri `index.html` nel browser. Sul telefono: swipe per muovere il puntino, tocco per fermarlo.
Sul computer: frecce della tastiera, spazio per fermarsi.

## Piano

1. **Basi e primo movimento**: canvas, game loop, swipe. *(fatto)*
2. **Meccanica di base**: tracciare linee, conquistare aree, nemici, vite. *(fatto)*
3. **Stile neon**: bagliori, particelle, suoni, menu. *(fatto)*
4. **Power-up, livelli e pubblicazione** su itch.io. *(livelli, punteggio e power-up fatti; manca la pubblicazione)*

## Come si gioca

- 5 livelli con forme diverse; dal 2 in poi più scintille, nemici più veloci e obiettivo più alto.
- Punti: 10 per cella conquistata, ×2 se l'area presa in un colpo supera il 10% del campo, ×3 oltre il 20%.
  A fine livello: 500 punti per ogni punto percentuale oltre l'obiettivo e 1000 per ogni vita rimasta.
- Power-up (rombi verdi): si prendono racchiudendoli in un'area. **G** gelo (nemici fermi 4 s), **T** turbo (disegni più veloce per 6 s), **S** scudo (assorbe un colpo).
- Sul bordo il giocatore segue gli angoli da solo; si ferma solo agli incroci.
- Il record resta salvato nel browser.

## Pubblicare su itch.io

1. Crea un account su itch.io e scegli "Upload new project".
2. Tipo di progetto: **HTML**. Carica uno zip che contiene `index.html` e spunta "This file will be played in the browser".
3. In "Embed options" attiva "Mobile friendly" e il pulsante a schermo intero.
