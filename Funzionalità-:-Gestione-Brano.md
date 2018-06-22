-# **GESTIONE BRANO**
-La funzionalità **Gestione Brano** definisce il modo in cui i brani sono trattati all'interno dell'applicazione. Tali brani sono caricati da un musicista, e possono essere modificati/rimossi solamente da lui (o da un moderatore, nel caso in cui contengano contenuti inappropriati). È così possibile individuare le seguenti entità:
**Canzone:** composta da nome, genere musicale e file audio. Contiene informazioni sulla visibilità, ovvero le categorie di utente che possono accedervi e visualizzarne il contenuto. Si può scegliere, infatti, se far visualizzare le canzoni a tutte le tipologie o solo ad alcune.
**Musician:** tipologia di utente che crea, visualizza, modifica e rimuove la canzone.
**Moderator:** tipologia di utente che visualizza, modifica e rimuove la canzone.
**Guest, Listener:** tipologia di utente che visualizza la canzone.

## Implementazione

-Dalla descrizione del paragrafo precedente è possibile individuare le classi che definiscono il problema e la relazione tra di loro.

[[images/gestione_brano.png]]

Un generico utente, che nel progetto sarà individuato dalla classe _EUser_, avrà differenti classi che erediteranno i suoi metodi e corrisponderanno ad una singola tipologia di utente. In relazione a questa funzionalità, è sufficiente che tali classi siano presenti solo concettualmente affinchè il sistema possa distinguere l'utente a seconda del tipo di istanza che rappresenta.
Un brano è caratterizzato dalla classe _ESong_, che è contraddistinta dai seguenti attributi:
- _$name_ : stringa contenente il nome della canzone
-_$genre_ : stringa contenente il genere musicale della canzone
-_$musician_: oggetto _EMusician_ contenente l'artista della canzone. 
-_$forall_ , _$registered_ , _$supporters_ : attributi booleani che denotano la visibilità della canzone.
-_$mp3_ : oggetto _EMp3_ contenente informazioni sul brano. La classe _EMp3_ è contraddistinta dai byte contenuti nel file, il suo mime type e la dimensione del brano stesso.

Per la persistenza ogni utente è salvato in un'unica table, in cui il tipo è distinto da un attributo **type**, concettualmente di tipo stringa e implementato come un set di valori prestabiliti. I brani invece saranno salvati in una table distinta, in cui l'id dell'utente musicista associato ad essa funge da **foreign key**.
La validità dell'associazione (ovvero che l'autore della canzone sia effettivamente un musicista) è gestita quindi nel livello applicativo.

[[images/gestione_brano_db.png]]

## Scenario "Carica Brano":

-###  **Pre-requisito:**
L'utente deve essere loggato e deve essere di tipo musicista.

###  **Scenario di successo:**
-1. L'utente chiede al sistema di caricare un brano
-2. Il sistema trasmette una form all'utente.
-3. L'utente compila la form con i seguenti dati:
	- Nome Brano.
	- Genere Musicale.
	- Visibilità. Può essere relativa a tutti gli utenti, ai soli utenti registrati o ai soli utenti che supportano l'utente.
	- Locazione file .mp3 
-4. Il sistema riceve i dati e verifica che la richiesta dell'utente sia lecita (ovvero deve essere un Musicista).
-5. In caso affermativo il sistema costruisce un oggetto ESong a partire dai dati contenuti nell'array $_POST. Se il file è specificato, crea un oggetto EMp3 e lo associa al brano.
-6. Il sistema verifica la validità dell'oggetto ESong. Se è valido, associa come autore del brano l'utente che sta effettuando il caricamento e salva nel database sia le informazioni del brano che il file audio. 
-7. L'utente riceve un messaggio di successo/insuccesso.

## Scenario "Modifica Brano":

### **Pre-requisito:**
L'utente deve essere proprietario del brano o di tipo Moderatore.

-###  **Scenario di successo:**
-1. L'utente chiede al sistema di modificare un brano
-2. Il sistema trasmette una form all'utente.
-3. L'utente compila la form con i seguenti dati:
	- Nome Brano.
	- Genere Musicale.
	- Visibilità. Oltre ai casi del precedente caso d'uso, è presente un'ulteriore opzione che nasconde il brano a tutti gli utenti
-4. Il sistema riceve i dati e, se la loro validità è confermata, costruisce un oggetto ESong e lo modifica nel database.

-5. L'utente riceve un messaggio di successo/insuccesso.


-## Scenario "Rimuovi Brano":

-### **Pre-requisito:**
-L'utente deve essere proprietario del brano o di tipo Moderatore.

-###  **Scenario di successo:**
-1. L'utente chiede al sistema di rimuovere un brano.
-2. Il sistema verifica se la richiesta dell'utente è lecita (è un moderatore o l'autore del brano).
-3. Se la richiesta dell'utente è lecita, invia all'utente una form dove chiede se vuole confermare la decisione.
-3. Se l'utente decide di rimuovere il brano, il sistema riceve la richiesta, ne verifica la validità e rimuove il brano scelto.
## Scenario "Scarica brano" : 
### **Pre-requisito:**
-L'utente deve essere supporter del musicista a cui appartiene il brano.
### **Esecuzione :**
-L'utente, soddisfatto il prerequisito, potrà scaricare il brano desiderato sul proprio terminale.
   
17  Funzionalità-:-Gestione-Profilo-Utente.md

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
-1. L'utente deve essere di tipo ascoltatore o musicista.
### Esecuzione : 
-1. Dopo aver fatto il log-in, quando l'utente si trova sul proprio profilo sarà presente il link per la modifica delle informazioni.
-2. Cliccato il suddetto link all'utente verrà mostrata una form da riempire con le informazioni desiderate.
-3. Completate le modifiche, l'utente cliccherà il pulsante Submit per salvare le modifiche, oppure abbandonerà la pagina per annullare le modifiche.