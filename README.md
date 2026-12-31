<p align="center"><img src="icon.png" alt="BookForge: un libro sopra un'incudine" width="132"></p>

<h1 align="center">BookForge</h1>

<p align="center"><strong>Un sistema editoriale per scrivere romanzi con un modello linguistico<br>senza perdere la voce dell'autore né il filo della storia.</strong></p>

<p align="center">
<img alt="versione 7.8.2" src="badges/versione.svg">
<img alt="test 40 superati" src="badges/test.svg">
<img alt="python 3.10+ · solo stdlib" src="badges/python.svg">
<img alt="lingua italiano" src="badges/lingua.svg">
<img alt="licenza proprietaria" src="badges/licenza.svg">
</p>

---

BookForge è una *skill* per assistenti basati su modelli linguistici: un insieme di istruzioni, moduli di riferimento e strumenti Python che trasformano un assistente generico in un collaboratore editoriale per opere lunghe. Segue un libro dall'idea alla stesura, dalla revisione alla continuità fra capitoli e volumi, fino ai testi per la pubblicazione.

È progettato, scritto e validato da Simone Macelloni, autore di narrativa e giornalista, come strumento per il proprio lavoro di scrittura e come progetto di AI engineering.

**Documentazione pubblica** · [Capacità editoriali](#dal-primo-capitolo-alla-quarta-di-copertina) · [Ciclo editoriale](#il-ciclo-editoriale) · [Valutazione](#valutazione-della-versione-corrente) · [Note metodologiche](docs/NOTE_METODOLOGICHE.md) · [BookForge Studio](https://github.com/Simus100/bookforge-studio-docs)

> Il codice sorgente e la skill sono riservati. Per richiedere l’accesso scrivi a [admin@universalis.it](mailto:admin@universalis.it).

## Il problema

Un modello linguistico scrive bene una pagina. Un romanzo è un'altra cosa: centinaia di pagine scritte in decine di sessioni, spesso con un contesto incompleto. Lì emergono tre difetti strutturali.

| Difetto | Come si manifesta | Risposta di BookForge |
|---|---|---|
| **Deriva della voce** | Dopo qualche capitolo la prosa scivola verso lo stile medio del modello | Campioni di voce approvati, profilo StyleDNA a 12 assi, baseline stilometrica ancorata a un corpus |
| **Perdita di continuità** | Fatti contraddetti, personaggi che sanno cose che non dovrebbero sapere, promesse dimenticate | Stato di progetto in JSON validato, canone distinto da ipotesi e credenze, conoscenze attribuite a ogni personaggio |
| **Prosa generica** | Immagini di repertorio, spiegazioni superflue, dialoghi che passano informazioni, finali con la morale | Una dottrina di mestiere ricavata da manuali di scrittura e dalla ricerca sulla narrativa generata, applicata in stesura e in revisione |

## Dal primo capitolo alla quarta di copertina

**Ada consegna al fratello quella che lui crede sia l’unica chiave del faro. Quattro capitoli dopo apre la porta da sola.** È una svista, una bugia o il primo indizio che esiste una seconda chiave? La risposta cambia il modo di scrivere entrambi i capitoli. Seguiamo questo [esempio di continuità](docs/panoramica.md) lungo il lavoro sul romanzo.

### Progettare la storia e scegliere chi la racconta

Partendo da una premessa, BookForge aiuta a sviluppare una scaletta, individuare i passaggi in cui cambia la posta in gioco e distribuire le rivelazioni. Puoi lavorare alla struttura di un volume oppure restringere la domanda a un singolo gesto.

Se il primo capitolo segue il fratello, il lettore vede Ada sfilare una chiave dal mazzo e può credere alle sue parole. Se segue Ada, che sa di averne un’altra, occorre decidere quanto del suo pensiero rendere visibile. Cambiare il punto di vista modifica il patto con il lettore già nella prima pagina.

### Scrivere scene e dialoghi

Puoi chiedere una prima stesura, proseguire una scena interrotta o confrontare due modi di chiuderla. Il lavoro sui dialoghi riguarda anche ciò che i personaggi cercano di ottenere tacendo, cambiando argomento o facendo una domanda.

> «È l’unica?»<br>
> Ada gli chiuse le dita intorno alla chiave. «Tienila tu.»

Qui il fratello ha ricevuto la chiave e il lettore ha sentito la domanda. Ada ha evitato di rispondere. Se vuoi che il lettore possa accusarla di aver mentito, basta farle dire «Sì». La scelta di una sillaba cambia le possibilità del quinto capitolo.

### Dare una voce al libro e riconoscerne le variazioni

BookForge parte da pagine che l’autore riconosce come proprie. **StyleDNA** descrive il profilo stilistico su dodici assi. La stilometria permette di confrontare un nuovo brano con i campioni approvati e di scegliere quali scostamenti rileggere.

Un capitolo di frasi brevissime può sembrare distante dal resto del romanzo. Nella scena in cui il fratello sale al faro senza fiato, quel ritmo potrebbe essere precisamente ciò che serve. Puoi conservarlo e intervenire solo dove la stessa cadenza si ripete per abitudine.

### Tenere insieme personaggi, mondo e cronologia

La Bibbia raccoglie i riferimenti del romanzo. Il registro di progetto permette di distinguere gli eventi confermati dalle convinzioni dei personaggi e dalle possibilità ancora aperte. Questa distinzione torna utile anche per le regole del mondo narrativo e per la continuità fra volumi.

| Alla fine del primo capitolo | Che cosa puoi dare per acquisito |
|---|---|
| Fatto confermato | Ada ha consegnato una chiave al fratello. |
| Convinzione del fratello | Ada non può più entrare nel faro. |
| Informazione del lettore | Ada ha eluso la domanda. |
| Ipotesi dell’autore | Potrebbe esistere una copia della chiave. |
| Decisione ancora aperta | Quando e attraverso quale personaggio rivelare come Ada sia entrata. |

### Revisionare su più scale

| Se il dubbio riguarda… | Puoi chiedere a BookForge di… |
|---|---|
| **La struttura** | Ripercorrere gli indizi che preparano il ritorno al faro e individuare una rivelazione troppo anticipata. |
| **La scena** | Verificare chi ha visto la consegna e quali azioni successive dipendono da quella conoscenza. |
| **Il dialogo** | Provare una versione in cui il fratello insiste e una in cui accetta il silenzio di Ada. |
| **La frase** | Segnalare le parole che spiegano un gesto già chiaro e proporre un taglio circoscritto. |

### Riprendere un progetto dopo una pausa

Con il registro e i file del libro a disposizione, puoi ricostruire l’ultima versione accettata, rileggere le decisioni aperte e scegliere il prossimo passaggio. Lo stato strutturato in JSON serve ai controlli. La vista Markdown consente all’autore di rileggere le informazioni come un documento. **Conserva anche i capitoli originali** perché il registro può contenere soltanto i riferimenti ai file.

### Preparare la presentazione del libro

Una sinossi editoriale può svelare come Ada sia entrata. Una quarta di copertina può fermarsi alla luce che il fratello vede accendersi in cima al faro, con la chiave ancora in tasca. BookForge aiuta a preparare entrambi i testi e a organizzare i materiali descrittivi per la pubblicazione, anche su Amazon KDP. Il livello di dettaglio dipende dal destinatario e dalle rivelazioni che l’autore vuole riservare alla lettura.

Per vedere come organizzare e spostare queste scene in un’interfaccia, esplora la [Regia di BookForge Studio](https://github.com/Simus100/bookforge-studio-docs#regia-del-libro).

## In numeri

| Parametro | Valore |
|---|---|
| Moduli di riferimento | 19, caricati solo quando servono |
| Strumenti Python | 5, senza dipendenze esterne |
| Test automatici | 40, tutti superati |
| Schema dello stato | 2.0, con validazione eseguibile e salvataggio atomico |
| Assi di stile (StyleDNA) | 12, con 18 preset di partenza per genere |
| Casi di valutazione | 4 prompt in italiano, eseguiti sulla versione nuova e sulla precedente |
| Fonti analizzate per la 7.8 | 8 manuali di scrittura, 5 articoli di ricerca |
| Contesto per scrivere una scena | circa il 25% della dottrina completa |

## Architettura

<p align="center"><img src="assets/architettura.svg" alt="SKILL.md fa da router verso cinque gruppi di moduli (stesura, opera, revisione, progetto, pubblicazione) e cinque script Python" width="100%"></p>

`SKILL.md` è il punto d'ingresso: stabilisce il contratto con l'autore, deduce dal compito quale percorso seguire e indica quali moduli leggere. I moduli sono raggruppati per funzione. Quelli di stesura dicono *come* costruire una scena; quelli di revisione dicono *che cosa cercare* in un testo già scritto; quelli di progetto gestiscono canone e stato.

Gli script fanno ciò che un modello non deve improvvisare: validare lo stato, salvarlo senza perdere dati, migrarlo fra versioni, misurare indicatori linguistici dell'italiano.

## Il ciclo editoriale

<p align="center"><img src="assets/ciclo.svg" alt="Cinque passi: unità di lavoro, scheda invisibile, stesura, tre letture, consegna; la consegna aggiorna lo stato" width="100%"></p>

Ogni unità di lavoro, che sia un capitolo, una scena o un singolo movimento drammatico, attraversa lo stesso ciclo. La *scheda invisibile* è il passaggio che fa più differenza: prima di scrivere il modello fissa per sé che cosa sa già il lettore, che cosa è in moto sotto la superficie, che cosa il punto di vista fraintende e dove arriva la scena. Poi scrive solo la superficie, e la funzione della scena non compare mai nella prosa.

## Punti di forza

### 1. Lettura progressiva

<p align="center"><img src="assets/caricamento.svg" alt="Grafico a barre: il pacchetto completo vale 16.365 parole; scrivere un dialogo ne carica 4.872 (30%), una scena 4.092 (25%), testi promozionali 2.633 (16%), revisione di frase 2.418 (15%), ripresa del progetto 2.218 (14%)" width="100%"></p>

Il pacchetto completo non entra mai nel contesto. Ogni compito carica solo i moduli che gli servono, e il resto resta fuori. Il beneficio è doppio: costa meno, e soprattutto il modello non mescola le istruzioni di revisione con quelle di stesura. Un elenco di difetti letto mentre si scrive produce una prosa difensiva.

### 2. Generare prima, correggere dopo

La dottrina separa due momenti. In stesura il modello riceve solo indicazioni positive: scegli il concreto, dai un limite allo sguardo, chiudi sull'azione. Gli indizi di genericità e manierismo entrano soltanto in revisione, e anche lì sono domande con le loro eccezioni, non divieti. È una scelta nata dall'esperienza delle versioni precedenti: quando i divieti erano presenti durante la stesura, il testo diventava timido e omologato.

### 3. Uno stato verificabile, non una memoria presunta

<p align="center"><img src="assets/stato.svg" alt="Il testo passa da bozza a revisionato ad accettato; le informazioni sono classificate come canone, ipotesi, credenza, conoscenza, regola" width="100%"></p>

BookForge affida la continuità a file verificabili, così l’autore può riprendere il progetto anche quando cambia assistente.

- Ogni revisione accettata è un file nuovo, con hash SHA-256.
- Il salvataggio controlla la revisione attesa, usa un lock, conserva un backup e sostituisce il JSON in modo atomico.
- Il canone non si cancella: un fatto si emenda con un nuovo record che sostituisce il precedente, e la storia resta leggibile.
- Ciò che un personaggio *crede* è distinto da ciò che è *vero* e da ciò che il *lettore sa*. È la distinzione che permette di scrivere un noir senza rivelazioni anticipate.

### 4. Il mestiere tradotto in istruzioni

La versione 7.8 nasce da un'analisi sistematica di otto manuali di scrittura (Franzoso, Carver, Gotham Writers' Workshop, Cotroneo, Loi, Novak, più due testi di copywriting e scrittura per l'audio). Ogni manuale è stato letto per intero e distillato in schede. Nella skill è entrato solo ciò che diventa una scelta concreta in stesura, una domanda in revisione o una procedura ripetibile.

Alcuni esempi di ciò che ne è uscito:

- **Tempi verbali come distanza.** Il passato remoto scolpisce, l'imperfetto ricorda, il presente rivive. È la risorsa più specifica dell'italiano, e i modelli tendono a ignorarla.
- **Coscienza fallibile.** Il punto di vista non capisce tutto e giudica dal proprio interesse. Corregge il narratore lucido e onnisciente che i modelli producono spontaneamente.
- **Regola della fonte.** Ogni stato d'animo di un altro personaggio deve avere una fonte, oppure diventare comportamento osservabile.
- **Dialogo come relazione.** Ogni battuta riprende la precedente e la sposta di lato; i personaggi non si raccontano ciò che sanno già.

Altrettanto importante è ciò che è stato scartato: i divieti assoluti, i verbi alternativi a «disse», i cataloghi del linguaggio del corpo e le tattiche manipolative del copywriting. Le [note metodologiche](docs/NOTE_METODOLOGICHE.md) raccontano le scelte e i limiti delle prove.

### 5. Contro l'omologazione

I modelli tendono alla risposta più tipica, e la ricerca lo documenta: stesure indipendenti della stessa premessa convergono sulle stesse trame e sulle stesse immagini. BookForge interviene in due modi.

- Nei punti decisivi (l'attacco, la svolta, il dettaglio rivelatore, la chiusura) il modello genera prima alcune alternative e scarta le più prevedibili. Poi sceglie la più vera, non la più strana.
- Per i dettagli di contorno cerca prima nel mondo dell'autore: canone, schede dei personaggi, la *tavolozza* di oggetti, gergo e abitudini che appartengono solo a quel libro.

I test hanno mostrato che la prima tecnica cambia le scelte strutturali ma non la grana delle immagini. La seconda funziona, a patto che la tavolozza esista. È un limite dichiarato, non nascosto.

### 6. Valutazione onesta

Ogni versione viene confrontata con la precedente su prompt reali, in contesti separati. L'autore giudica le uscite alla cieca, senza sapere quale versione le ha prodotte. Le metriche automatiche servono a individuare problemi, non a decretare la qualità: in una versione precedente lo script stilometrico aveva valutato peggio proprio la prosa migliore.

## Valutazione della versione corrente

| Verifica | Esito |
|---|---|
| Test automatici su stato, stilometria e migrazione | 40 su 40 |
| Compatibilità con gli stati di progetto esistenti | Piena: schema e script invariati dalla 7.7 |
| Vincoli rispettati nei 4 casi di prova (lunghezza, punto di vista, segreti non rivelati, fatti conservati) | 16 su 16, per la 7.7 come per la 7.8 |
| Costo di una stesura rispetto alla 7.7 | Circa +15% di token |
| Omologazione delle immagini fra stesure indipendenti | Ridotta solo quando il progetto fornisce una tavolozza del mondo |

Che cosa non è ancora dimostrato: che la 7.8 scriva *meglio* della 7.7 su una scena isolata (nei test la differenza è piccola, e buona parte del merito è del modello) e che il sistema regga voce e continuità su un romanzo intero. Sono i due prossimi passi della [roadmap](#roadmap).

## Ricerca di riferimento

- Chakrabarty et al., *Can AI writing be salvaged?* (CHI 2025): una tassonomia in sette categorie delle correzioni che scrittori professionisti applicano alla narrativa generata. È diventata la griglia della revisione. [arXiv:2409.14509](https://arxiv.org/abs/2409.14509)
- Chakrabarty et al., *Art or Artifice?* (CHI 2024): i 14 test TTCW sulla scrittura creativa; i modelli restano più indietro su originalità della forma e sottotesto. [arXiv:2309.14556](https://arxiv.org/abs/2309.14556)
- Zhang et al., *Verbalized Sampling* (2025): la convergenza dei modelli sulla risposta tipica, e come chiedere più candidati la riduca. [arXiv:2510.01171](https://arxiv.org/abs/2510.01171)
- Xu et al., *Echoes in AI* (2025): le trame generate si ripetono molto più di quelle umane. [arXiv:2501.00273](https://arxiv.org/abs/2501.00273)
- Huot et al., *Agents' Room* (ICLR 2025): separare pianificazione e stesura migliora i racconti. [arXiv:2410.02603](https://arxiv.org/abs/2410.02603)

## Roadmap

1. **Prova su un romanzo reale.** Più capitoli consecutivi con stato, campioni di voce e tavolozza; nessuna perdita di prosa o decisioni fra le sessioni.
2. **Giudizio alla cieca dell'autore** sui confronti 7.7/7.8, già preparati.
3. **Curva di tensione per capitolo** nello stato, recuperata da una linea di sviluppo precedente.
4. **Pilota con altri autori**, con misura del costo per capitolo accettato.

## Versioni

| Versione | Contributo principale |
|---|---|
| 7.8.2 | Tavolozza del mondo contro l'omologazione delle immagini |
| 7.8.1 | Audit: tolte le soglie numeriche, revisione divisa in nucleo e catalogo esteso |
| 7.8.0 | Strato di mestiere generativo: scena, dialogo, narratore, architettura, promozione |
| 7.7.0 | Stato a schema 2.0, salvataggio atomico, 40 test, stilometria corretta |
| 7.6 | Dottrina positiva in stesura, divieti confinati alla revisione |

## Proprietà e accesso ai sorgenti

© 2025–2026 Simone Macelloni. Tutti i diritti riservati.

**BookForge è un progetto proprietario.** Questo repository pubblico contiene documentazione e immagini dimostrative. I sorgenti, le istruzioni operative della skill e i pacchetti di distribuzione sono riservati.

Per richiedere il codice sorgente, contatta direttamente l’autore **Simone Macelloni** all’indirizzo **[admin@universalis.it](mailto:admin@universalis.it)**. Indica il progetto, l’uso previsto e l’eventuale contesto professionale o di ricerca. L’accesso è soggetto ad autorizzazione scritta.

La pubblicazione della documentazione non concede una licenza open source sul software. Rimangono salvi i diritti previsti dalla legge e dai termini della piattaforma. I materiali di terzi restano soggetti alle rispettive licenze.
