# **Hub delle segnalazioni**

La funzionalità dell'**Hub delle segnalazioni** rende possibile ai moderatori, gestire in modo ottimale i report fatti dagli utenti dell'applicazione.
Fornisce la possibilità di visualizzare : 
- le segnalazioni che non sono ancora state prese in esame da nessun moderatore.
- le segnalazioni prese in esame dal moderatore che in quel momento ha eseguito l'accesso.
- i dettagli della singola segnalazione.

A tale Hub è permesso l'accesso solo ed esclusivamente ai **Moderatori**.

Per poter realizzare tale struttura è anche stata aggiunta la possibilità per gli utenti di effettuare delle segnalazioni. 

Tali segnalazioni sono strutturate in modo da contenere un titolo ed una descrizione della segnalazione effettuata.
***
### Tipo utente : Moderatore
Gli account di tipo **Moderatore** devono essere creati dall'amministratore dell'applicazione. Vengono quindi considerati utenti autorevoli, ai quali è concesso il potere di modificare o cancellare contenuti, in base alle segnalazioni ricevute.
***
### Implementazione
La classe EReport dal package Entity si occupa di contenere lo stato di ogni report, associando quindi al suo interno i seguenti campi : 
* _id_ : campo identificativo di ogni report, è effettivamente l'handle principale per le query al db.
* _Title_ e _Description_ : due campi stringa riservati all'immagazzinamento della spiegazione testuale del motivo del Report.
* _id Segnalatore_ : campo identificativo dell'utente che ha inoltrato la segnalazione, utile ad identificare eventuali tentativi di griefing, ossia segnalazioni non veritiere inoltrate dallo stesso utente a scopo di danneggiare il corretto funzionamento dell'applicazione.
* _id Moderatore_ : questo campo conterrà l'id relativo al moderatore che ha preso in esame la segnalazione, sarà quindi vuoto finchè nessuno accetterà la segnalazione.
* _id object_ e _object type_ : due campi utili alla ricostruzione dell'URL da cui l'utente ha inoltrato la segnalazione, verrà utilizzato dal moderatore per verificare se è necessario intervenire e come.
***
## Scenario Accetta e Completa un Report
### Pre-Requisiti:
1. L'utente deve essere un moderatore.
2. Qualcuno deve aver già inoltrato un report ai moderatori.
### Esecuzione:
1. Il moderatore effettua l'accesso ed entra nell'HUB delle segnalazioni.
2. Una nuova segnalazione è apparsa nella tabella dei report.
3. Dopo aver letto l'anteprima presentatagli in tale tabella l'utente decide di accettare il report, clicca quindi sul pulsante presente nella riga del report in questione.

Ora quella segnalazione sarà presente sulla tabella delle segnalazioni eccettate dal moderatore.

4. La segnalazione può essere quindi ora analizzata più approfonditamente. Il moderatore svolgerà il suo compito di analizzare i componenti ritenuti dannosi.
5. Ad analisi completata il moderatore può:
* [_in caso di effettiva risoluzione del problema_] tornare sulla pagina del report e segnarlo come completato. Questo rimuoverà quindi il report dall'hub.
* [_in caso di mancata risoluzione del problema_] tornare sulla pagina del report e declinare la richiesta. Questo riporterà il report nell'Hub generale delle segnalazioni in modo che un altro moderatore possa accettarlo.
***
## Scenario : Segnala utente o brano
### Pre-requisito
Per eseguire un report si deve essere Loggati come Ascoltatore o Musicista.
### Procedura :
1. Trovare nell'applicazione contenuto sgradevole o non in linea con le politiche dell'applicazione.
2. Cliccare sull'apposito link per aprire la schermata di segnalazione.
3. Inserire un titolo chiaro ed una descrizione esaustiva.
4. Inviare la segnalazione. Ora il report si troverà nell'HUB delle segnalazioni e potrà essere analizzato dai moderatori
