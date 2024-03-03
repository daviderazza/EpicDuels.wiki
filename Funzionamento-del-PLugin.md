**Possiamo dividere i meccanismi del plugin in tre categorie:**

1. Duelli
2. Ranks
3. Arene

# Duelli
Per i duelli la questione è molto semplice: `player 1` invia una richiesta di duello a `player 2`. Se `player 2` accetta allora parte il duello altrimenti non succede nulla. **Per avviare un duello servono almeno 200 monete**. Per ogni duello vengono date *10.000 monete* al vincitore e ne vengono sottratte altrettante al perdente. Se il vincitore uccide il perdente in modo diretto (quindi facendo comparire in chat "`player 1` *ha ucciso* `player 2`") allora gli viene dato un bonus di *5.000 monete*. Le statistiche del player vengono salvate in un **file** `.yml` **presente nella cartella principale del plugin** (e pertanto **possono essere modificate da chiunque abbia accesso a quella directory**). Tra le statistiche salvate, il *livello* è quella da cui dipende il Rank

# Ranks
Ogni _fascia di livelli_ è accomunata da un Rank. Ogni volta che si scala di Rank si riceve un **premio in monete** (il premio aumenta a seconda dell'aumentare del Rank). Sono presenti un totale di **11 Ranks** (senza contare il _Rank zero_) visualizzabili in-game con il comando `/ranks`. Al momento i Ranks non sono ancora personalizzabili dall'utente

# Arene
Puoi settare quante arene vuoi trmite il comando `/arena <numero_arena> <posizione_spawn> <mondo_arena>`. Andiamo a vedere che parametri prende:
* `<numero_arena>` indica un numero intero compreso tra _1_ e _infinito_ che serve per identificare l'arena
* `<posizione_spawn>` indica un numero compreso tra _1_ e _2_ e serve per indicare le posizioni dove spawneranno i due player coinvolti nel duello
* `<mondo_arena>` indica il nome della cartella del mondo dove si trova l'arena (la cartella si trova nella `directory principale` del server)