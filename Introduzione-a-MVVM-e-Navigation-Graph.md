# Semplice Wiki che raccoglie i riferimenti utilizzati per la creazione dell'Applicazione.

La nostra applicazione segue il principio MVVM, noto come "Model View ViewModel".
In pratica abbiamo tre layer che comunicano tra loro per gestire i dati e la visualizzazione dei dati per l'utente.
Dal più profondo al meno profondo:
1. Model: ROOM ORM + ROOM DAO + ROOM ENTITIES + REPOSITORY, in particolare Room è responsabile della creazione di Schema a partire dagli entities e l'effettiva gestione delle richieste in SQLite grazie al DAO, che vengono generate a build time a partire dal Database Class che si occupa di costruire il database nella cartella interna dell'applicazione. Inoltre attraverso l'argomento nel process annotation ["room.schemaLocation": "$projectDir/schemas".toString()] Room si impegna a tenere traccia del cambiamento degli Schema in un file json. 
Grazie all'implementazione di LiveData nel DAO, tutte le query avvengono asincronamente in un altro thread.
Il Repository non è strettamente necessario ma può essere utile per gestire se i dati da inserire nella UI vanno ritirati dal DB locale oppure da un sito remoto la cui interazione è gestita all'interno delle chiamate del repository.

2. View Model: Si occupa di osservare il cambiamento dei dati LiveData e di aggiornare la View inviando i cambiamenti, inoltre è un'astrazione necessaria in quanto i fragments e le activity perdono ogni riferimento ai dati ogni volta che questi vengono distrutti, quindi è buona pratica ritirare i dati già pronti dalla View Model ad ogni creazione di activity per risparmiare tempo e per garantire maggiore velocità e disponibilità dei dati.

3. Model: Lo strato più superficiale, si occupa dell'interazione dell'utente con la grafica e gestisce le relazioni tra i vari componenti della UI e come questi reagiscono all'interazione dell'utente. Utilizzeremo Navigation Graph per dettagliare il comportamento di Activity e Fragments e per condividere lo stesso viewmodel tra i vari fragments che fanno uso degli stessi dati.

### Riferimenti
ViewModel & Room:
* https://developer.android.com/training/data-storage/room#java
* https://developer.android.com/topic/libraries/architecture/viewmodel#java
Navigation Graph:
* https://developer.android.com/guide/navigation/navigation-getting-started#groovy
* https://developer.android.com/jetpack/androidx/releases/navigation#groovy
* https://developer.android.com/guide/navigation/navigation-pass-data#java
