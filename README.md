# Er Gatto de Roma

Un gioco per browser in stile acquerello: Ottavio, gatto soriano di Largo Argentina, gira per la Roma antica. Strade e monumenti sono nelle loro posizioni reali, in scala 1:1.

**Capitolo I — Colosseo e Fori Imperiali**

## Come si gioca

- **Tocca** un punto della mappa e Ottavio ci va da solo, girando intorno agli ostacoli.
- **Tieni premuto e trascina** per guidarlo come con un joystick.
- **Tocca un tetto** per salirci; dai tetti si salta su quelli vicini.
- Il **bottone rosso** salta, ruba o sfida, a seconda di cosa c'è intorno.
- Da tastiera: WASD o frecce per camminare, Spazio per l'azione, Z per lo zoom, N per l'ora del giorno.

## Missioni

- Riportare i sei micetti sperduti alla Sora Ninetta, la gattara in fondo alla Cordonata.
- Scroccare bocconi ai turisti: fusa per farseli regalare, oppure rubarli (occhio ai vigili e ai cani).
- Scacciare i gabbiani che rubano i bocconi.
- Battere Er Gladiatore nella corsa dal Colosseo al Circo Massimo.
- Scoprire i 18 luoghi di Roma antica.

I bocconi si spendono nella **Bottega de Ottavio** (si apre toccando i bocconi in alto): poteri e accessori.

## Tecnica

Un solo file `index.html`, senza dipendenze né build: Canvas 2D con mappa a tile e sprite in cache, A* per i percorsi, audio sintetizzato con Web Audio. I progressi restano salvati nel `localStorage` del browser.

Per giocare in locale basta aprire `index.html` nel browser.
