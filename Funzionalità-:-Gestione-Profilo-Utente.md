# **Gestione Profilo**
Le funzioni di **Gestione profilo** consentono di modificare o cancellare le informazioni relative agli utenti.
Tali informazioni comprendono nome, cognome, data e luogo di nascita ed una breve descrizione.
Sono di pubblica visione, ma solo l'utente a cui sono riferite può modificarle.
Tali informazioni sono contenute nel profilo utente sulla barra laterale sinistra.
### Implementazione
Al livello Entity le informazioni utente e l'immagine del profilo sono due attributi della classe EUser, contenuti rispettivamente nelle classi EInfoUtente ed EImg.
Durante l'implementazione dei controllori e delle viste si è deciso di collassare la gestione di queste due entità in un'unico controllore ed un'unica vista, questo perchè non sarà mai possibile per l'utente gestire immagine e informazioni utente in modo distinto e per velocizzare la scrittura del codice nella fase finale del progetto.

## Scenario : Modifica Informazioni Utente
### Pre-Requisito : 
1. L'utente deve essere di tipo ascoltatore o musicista.
### Esecuzione : 
1. Dopo aver fatto il log-in, quando l'utente si trova sul proprio profilo sarà presente il link per la modifica delle informazioni.
2. Cliccato il suddetto link all'utente verrà mostrata una form da riempire con le informazioni desiderate.
3. Completate le modifiche, l'utente cliccherà il pulsante Submit per salvare le modifiche, oppure abbandonerà la pagina per annullare le modifiche.

