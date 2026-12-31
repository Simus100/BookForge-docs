# BookForge · Note metodologiche

[Presentazione](../README.md) · [Un caso di continuità](panoramica.md)

## Che cosa misuriamo

Un fatto può essere vero nella storia, ignoto al lettore e noto a un solo personaggio. Per valutare una scena bisogna distinguere questi tre piani. Il rispetto di un vincolo è verificabile. L’efficacia con cui una battuta nasconde un segreto richiede il giudizio di un lettore.

## Voce e campioni

La versione 7.7 ha introdotto un confronto della varietà lessicale su finestre di testo di lunghezza simile. Un campione troppo breve può falsare il confronto. Anche il conteggio dei dialoghi richiede cautela, perché una citazione può assomigliare a una battuta. Le misure automatiche sono state progettate per l’italiano.

Un testo con molte frasi brevi può comunicare panico oppure monotonia. La misura aiuta a trovare il passaggio da rileggere. Spetta all’autore decidere se il ritmo sia quello desiderato.

## Che cosa è stato scartato dalle fonti, e perché

- **Divieti assoluti** (avverbi, passivi, negazioni, «come se», frasi lunghe): tradotti in domande contestuali, perché contraddicono la dottrina e penalizzerebbero voci legittime.
- **«Un conflitto in ogni frase» e «mostra, non dire» come dogmi**: BookForge è già più fine (asse show/tell regolabile, pause legittime).
- **Verbi dichiarativi sostitutivi e cataloghi del linguaggio del corpo** (Novak, in parte Loi): sono proprio i cliché che la revisione deve togliere.
- **Diffidenza di Franzoso e Carver verso la fantascienza**: respinta la generalizzazione, conservato il principio della specificità verificabile.
- **Tattiche manipolative di copywriting** (scarsità falsa, testimonianze riscritte, credibilità fabbricata): escluse esplicitamente.
- **Regole di scrittura per l'orecchio come quota nella prosa**: valgono per promozione e audio, non come stile del romanzo.
- **Esempi d'autore**: descritti per meccanismo, nessun passaggio riprodotto.

## Ricerca consultata

- Chakrabarty et al., *Can AI writing be salvaged?* (CHI 2025): tassonomia di sette categorie di correzione, le più frequenti; la revisione di uno scrittore è preferita a quella del modello. https://arxiv.org/abs/2409.14509
- Chakrabarty et al., *Art or Artifice?* (CHI 2024): 14 test TTCW; i divari maggiori dei modelli sono su originalità della forma, complessità retorica, figure, originalità di pensiero. https://arxiv.org/abs/2309.14556
- Zhang et al., *Verbalized Sampling* (2025): mode collapse legato alla preferenza per il familiare; chiedere più candidati con stima di probabilità aumenta la diversità senza perdere qualità. https://arxiv.org/abs/2510.01171
- Huot et al., *Agents' Room* (ICLR 2025): decomporre pianificazione (conflitto, personaggi, ambientazione, trama) e stesura per sezioni migliora i racconti rispetto alla generazione in un passaggio. https://arxiv.org/abs/2410.02603
- Xu et al., *Echoes in AI* (2025): le trame generate si ripetono molto più di quelle umane. https://arxiv.org/abs/2501.00273

## Come leggere i risultati

Il confronto tra le versioni 7.7 e 7.8 ha riguardato quattro compiti in italiano. Le prove comprendevano l’apertura di una storia di fantascienza, una continuazione con voce assegnata, un intervento di revisione e un dialogo con informazioni da trattenere. Entrambe le versioni hanno rispettato i sedici vincoli osservabili. Questo risultato da solo non consente di stabilire quale abbia prodotto la prosa migliore.

Nelle prove su stesure indipendenti ricomparivano dettagli simili. Da qui nasce l’attenzione della 7.8.2 per la tavolozza del mondo. Un oggetto che appartiene al mestiere di un personaggio può rendere una scena più specifica di un’immagine generica. Il beneficio dipende dai materiali che l’autore ha già costruito.

Resta da verificare la tenuta su più capitoli di un romanzo, con la stessa voce e una continuità narrativa che evolve nel tempo.

## Proprietà e accesso ai sorgenti

© 2025–2026 Simone Macelloni. Tutti i diritti riservati.

**BookForge è un progetto proprietario.** Questo repository pubblico contiene documentazione e immagini dimostrative. I sorgenti, le istruzioni operative della skill e i pacchetti di distribuzione sono riservati.

Per richiedere il codice sorgente, contatta direttamente l’autore **Simone Macelloni** all’indirizzo **[admin@universalis.it](mailto:admin@universalis.it)**. Indica il progetto, l’uso previsto e l’eventuale contesto professionale o di ricerca. L’accesso è soggetto ad autorizzazione scritta.

La pubblicazione della documentazione non concede una licenza open source sul software. Rimangono salvi i diritti previsti dalla legge e dai termini della piattaforma. I materiali di terzi restano soggetti alle rispettive licenze.
