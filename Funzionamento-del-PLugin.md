**Possiamo dividere i meccanismi del plugin in tre categorie:**

1. Duelli
2. Ranks
3. Arene

# Duelli
Per i duelli la questione è molto semplice: `player 1` invia una richiesta di duello a `player 2`. Se `player 2` accetta allora parte il duello altrimenti non succede nulla. **Per avviare un duello servono almeno 200 monete**. Per ogni duello vengono date *10.000 monete* al vincitore e ne vengono sottratte altrettante al perdente. Se il vincitore uccide il perdente in modo diretto (quindi facendo comparire in chat "`player 1` *ha ucciso* `player 2`") allora gli viene dato un bonus di *5.000 monete*. Le statistiche del player vengono salvate in un **file** `.yml` **presente nella cartella principale del plugin** (e pertanto **possono essere modificate da chiunque abbia accesso a quella directory**). Tra le statistiche salvate, il *livello* è quella da cui dipende il Rank