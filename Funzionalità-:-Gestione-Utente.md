# Gestione Utente
La funzionalità **Gestione Utente** consente agli utenti dell'applicazione di essere registrati ad essa e usufruire così di servizi specifici. Un utente, in fase di registrazione, può essere infatti etichettato come : 
* **Listener**: è l'utente base. Può seguire altri utenti, supportare musicisti e ascoltare i brani presenti sull'applicazione, se dispone dei privilegi necessari.
* **Musician**: a differenza del Listener, può caricare canzoni e fornire informazioni sulle modalità con cui può essere supportato.

Tale funzionalità fornisce dunque metodi per registrarsi, autenticarsi ed avere un profilo pubblico all'interno dell'applicazione.

## Implementazione
L'organizzazione degli utenti, a livello software, è basata sulla distinzione delle categorie di utenti attraverso quattro classi:

- **EGuest**
- **EListener**
- **EMusician**
- **EModerator**

Tali classi erediteranno attributi e metodi della classe _EUser_, che sono:

- _nickname_ : il nome con cui l'utente sarà riconosciuto nell'applicazione
- _password_ : il codice con cui l'utente dovrà autenticarsi
- _mail_ : indirizzo mail utilizzato per eventuali comunicazioni 
- _userInfo_ : oggetto che contiene informazioni sull'utente (data di nascita, genere musicale, luogo)
- _img_: oggetto che contiene l'immagine del profilo utente

Il ruolo di un oggetto istanza di tali classi è quello di distinguere, attraverso il nome della classe, la tipologia di utente negli altri strati dell'architettura MVC.

Rispetto a:

* **CONTROLLER - VIEW** : l'istanza di una tipologia di utente consiste di distinguere quale funzionalità applicare o meno. Per esempio, la funzionalità di aggiunta di una canzone è ristretta ai soli utenti _EMusician_: se l'istanza dell'utente della sessione non è di EMusician, la View visualizzerà un
messaggio di errore. Ovvero:
```
	if(get_class($user)!=EMusician::class)
		$view->showError();
	else 
            fai funzionalità
```
In _View_ inoltre i template smarty distinguono tra le tipologie utente attraverso una stringa, che può essere:

1. _guest_
2. _musician_
3. _listener_
4. _moderator_

Un esempio può essere relativo alla ricerca avanzata, che è concessa a tutti gli utenti meno che i guest.

```
{if $uType!='guest'}
<a href='deepmusic/search/advanced/'>Ricerca avanzata</a>
{/if}
```

Dall'oggetto EUser passato come parametro al metodo View per la visualizzazione di una pagina, questa stringa viene ottenuta attraverso le seguenti funzioni php:

```
 			$type = lcfirst(  substr ( get_class($obj), 1 ) );
                                    ^        ^          ^
                                  prima    toglie    nome classe
  				 lettera    la E
				minuscola
```
A questo punto si assegna il tipo all'oggetto smarty tramite 
```
			$this->smarty->assign('uType', $type);
```
* **FOUNDATION - DATABASE** : Nel Database ogni utente viene salvato nella table users, in cui un campo type specifica la tipologia di utente. Può essere:

1. listener
2. musician
3. moderator

Tale scelta è motivata dal fatto che è più semplice mantenere i dati degli utenti in un'unica table, piuttosto che in table distinte per ogni tipologia: del resto, le differenze tra i vari utenti cominciano ad essere veramente influenti solo a livello applicativo.
Perciò in _Foundation_, attraverso il meccanismo di _Reflection_, si ricorre ad un'unica classe FUser che fornirà a FPersistantManager:

1. le query sql per il salvataggio/caricamento/modifica/cancellazione di utenti
2. il metodo bindValues per associare ad una query sql i valori di un oggetto figlio di EUser
3. il metodo createObjectFromRow per ricostruire a partire da una entry prelevata dal DB un oggetto figlio di EUser
 
Quando si tratta infatti di associare ad una query i valori di un oggetto, attraverso il metodo bindValues di FUser si effettua un procedimento analogo a quanto visto per i template, ovvero:
```
	$stmt->bindValue(':type', lcfirst(  substr ( get_class($obj), 1 ) ), PDO::PARAM_STRING);
                                    ^        ^          ^
                                  prima    toglie    nome classe
  				 lettera    la E
				minuscola
```

Viceversa, quando si richiede il caricamento di un utente, attraverso il valore contenuto nella colonna 'type' viene costruito il nome della classe Entity corrispondente alla tipologia di utente da istanziare. Infatti, nel metodo createObjectFromRow() di FUser, si effettua:
```
	$class = 'E'.ucfirst($row['type']);
	$user = new $class();
```

## Casi d'uso
### Scenario Registrazione
#### Pre-requisiti:
L'utente deve essere di tipo Guest (ciò è automatico se nessuna sessione è attiva sul client).
#### Scenario di Successo :
1. L'utente fornisce, nella pagina di registrazione, le credenziali con cui vorrà essere riconosciuto. Oltre a ciò, seleziona la tipologia di utente a cui appartiene.
2. Il sistema riceve i dati e verifica che i dati siano corretti.
3. Se tali dati, oltre ad essere corretti, sono anche unici (non esiste nessun utente con il nome inserito); allora il sistema provvederà a salvare i dati in persistenza.
4. Il sistema instaura una sessione verso il client, che sarà reindirizzato alla pagina principale dell'applicazione, con le funzionalità per l'utente registrato disponibili.

### Scenario Autenticazione
#### Pre-requisiti:
L'utente deve essere di tipo Guest (ciò è automatico se nessuna sessione è attiva sul client).
#### Scenario di Successo :
1. L'utente fornisce, nella pagina di accesso, le credenziali con cui vorrà essere riconosciuto. 
2. Il sistema riceve i dati e verifica che i dati siano corretti.
3. Se tali dati, oltre ad essere corretti, corrispondono ai dati effettivi in persistenza.
4. Se l'autenticazione ha successo, il sistema instaura una sessione verso il client, che sarà quindi reindirizzato alla pagina principale dell'applicazione, con le funzionalità per l'utente registrato disponibili.

### Scenario Profilo
#### Pre-requisiti:
L'utente deve essere autenticato e deve avere una sessione attiva sul sito.
#### Scenario di Successo :
1. L'utente richiede la pagina del profilo attraverso l'apposito bottone sulla navbar. 
2. Il sistema riceve la richiesta e ne verifica la validità.
3. Il sistema fornirà la pagina del profilo relativa all'utente della sessione attiva.