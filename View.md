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
  di associare ad ogni eventuale errore un messaggio nel template (attraverso l'array $check). Ciò è possibile ricevendo come parametro l'oggetto _Entity_ da validare e richiamando i suoi metodi per la correttezza dei dati (del tipo _$object->validateAttribute()_ )