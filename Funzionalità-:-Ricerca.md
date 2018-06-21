# RICERCA
La funzionalità **Ricerca** permette di raggiungere le risorse dell'applicazione in maniera più accessibile per l'utente finale. Si possono effettuare ricerche rispetto a:
* Canzoni (individuate dal nome o dal genere musicale)
* Utenti (individuati dal nome o dal genere musicale)

La ricerca disponibile per tutte le tipologie di utente è circoscritta al genere musicale delle canzoni. Se un utente è registrato, invece, avrà abilitata una ricerca avanzata che gli permetterà di cercare tutte le risorse precedentemente elencate secondo i parametri indicati. In entrambi i casi si seguiranno due passaggi:

1. L'utente invierà al sistema i dati tramite una richiesta HTTP.
2. Il sistema risponderà fornendo una pagina al cui interno sono state collocate le Entity che hanno avuto un _match_ con i parametri della ricerca

## Implementazione

La ricerca avviene direttamente interrogando il Database e quindi riguarderà il solo strato Foundation. La classe FPersistantManager, che contiene i metodi principali di connessione verso il DBMS, sarà dotata del metodo: 

`                            search(string $key, string $value, string $string)                                      ` 

dove
- _$key_: è la table in cui cercare i valori (User o Song)
- _$value_: campo su cui viene effettuata la ricerca (Nome o Genere)
- _$string_: il valore ricercato dall'utente.

Il Controller _CSearch_ si occuperà invece di prelevare i dati inviati dall'utente e verificare che quel tipo di ricerca sia effettivamente possibile per l'utente che l'ha effettuata. L'input-output è regolato dalla View _VSearch_, che offrirà metodi per costruire le stringhe da passare al database e visualizzare i risultati ottenuti.

## Scenario 'Ricerca Semplice'

### Scenario di successo:

1. L'utente invia il valore da ricercare al sistema
2. Il sistema verifica che il valore sia valido e richiama il metodo search.
3. Il sistema invia all'utente i risultati della ricerca.

## Scenario 'Ricerca Avanzata'

### Scenario di successo:
1, L'utente richiede di accedere alla ricerca avanzata
2. Se l'utente non è un Guest, il sistema gli fornisce la pagina.
3. L'utente invia il valore da ricercare al sistema, insieme ai parametri di ricerca.
4. Il sistema verifica che il valore sia valido e richiama il metodo search.
5. Il sistema invia all'utente i risultati della ricerca.