# Rehumanizer

**Tagline:** *Computer God Off — riporta il testo verso l'umano.*

## Cos'è

Rehumanizer è un editor di naturalità per testi incollati da qualsiasi fonte: corregge i segnali più tipici di un testo generato da AI senza riscrivere tutto, senza inventare fatti e senza toccare ciò che è già corretto. Funziona interamente nel browser, lato client: nessun testo lascia la macchina dell'utente.

Non è un "anti-detector" e non promette di superare i classificatori. È uno strumento conservativo che riduce gli artefatti più evidenti — apostrofi al posto degli accenti, frasi fatte, connettivi stereotipati, markdown residuo, ritmo troppo uniforme — e mostra sempre **cosa** ha cambiato, con un diff leggibile.

## Cosa fa

- **Accenti e apostrofi italiani** — `piu'` → `più`, `perche'` → `perché`, `puo'` → `può`, `citta'` → `città`, `e'` isolato → `è`. Non tocca accenti già corretti e non trasforma la congiunzione `e`.
- **Frasi fatte** — rimuove o accorcia boilerplate tipo "è importante sottolineare che", "vale la pena notare", "in conclusione", "in un mondo sempre più".
- **Connettivi** — `Inoltre` → `In più`/`Anche`, `Pertanto` → `Quindi`, `Tuttavia` → `Però`, con rispetto del registro.
- **Punteggiatura** — normalizza em dash, virgolette tipografiche incoerenti, spazi doppi, spazio prima della punteggiatura.
- **Markdown residuo** — titoli, grassetti, corsivi, bullet: rimossi quando il testo finale deve essere discorsivo.
- **Ritmo** — spezza i periodi troppo lunghi in modalità media/aggressiva.
- **Protezione** — URL, email, blocchi di codice, numeri e nomi non vengono mai modificati.
- **Diff e report** — ogni modifica è visibile come `del` → `ins`, con conteggio per categoria e avvisi sui casi ambigui.

## Principi

1. **Conservativo per default.** La modalità conservativa tocca solo i segnali più evidenti. Media e aggressiva sono opzionali e dichiarate.
2. **Diff sempre visibile.** Nessuna modifica silenziosa. L'utente vede esattamente cosa è cambiato e può rigenerare il diff in qualsiasi momento.
3. **Niente invenzioni.** Non aggiunge fatti, non cambia numeri, non riscrive il significato.
4. **Niente errori volontari.** Non introduce sgrammaticature "per sembrare umano": l'umanità sta nella voce, non nei refusi.
5. **Tutto locale.** Nessun server, nessuna telemetria, nessun testo inviato altrove.
6. **Open source.** Codice leggibile, librerie note, nessuna scatola nera.

## Stack

- HTML/CSS/JS in un singolo file, senza build step.
- **it-compromise** (MIT) per il POS tagging italiano, quando serve distinguere nomi, verbi e aggettivi.
- **Espells** (MIT) per spellcheck Hunspell in JS puro, opzionale, solo per evidenziare parole sconosciute senza autocorreggere nomi propri.
- **ai-text-detector** (MIT) come termometro euristico prima/dopo, non come verdetto.
- **TextHumanize** (MIT) come riferimento architetturale per l'edit engine e la lista di marker AI.

## A chi serve

- Chi scrive bozze con assistenti AI e vuole renderle più naturali prima di pubblicarle.
- Chi riceve testi lunghi via copia-incolla e vuole ripulirli da artefatti tipici (apostrofi, markdown, frasi fatte).
- Chi lavora in redazione, comunicazione, didattica e vuole uno strumento trasparente, non un pulsante magico.
- Chi vuole capire *perché* un testo "suona AI": il report mostra quali segnali sono stati trovati e rimossi.

## Limiti dichiarati

- Non garantisce di superare i detector di AI: nessuno strumento può farlo in modo affidabile.
- Le trasformazioni sono di superficie e boilerplate: non riscrive il testo a livello semantico.
- La modalità aggressiva tocca lessico e ritmo, quindi va usata con cautela su testi formali o tecnici.
- I casi ambigui (`e'`, `si'`, `da'`) sono segnalati, non risolti d'ufficio.

## Nome e riferimento

Il nome è un ribaltamento di *Dehumanizer* dei Black Sabbath; il claim *Computer God Off* cita l'omonima traccia dello stesso album. Il senso è esplicito: spegnere il dio-macchina e riportare il testo verso chi lo firma.
