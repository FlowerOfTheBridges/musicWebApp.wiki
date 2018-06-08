# **STRUTTURA VIEW**

Una classe View è composta da due attributi:

*  _$smarty_ : oggetto che ricorre alle librerie smarty per inserire le variabili php nei file .tpl
*  _$check_ : array utilizzato nelle form per individuare gli errori. Ogni indice corrisponde ad un campo nella form 
	   ed ha associato un valore bool di base impostato a true. Se qualche campo di una form dovesse essere errato,
           tale valore verra' impostato a false. Nei template attivera'/disattivera' segnalazioni per l'utente.

Tali attributi sono contenuti nella classe _VObject_, che sarà ereditata dalle altre classi _View_. Gli indici dell'array _$check_ saranno definiti nei costruttori delle classi figlie. Un metodo della classe _VObject_ che sarà quindi comune a tutte le classi figlie è il metodo _showErrorPage()_, che in caso di azioni errate dell'utente mostrerà un messaggio di errore.

Una View si occupa dell'input-output e contiene in linea di massima i seguenti metodi:

* _showPage(EUser $user, ...) :_ visualizza una particolare pagina. Potrà contenere piu attributi a seconda delle esigenze, ma imprescendibile è la presenza dell'attributo $user, che indica l'utente che ha richiesto la pagina

* _createObject() :_ restituisce un oggetto Entity ed è costruito a partire dai campi di una form. 

* _validateForm(Entity $object) :_ restituisce true se la form che deve convalidare è corretta, permettendo così 
  di associare ad ogni eventuale errore un messaggio nel template (attraverso l'array $check). Ciò è possibile ricevendo
  come parametro l'oggetto _Entity_ da validare e richiamando i suoi metodi per la correttezza dei dati (del tipo _$object->validateAttribute()_ )

# **STRUTTURA CONTROLLER**

Un Controller implementa un particolare caso d'uso, ed avrà metodi pubblici pari alle funzionalità che tale caso d'uso offre. Ogni metodo pubblico,
a seconda del metodo utilizzato dalla richiesta HTTP del client (GET o POST) richiamerà un metodo privato differente. Con GET di norma sarà richiesta la visualizzazione di particolari dati, mentre con POST verranno caricati dati da parte dell'utente nell'applicazione.

```
static function funzionalita()
{
   (if metodo_http=='GET')
      Controller::metodo_get();
   (if metodo_http=='POST')
      Controller::metodo_post();
 }
```

_Controller::metodo_post()_ è utilizzato nelle FORM e segue di norma questo schema:

1. crea l'oggetto View associato al caso d'uso
2. l'oggetto View istanzia l'entity da caricare nell'applicazione attraverso i parametri forniti dall'utente.
3. se l'oggetto Entity e' coerente (tramite verifica del metodo validateForm(...) della View):
   * esegue la funzionalità (chiamate verso il db per il salvataggio dell'oggetto)
   * effettua il redirect verso una nuova pagina
4. altrimenti, se l'oggetto Entity presenta irregolarità, la view mostrerà di nuovo la form con gli errori in evidenza.

Esistono due Controller che non seguono lo schema appena descritto:

* **_CSession_**: questo Controller regola la sessione dell'utente. Presenta tre metodi:

   1. _startSession()_ Richiamato al termine dell'autenticazione o della registrazione, registra i parametri dell'utente nell'array $_SESSION.
   2. _getUserFromSession() : EUser_ Restituisce l'utente che ha una sessione attiva verso il server ed ha richiesto una pagina. Se tale utente ha effettivamente una sessione utente, verrà costruito un oggetto EListener o EMusician, altrimenti verrà ritornato un oggetto EGuest.
   3. _destroySession()_ Richiamato nel momento di logout, termina la sessione cancellandola dal server. 

Tale Controller è chiamato all'inizio di ogni metodo, per garantire la coerenza di dati ed evitare l'accesso a contenuti non autorizzati da parte di alcune categorie di utente.

* **_FrontController:_** questo Controller effettua un mapping tra l'URL di tipo RESTful dell'applicazione e i Controller. Un URL dell'applicazione ha la forma:

		`www.domain/controller/method/params`

Nello specifico:
1. Ricava da 'controller' una stringa del tipo 'CController'.
2. Se la classe esiste
   * Verifica che esiste un metodo all'interno della classe di nome 'method'
   * Se tale metodo esiste
      -  passa al metodo 'params'. Di norma params corrisponde ad un id che identifica una risorsa, o a coppie di valori.
