# Libreria condivisa con Google Drive

[English](GOOGLE-DRIVE.md) · **Italiano** · [Torna alla guida](README.it.md)

Una libreria condivisa permette al tuo gruppo di gioco di avere le stesse schede, gli stessi scaffali e gli stessi glossari, di votare i manuali e di commentarli. Tomoteca non ha server né account: usa una cartella di Google Drive che Drive tiene allineata su tutti i computer.

**Ognuno legge con la propria copia dei manuali.** Di base si condividono solo le schede, non i PDF.

Ci vogliono circa 15 minuti. Nella guida chi crea la libreria è **A**, chi entra è **B**.

## 1. Cosa serve (tutti)

1. **Tomoteca** installata, dalla pagina dei [download](../../releases/latest).
2. **Google Drive per desktop**, gratuito: scaricalo da [google.com/drive/download](https://www.google.com/drive/download/) e accedi con il tuo account Google.
   Quando è pronto, in Esplora file compare l'unità **Google Drive** con dentro **Il mio Drive**.
3. **Data e ora del computer corrette** (impostazione automatica di Windows). Quando due persone cambiano la stessa cosa, Tomoteca usa l'orario per capire quale modifica è la più recente.

## 2. A crea la libreria

1. In Tomoteca clicca il nome della libreria in alto a sinistra (sotto «Tomoteca») e scegli **Nuova libreria condivisa…**.
2. Dai un nome, per esempio «Gruppo del giovedì».
   Lascia spento **Condividi anche i PDF**, a meno che non siano materiali che avete il diritto di distribuire (avventure vostre, schede, quickstart gratuiti).
3. Clicca **Scegli la cartella…** e seleziona **Il mio Drive** nell'unità Google Drive.
   Tomoteca crea lì dentro una cartella con il nome della libreria.
4. Scrivi il nome con cui partecipi e scegli un colore.
5. Per riempirla: torna a **La mia libreria** dallo stesso menu, seleziona i manuali, clicca col tasto destro e scegli **Copia in** → il nome della libreria condivisa.

## 3. A rende la cartella sempre disponibile

Di base Google Drive per desktop tiene i file solo online e li scarica quando servono. Per una libreria è meglio averli sempre sul computer:

1. Apri Esplora file → **Google Drive** → **Il mio Drive**.
2. Tasto destro sulla cartella della libreria → **Accesso offline** → **Disponibile offline**.

## 4. A condivide la cartella

1. Apri [drive.google.com](https://drive.google.com) e trova la cartella della libreria in **Il mio Drive**.
2. Tasto destro → **Condividi**.
3. Scrivi l'indirizzo email di ogni persona del gruppo e scegli il ruolo:
   - **Editor**: può aggiungere manuali, modificare le schede, votare e commentare;
   - **Visualizzatore**: vede tutto ma non può cambiare nulla (in Tomoteca comparirà «Sola lettura»).
4. Clicca **Invia**.

## 5. B entra nella libreria

1. Apri [drive.google.com](https://drive.google.com) → **Condivisi con me**.
2. Tasto destro sulla cartella della libreria → **Organizza** → **Aggiungi scorciatoia** → **Il mio Drive** → **Aggiungi**.
   **Questo passaggio è indispensabile:** senza la scorciatoia la cartella resta solo sul web e non arriva sul computer.
3. Aspetta un minuto: la cartella compare in Esplora file → **Google Drive** → **Il mio Drive**.
4. Tasto destro sulla cartella → **Accesso offline** → **Disponibile offline**.
5. In Tomoteca: menu in alto a sinistra → **Apri libreria condivisa…** → scegli quella cartella.
6. Scrivi il tuo nome. Se partecipi già da un altro tuo computer, scegli invece **Partecipo già da un altro computer** e il tuo nome dall'elenco.

Le schede arrivano in **Senza copia**: sono i manuali del gruppo di cui non hai ancora il PDF. Quando aggiungi il tuo PDF, se è identico a quello degli altri si collega da solo; altrimenti apri la scheda e usa **Collega la mia copia…**.

## 6. Controllare che funzioni

In basso a sinistra Tomoteca dice come sta andando:

| Messaggio | Significato |
| --- | --- |
| Allineata con la cartella condivisa | Tutto a posto |
| Invio le modifiche… | Sta scrivendo nella cartella: Drive le porterà agli altri |
| Cartella non raggiungibile | Google Drive per desktop non è avviato o la cartella non c'è più. Le modifiche aspettano e partono dopo |
| Sola lettura | Il tuo ruolo è Visualizzatore: le tue modifiche restano solo sul tuo computer |

Le modifiche degli altri arrivano di solito entro un minuto, dipende da Google Drive. Clicca il messaggio per controllare subito.

## Cosa si condivide e cosa no

| Con il gruppo | Solo tuo |
| --- | --- |
| Schede (titolo, sistema, tipo, editore…), etichette, scaffali, sistemi, glossari | Note, preferiti, pagina raggiunta, traduzioni |
| Voti, stato di lettura e segnalibri, **solo se lo scegli** (clicca il tuo nome in basso a sinistra) | Tutto ciò che non hai scelto di condividere |
| Commenti, firmati con il tuo nome | |
| I PDF, solo se chi ha creato la libreria l'ha attivato e solo per materiale distribuibile | |

## Problemi frequenti

- **B non vede la cartella sul computer.** Manca la scorciatoia del passo 5.2, oppure Google Drive per desktop non ha finito: aspetta e controlla l'icona di Drive vicino all'orologio.
- **«Qui non c'è una libreria condivisa di Tomoteca».** È stata scelta la cartella sbagliata: quella giusta contiene il file `tomoteca-libreria.json`.
- **Un manuale compare in «Da decidere».** Due persone hanno cambiato lo stesso campo senza vedere l'una la modifica dell'altra. Apri la scheda e scegli la versione da tenere: vale per tutti.
- **Ho eliminato un manuale per sbaglio.** Menu in alto a sinistra → **Cestino…** → **Ripristina**. Chiunque nel gruppo può farlo.
- **Non toccare i file dentro la cartella** con Esplora file o dal sito di Drive: sono gestiti da Tomoteca. Per uscire da una libreria usa **Esci da questa libreria…** nel menu.

## Con OneDrive o Dropbox

Funziona allo stesso modo con qualsiasi servizio che sincronizza una cartella sul computer:

- **OneDrive**: crea la libreria dentro la cartella OneDrive, poi tasto destro → **Condividi**. Chi la riceve la aggiunge con **Aggiungi a I miei file**. Per tenerla sul computer: tasto destro → **Mantieni sempre su questo dispositivo**.
- **Dropbox**: crea la libreria dentro la cartella Dropbox e condividila da lì. Chi la riceve accetta l'invito e la ritrova nella propria cartella Dropbox.
