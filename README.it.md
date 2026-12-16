# Tomoteca

[English](README.md) · **Italiano**

Libreria per i manuali di gioco di ruolo in PDF che hai acquistato: li raccoglie, li ordina per gioco e tipo, e li fa leggere comodamente. I tuoi file restano sul tuo computer.

Questa pagina serve a scaricare e usare Tomoteca. Il codice sorgente non è pubblico.

## Scaricare

**Su telefoni e tablet Android** vedi **[Tomoteca per Android](ANDROID.it.md)**. Il resto di questa pagina riguarda Windows.

Scarica **`Tomoteca-Setup-<versione>.exe`** da **[Releases](../../releases/latest)** e avvialo. Serve Windows 10 o 11 a 64 bit. Durante l'installazione puoi scegliere dove mettere il programma; Tomoteca si installa sempre in una sua cartella `Tomoteca` dentro quella scelta. Gli altri file della pagina (`latest.yml`, `.blockmap`) servono agli aggiornamenti automatici: non ti servono.

Tomoteca non ha ancora una firma digitale: Windows può mostrare «PC protetto». Scegli **Ulteriori informazioni** e poi **Esegui comunque**.

## Aggiornamenti

Tomoteca controlla gli aggiornamenti all'avvio e ogni qualche ora. Scarica in sottofondo solo le parti cambiate, di solito pochi MB. Quando è pronta compare un avviso in basso a sinistra: clicca **Riavvia e aggiorna**, oppure chiudi Tomoteca e l'aggiornamento si installa da solo.

Puoi controllare a mano o spegnere gli aggiornamenti automatici da **Cartella e aspetto**.

## Primi passi

1. Trascina nella finestra i tuoi PDF (o una cartella intera), oppure premi **Aggiungi manuali**. I file vengono copiati: gli originali non vengono toccati.
2. Tomoteca riconosce gioco, tipo e lingua dal nome dei file. Quello che non riconosce finisce in **Da catalogare**.
3. Con il **+** accanto a **Scaffali** e **Sistemi** crei i tuoi gruppi, poi ci trascini sopra i manuali.
4. Doppio clic su un manuale per leggerlo.

| Tasti | Azione |
| --- | --- |
| Ctrl+F | Cerca nella libreria, anche nel testo dei manuali, oppure nel manuale aperto |
| B | Segnalibro sulla pagina che stai leggendo |
| T | Traduce la pagina (o il testo selezionato) |
| F11 | Lettura a schermo intero |
| Ctrl+Tab, Ctrl+W | Passa da un manuale aperto all'altro, chiude un manuale |

I PDF fatti di sole immagini (scansioni) si leggono e si ordinano, ma non si possono cercare né tradurre.

## Lingue

L'interfaccia è in italiano, inglese, tedesco, spagnolo, francese e portoghese. Segue la lingua di Windows; si cambia da **Cartella e aspetto → Lingua**.

## Tradurre un manuale

Apri un manuale e premi **T**. In cima al pannello scegli la lingua di partenza e quella di arrivo, tra le stesse sei. La prima volta che usi una lingua, Tomoteca chiede di scaricare il suo pacchetto da Mozilla (circa 35 MB, una volta sola); poi la traduzione funziona senza internet.

Ogni coppia di lingue ha un **glossario** in cui scegli come tradurre i termini di gioco («hit points», «saving throw»…). I termini più comuni di D&D sono già presenti.

La traduzione automatica aiuta a capire una pagina; non sostituisce una traduzione ufficiale.

## Librerie condivise

**Passo per passo: [Libreria condivisa con Google Drive](GOOGLE-DRIVE.it.md)** (vale anche per OneDrive e Dropbox).

Puoi condividere una libreria con il tuo gruppo di gioco tramite una cartella che Google Drive, OneDrive, Dropbox o un NAS tengono sincronizzata. Non servono account: i permessi li gestisce il servizio che già usi.

- Apri il menu sotto il nome Tomoteca, in alto a sinistra: **Nuova libreria condivisa** per crearne una, **Apri libreria condivisa** per entrare in una che qualcuno ha condiviso con te.
- Si condividono schede, scaffali, sistemi e glossari. Ognuno legge con **la propria copia** di ogni manuale.
- Voti, stato di lettura, commenti e segnalibri si condividono solo se lo scegli, firmati con il tuo nome. Note, preferiti e pagina raggiunta restano sempre privati.
- Se due persone cambiano la stessa cosa nello stesso momento, Tomoteca mostra entrambe le versioni e fa scegliere. I manuali eliminati finiscono in un cestino da cui chiunque può ripristinarli.


## Uso corretto

Tomoteca serve a **leggere e organizzare i manuali che possiedi**. Non contiene manuali, non li scarica e non indica dove trovarli.

- Non rimuove protezioni: per i PDF protetti chiede la password.
- Le traduzioni restano sul computer di chi le fa e non vengono mai condivise.
- Nelle librerie condivise ognuno usa la propria copia acquistata. La condivisione dei PDF si attiva solo con una dichiarazione esplicita, e solo per materiale che puoi distribuire: avventure tue, schede, quickstart gratuiti, contenuti con licenze libere. Mai per i manuali acquistati.

I nomi dei giochi, usati per riconoscere il sistema di un manuale, sono marchi dei rispettivi proprietari. Tomoteca non è affiliata né approvata da nessuno di loro.

## Privacy e internet

Tomoteca non ha account e non invia nulla su di te o sui tuoi manuali. Si collega a internet solo per:

- controllare e scaricare gli aggiornamenti da questa pagina (GitHub);
- scaricare un pacchetto di lingua da Mozilla, la prima volta che traduci in quella lingua.

## Dove stanno i dati

Tutto è in `C:\Users\<nome>\Tomoteca`. Per un backup copia quella cartella a programma chiuso. Per spostarla: **Cartella e aspetto → Cambia cartella**.

**Disinstallare o aggiornare Tomoteca non cancella mai i tuoi manuali**, né note e impostazioni: stanno fuori dalla cartella del programma, la disinstallazione toglie solo i file che aveva installato (mai altro di quella cartella) e Tomoteca tiene libreria e programma in cartelle separate. Se reinstalli, ritrovi tutto com'era.

## Problemi e suggerimenti

Apri una **[segnalazione](../../issues)** descrivendo cosa è successo e, se puoi, aggiungi un'immagine dello schermo. Non allegare manuali né altro materiale protetto da diritto d'autore.

## Licenza

Tomoteca si scarica e si usa gratuitamente per scopi personali. Tutti i diritti riservati: vedi [LICENSE](LICENSE). Include componenti di terze parti con le proprie licenze: Electron e Chromium (MIT e licenze di Chromium), pdf.js (Apache-2.0), React (MIT), Bergamot Translator e modelli Mozilla Translations (MPL-2.0), caratteri Grenze e Commissioner (SIL Open Font License 1.1).
