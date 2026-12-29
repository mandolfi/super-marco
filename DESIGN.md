# Super Marco — design deciso insieme

Stato al 2026-12-29: design approvato da Marco (personaggi, cattivi, sfondi, mappe, power-up, peculiarità, audio 16-bit, IT predefinita/EN/DE, difficoltà Family/Mario vero, storia e finale). Marco ha dato il via allo sviluppo il 2026-12-29 alle 17:57 CET; build web `super-marco-2` completata e consegnata lo stesso giorno (verifiche builder: titolo→storia→mappa→livello 1, menu/lingua/pausa, bot 9/10 livelli Family, Olympiapark verificato geometricamente; installa/fullscreen da provare sul telefono di Marco, offline completo dipende dall'hosting statico).

## Concept
- Platform stile Super Mario, personaggi e asset originali.
- Protagonista Super Marco, stilizzato adulto e somigliante a Marco: capelli castani corti, barbetta rossiccia, sorrisone, felpa rossa, jeans, sneakers, zainetto teal, cappellino blu con M.
- Principessa Linda (moglie di Marco), attiva: lascia indizi, chiavi e aiuta nel boss finale. Capelli rossicci, occhiali, coronina, abito teal/crema.
- Aiutanti: Leon (11 anni, felpa gialla, bandierina checkpoint, trampolini/indizi/scorciatoie) e Lena (7 anni, abito teal, pasta al pesto come power-up, stelle/passaggi segreti).
- Famiglia approvata da Marco il 2026-12-29. Character sheet: `famiglia-character-sheet.webp`; Marco pose: `super-marco-character-sheet.webp`.

## Struttura
- Due mondi, 5 livelli ciascuno.
- Mappa del mondo stile Super Mario World: percorso a puntini, nodi numerati, Marco che cammina tra i nodi, bandierine sui livelli completati, livelli futuri bloccati, replay dei completati.
- Landmark famosi come icone sulla mappa e sotto-zone nei livelli.

### Mondo 1 — Munich, da casa verso il centro
1. Neuperlach / Ramersdorf — casa della famiglia, Ostpark, U-Bahn piattaforma mobile, balconi/ascensori.
2. Haidhausen e Isar — ponti, zattere, corrente, surfisti Eisbach.
3. Centro storico — Marienplatz/Glockenspiel, poi Kaufingerstraße fino a Karlsplatz/Stachus e Karlstor.
4. Oktoberfest, Theresienwiese — ruota panoramica piattaforma rotante, giostre, tendoni, Brezel.
5. Olympiapark — salita verticale sull'Olympiaturm, mini-boss in cima, indizio che Linda è a Roma.

### Mondo 2 — Roma, dalla vecchia casa al centro
1. Centocelle — vecchia casa, Via dei Castani, mercato, Parco di Centocelle, tram, aquiloni.
2. Monti e Colosseo — finale del livello dentro l'arena del Colosseo.
3. Trastevere — vicoli, panni stesi piattaforme elastiche, Vespe.
4. Centro storico — Piazza Navona/fontane, poi Piazza di Spagna/Scalinata.
5. Borgo e Castel Sant'Angelo — Ponte Sant'Angelo, Tevere, boss finale, salvataggio Linda.

## Cattivi — approvati da Marco
- Principale: il Burocrate Supremo (a Munich Herr Formular, a Roma Don Timbro). Ha sequestrato Linda per un permesso mancante in triplice copia; attacca con timbri giganti, code infinite e moduli volanti.
- Comuni: Re Piccione, monopattini impazziti, controllori, turisti col selfie-stick, corvi a Munich, cinghiali a Roma, Vespe a Trastevere, statue animate.
- Character sheet: `cattivi-character-sheet.webp`.

## Sfondi e mappe concept
- Sfondi mostrati a Marco: Roma Colosseo/Via dei Castani/Piazza Navona (`sfondi-roma.webp`); Munich PEP Neuperlach/Marienplatz/Kaufingerstraße/Karlsplatz (`sfondi-munich.webp`). Nel gioco: vista laterale con parallax, niente marchi veri nei negozi.
- Mappe mostrate a Marco: `mappa-munich.webp`, `mappa-roma.webp`, percorso a puntini con 5 nodi per mondo.

## Peculiarità dei livelli — approvate da Marco
- Munich 1 Neuperlach: PEP, ascensori e U-Bahn piattaforme mobili; Leon checkpoint.
- Munich 2 Haidhausen/Isar: ponti, zattere, surfisti dell'Eisbach trampolini.
- Munich 3 Marienplatz → Karlsplatz: Glockenspiel a tempo, Kaufingerstraße, tram allo Stachus.
- Munich 4 Oktoberfest: ruota panoramica rotante, giostre, Brezel giganti.
- Munich 5 Olympiapark: salita verticale sull'Olympiaturm, mini-boss Herr Formular.
- Roma 1 Centocelle: Via dei Castani, tram piattaforma, aquiloni e vento; Lena col pesto.
- Roma 2 Monti/Colosseo: archi e arena, statue animate, Re Piccione.
- Roma 3 Trastevere: panni stesi elastici, Vespe, vicoli.
- Roma 4 Navona → Spagna: getti delle fontane, salita della Scalinata.
- Roma 5 Castel Sant'Angelo: Ponte Sant'Angelo, boss finale Don Timbro, Linda aiuta con la chiave d'oro.

## Meccaniche base proposte
- Marco vuole il gioco il più simile possibile a Super Mario nel feeling: corsa con inerzia, salto variabile, coyote time, blocchi ?, monete, nemici da schiacciare, power-up che ingrandiscono, tubi/passaggi, checkpoint, bandiera/castello fine livello, mappa del mondo a nodi.
- Controlli tastiera e touch.
- Ogni livello una meccanica peculiare legata al quartiere/landmark.

## Power-up approvati da Marco
- Brezel gigante = equivalente fungo: Marco cresce.
- Pizza al taglio = equivalente fiore: lancia pomodori infuocati.
- Pasta al pesto di Lena = equivalente stella: invincibilità breve.
- Aquilone di Centocelle = equivalente mantello: plana e vola.
- Foto di famiglia = 1UP.
- Cavalcatura: cargo-bike a Munich, Vespa amica a Roma.

## Lingue — richiesta di Marco
- Gioco trilingue **IT / EN / DE**, con **italiano come lingua predefinita** (scelta di Marco): interfaccia, menu, nomi dei livelli, dialoghi/indizi di Linda, Leon e Lena, schermate di fine livello e testi dei boss. Selettore lingua in schermata titolo/impostazioni, scelta salvata sul dispositivo.
- Schermata titolo concept: `schermata-titolo.webp` (logo SUPER MARCO — MUNICH → ROMA, pulsanti GIOCA / MODALITÀ: FAMILY-MARIO VERO / CONTINUA; da localizzare nelle tre lingue).

## Storia introduttiva (4 schermate, versione divertente — approvata da Marco)
### IT (predefinita)
1. Neuperlach, ore 7:30. Marco cerca Linda ovunque: cucina, balcone, perfino dentro l'armadio. Niente. Sul tavolo solo una lettera di 47 pagine e un biglietto di Linda: «Mi hanno portata via per un permesso. Non fate casino. E Marco… ricordati di annaffiare le piante.»
2. La lettera dice: «PRATICA N. 0001 — PERMESSO MANCANTE IN TRIPLICE COPIA. Per riavere la Principessa Linda, presentarsi all'Ufficio Supremo con tutti i timbri. Orari di apertura: 9:00–9:05. Chiuso per pausa pranzo. Firmato: Herr Formular.»
3. Leon pianta la sua bandierina: «Papà, io ti segno la strada. Però questo vale come XP, eh?» Lena solleva la ciotola di pasta al pesto: «Se vogliono un riscatto, gli do il pesto. Ma solo metà.»
4. Marco si mette il cappellino, prende un Brezel per la strada e parte: da Neuperlach al centro di Munich, e poi fino a Roma. Due città, dieci livelli, un Burocrate con due facce… e una fila che non finisce mai.

### EN
1. Neuperlach, 7:30 a.m. Marco looks for Linda everywhere: kitchen, balcony, even inside the wardrobe. Nothing. On the table, only a 47-page letter and a note from Linda: "They took me away over a permit. Don't make a mess. And Marco… remember to water the plants."
2. The letter says: "CASE NO. 0001 — PERMIT MISSING IN TRIPLICATE. To get Princess Linda back, report to the Supreme Office with every stamp. Opening hours: 9:00–9:05. Closed for lunch. Signed: Herr Formular."
3. Leon plants his flag: "Dad, I'll mark the way. But this counts as XP, right?" Lena lifts her bowl of pasta al pesto: "If they want a ransom, I'll give them the pesto. But only half."
4. Marco puts on his cap, grabs a Brezel for the road and sets off: from Neuperlach to central Munich, then all the way to Rome. Two cities, ten levels, one Bureaucrat with two faces… and a queue that never ends.

### DE
1. Neuperlach, 7:30 Uhr. Marco sucht Linda überall: Küche, Balkon, sogar im Schrank. Nichts. Auf dem Tisch nur ein Brief mit 47 Seiten und ein Zettel von Linda: „Sie haben mich wegen einer Genehmigung mitgenommen. Macht kein Chaos. Und Marco… denk ans Blumengießen."
2. Im Brief steht: „AKTE NR. 0001 — GENEHMIGUNG FEHLT IN DREIFACHER AUSFERTIGUNG. Um Prinzessin Linda zurückzubekommen, erscheinen Sie mit allen Stempeln beim Obersten Amt. Öffnungszeiten: 9:00–9:05. Mittagspause. Gezeichnet: Herr Formular."
3. Leon steckt seine Fahne in den Boden: „Papa, ich zeige dir den Weg. Aber das zählt als XP, ja?" Lena hebt ihre Schüssel Pasta al Pesto: „Wenn sie Lösegeld wollen, gebe ich ihnen das Pesto. Aber nur die Hälfte."
4. Marco setzt seine Kappe auf, nimmt eine Brezel für unterwegs und zieht los: von Neuperlach ins Münchner Zentrum und dann bis nach Rom. Zwei Städte, zehn Level, ein Bürokrat mit zwei Gesichtern… und eine Schlange, die nie endet.

## Difficoltà — scelta da Marco
- Due modalità, stessi livelli: **Family** per Leon e Lena (checkpoint frequenti, niente game over) e **Mario vero** per Marco (vite, game over, salti più cattivi).

## Audio
- Marco ha chiesto gli stessi suoni e le stesse canzoni/musiche di Super Mario; ha scelto lo stile **Super Mario World 16-bit** come riferimento sonoro.
- Vincolo: non copiare melodie, jingle o sample Nintendo. Fare invece audio originale chiptune con la stessa funzione e un feeling molto vicino: salto, moneta, schiacciamento nemico, blocco ?, power-up, tubo, danno, morte, bandiera, fanfara di fine livello, tema overworld allegro e saltellante.
- Variazioni per mondo: Munich con accenti oom-pah/fisarmonica e campanacci; Roma con mandolino/tarantella e campane. Melodie nuove, riconoscibili come omaggio al genere, non come copie.

## Finale (4 schermate, versione divertente)
### IT
1. Castel Sant'Angelo. Don Timbro solleva il timbro gigante per l'ultimo colpo… ma Marco gli mostra la cartellina completa: dieci livelli, dieci timbri, tutto in triplice copia. Il Burocrate si blocca: «Impossibile. Nessuno arriva mai con le copie giuste.»
2. Linda scende dalla torre con la chiave d'oro in mano: «La chiave ce l'avevo da sempre. Stavo solo finendo di compilare il modulo di uscita. 47 pagine, Marco. Quarantasette.» Poi timbra lei stessa la pratica: APPROVATO.
3. Leon pianta l'ultima bandierina: «Missione compiuta. Questo vale almeno 100 XP.» Lena porge metà ciotola di pesto a Don Timbro: «Ecco il riscatto. L'altra metà è mia.» Il Burocrate assaggia… e per la prima volta sorride: «Pratica chiusa. Per giusta causa.»
4. La famiglia torna a casa, tra Munich e Roma, con una foto ricordo a Castel Sant'Angelo. Linda guarda Marco: «Hai annaffiato le piante, vero?» Marco guarda Leon. Leon guarda Lena. Lena guarda il pesto. — FINE… o quasi: da qualche parte, il Re Piccione sta già compilando una nuova pratica.

### EN
1. Castel Sant'Angelo. Don Timbro raises his giant stamp for the final blow… but Marco shows him the complete folder: ten levels, ten stamps, everything in triplicate. The Bureaucrat freezes: "Impossible. Nobody ever brings the right copies."
2. Linda comes down from the tower holding the golden key: "I had the key all along. I was just finishing the exit form. 47 pages, Marco. Forty-seven." Then she stamps the case herself: APPROVED.
3. Leon plants the last flag: "Mission complete. That's worth at least 100 XP." Lena offers Don Timbro half her bowl of pesto: "Here's the ransom. The other half is mine." The Bureaucrat tastes it… and smiles for the first time: "Case closed. For good cause."
4. The family heads home, between Munich and Rome, with a souvenir photo at Castel Sant'Angelo. Linda looks at Marco: "You did water the plants, right?" Marco looks at Leon. Leon looks at Lena. Lena looks at the pesto. — THE END… almost: somewhere, the Pigeon King is already filling in a new form.

### DE
1. Castel Sant'Angelo. Don Timbro hebt seinen riesigen Stempel zum letzten Schlag… aber Marco zeigt ihm die komplette Mappe: zehn Level, zehn Stempel, alles in dreifacher Ausfertigung. Der Bürokrat erstarrt: „Unmöglich. Niemand bringt je die richtigen Kopien."
2. Linda kommt mit dem goldenen Schlüssel vom Turm herunter: „Den Schlüssel hatte ich die ganze Zeit. Ich habe nur das Ausgangsformular fertig ausgefüllt. 47 Seiten, Marco. Siebenundvierzig." Dann stempelt sie die Akte selbst: GENEHMIGT.
3. Leon steckt die letzte Fahne in den Boden: „Mission erfüllt. Das ist mindestens 100 XP wert." Lena reicht Don Timbro ihre halbe Schüssel Pesto: „Hier ist das Lösegeld. Die andere Hälfte gehört mir." Der Bürokrat probiert… und lächelt zum ersten Mal: „Akte geschlossen. Aus gutem Grund."
4. Die Familie fährt nach Hause, zwischen München und Rom, mit einem Erinnerungsfoto am Castel Sant'Angelo. Linda sieht Marco an: „Du hast die Blumen gegossen, oder?" Marco sieht Leon an. Leon sieht Lena an. Lena sieht das Pesto an. — ENDE… fast: Irgendwo füllt der Taubenkönig schon ein neues Formular aus.

## Installazione, schermo intero e menù (richiesta di Marco, 2026-12-29)
- Installabile sul telefono come PWA (manifest, icone, standalone/fullscreen landscape, cache offline per quanto la piattaforma consente, pulsante Installa quando il browser lo offre, hint iOS localizzato).
- Schermo intero con pulsante in titolo e menù pausa.
- Menù pausa richiamabile sempre (Esc/P, pulsante touch): volume musica e volume effetti sonori separati e salvati, lingua IT/EN/DE con effetto immediato, comandi tastiera mostrati e rimappabili (salvati, reset ai default), riprendi/ricomincia livello/torna alla mappa.
