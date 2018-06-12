La funzionalità **Seguire Utenti** consente agli utenti registrati all'applicazione di seguire altri utenti per accedere più facilmente al loro profilo. Un profilo utente avrà infatti una lista di utenti seguiti e una lista di utenti che lo stanno seguendo. Quest'ultima categoria di utenti verrà d'ora in poi definita come follower.

## Implementazione

Una classe Entity dedicata, EFollower, metterà in relazione i due utenti da seguire attraverso i seguenti attributi
* _$user_ : istanza di EUser che indica l'utente seguito dal follower.
* _$follower_ : istanza di EUser che indica l'utente che effettua l'operazione di following.

e conterrà i seguenti metodi: 
* _isValid()_ : verifica che l'operazione sia valida, ovvero verifica che un utente non stia seguendo se stesso.
* _exists()_ : verifica che tale associazione sia presente o meno nel database.

Le informazioni sul follow tra utenti saranno mantenute nel database in una table apposita, di nome _followers_, che avrà i seguenti attributi (entrambi **primary foreign key**)
* id_utente
* id_follower

e che nella classe Foundation avrà solamente metodi per il salvataggio, rimozione e verifica di un'associazione tra utenti.
Tale funzionalità incide in particolare:
* sulla visualizzazione di un profilo utente. Nella visualizzazione di un profilo utente, infatti, sarà necessario passare come parametro al metodo _showProfile_ di _VUser_ un attributo booleano; che denota se l'utente della sessione sta seguendo l'utente del profilo richiesto.
* sui metodi Foundation relativi all'utente. Ovvero, in FUser saranno inclusi due metodi, _loadFollowers_ e _loadFollowing_, che restituiscono stringhe contenenti query sql per il caricamento di una lista di utenti seguiti/che seguono. Tali metodi sono stati inclusi in FUser poichè queste query restituiscono un array di _EUser_.
 
## Scenario Segui
### Pre-requisito:
L'utente non deve essere di tipo Guest.
### Scenario di successo:
1. L'utente visita per qualche motivo la pagina dell'utente che vorrà seguire.
2. Se effettivamente l'utente non è seguito, il sistema includerà nella pagina un bottone che contiene un link per l'operazione di 'Follow'.
3. L'utente invia la richiesta al sistema. Il sistema costruisce un oggetto EFollower, ne verifica la correttezza e salva l'associazione tra i due utenti nella table followers.
4. Se l'operazione ha avuto successo, l'utente verrà reindirizzato alla stessa pagina.

## Scenario Smetti-Di-Seguire
### Pre-requisito:
L'utente non deve essere di tipo Guest.
### Scenario di successo:
1. L'utente visita per qualche motivo la pagina dell'utente che non vuole più seguire.
2. Se effettivamente l'utente è seguito, il sistema includerà nella pagina un bottone che contiene un link per l'operazione di 'unFollow'.
3. L'utente invia la richiesta al sistema. Il sistema costruisce un oggetto EFollower, verifica che l'esistenza dell'associazione tra i due utenti sia effettivamente presente e la rimuove dal database.
4. Se l'operazione ha avuto successo, l'utente verrà reindirizzato alla stessa pagina.