# Neon Capture

Gioco di conquista territorio in stile neon, scritto in HTML5 + JavaScript e pensato per il telefono.
Nome provvisorio.

## Come provarlo

Apri `index.html` nel browser. Sul telefono: swipe per muovere il puntino, tocco per fermarlo.
Sul computer: frecce della tastiera, spazio per fermarsi.

## Piano

1. **Basi e primo movimento**: canvas, game loop, swipe. *(fatto)*
2. **Meccanica di base**: tracciare linee, conquistare aree, nemici, vite. *(fatto)*
3. **Stile neon**: bagliori, particelle, suoni, menu. *(fatto)*
4. **Power-up, livelli e pubblicazione** su itch.io.

## Idee per il passo 4

- **Campo con contorno irregolare nei livelli alti** (idea di Paolo): più svolte lungo la cornice.
  - Le celle fuori dalla forma vanno marcate come muro: il flood fill funziona già così.
  - La percentuale va calcolata sulle celle giocabili reali, non sul rettangolo.
  - Sul bordo il giocatore deve seguire gli angoli da solo, altrimenti ogni svolta richiede uno swipe in più.
- Difficoltà crescente: più scintille, nemico più veloce, obiettivo più alto.
- Punteggio che premia le aree grandi conquistate in un colpo solo.
- Power-up.
