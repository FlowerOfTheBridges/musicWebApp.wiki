La funzionalità **Gestione Supporto** consente agli utenti registrati all'applicazione di supportare quei musicisti che più preferiscono donando un quantitativo in denaro per un periodo di tempo prefissato.
La funzione è scissa in due scenari, dipendenti dal tipo di utente e dal caso in cui si decida di supportare o essere supportati:
 *  scenario Supporter;
 *  scenario Supporting;

Come per la funzionalità **Seguire Utente**, un profilo utente avrà una lista di utenti supportati e una lista di utenti che lo stanno supportando (quest'ultima presente solo nel caso in cui l'utente sia loggato come Musicista).


# Implementazione

Due classi Entity dedicate, ESupInfo e ESupporter, sono dedicate a tale funzionalità.

_**ESupInfo**_, legata all'entità EMusician, sarà dedicata a elaborare principalmente le info di un supporto attraverso i seguenti attributi

* _$contribute_ :  il contributo da versare.
* _$period_ :  il periodo in cui la sottoscrizione e' valida e non va rinnovata.

E conterrà i seguenti metodi

* _validateContribute()_ :  Verifica che il contributo sia valido. L'attributo $contribute e' considerato valido se i valori del contributo corrispondono con delle costanti già definite.
* _validatePeriod()_ :  Verifica che il periodo sia valido. L'attributo $period e' considerato valido se i valori del periodo corrispondono con delle costanti già definite.

Le informazioni sul supporto degli utenti saranno mantenute nel database in una table apposita, di nome support_info, che avrà i seguenti attributi

* id_artist
* period
* contribute

e che nella classe Foundation avrà solamente metodi per il caricamento, il salvataggio e l'aggiornamento.
Un oggetto ESupInfo verrà associato ad un istanza di EMusician nel momento in cui un utente musicista viene creato per la prima volta.
_**ESupporter**_ metterà in relazione i due utenti attraverso i seguenti attributi

* _$artist_ :  EMusician che denota il musicista che si sta supportando.
* _$support_ :  EUser che denota l'utente che effettua l'operazione di supporto.
* _$expirationData_ :  la data di scadenza del supporto.

E conterrà i seguenti metodi

* _makeExpirationDateFromPeriod(int $days)_ :  Costruisce la data di scadenza sommando alla data attuale il numero di giorni passati alla funzione.
* _isValid()_ : Verifica che il supporto tra i due utenti sia valido, ovvero che un utente non sia supportando se stesso.
* _exists()_ :  Verifica se il supporto tra i due utenti esista già.


e che nella classe Foundation avrà solamente metodi per il caricamento, il salvataggio e l'aggiornamento e verifica di un'associazione tra utenti. Tale funzionalità incide in particolare:

* sulla visualizzazione di un profilo utente. Nella visualizzazione di un profilo utente, infatti, sarà necessario passare come parametro al metodo showProfile di VUser un attributo booleano; che denota se l'utente della sessione sta supportando  l'utente del profilo richiesto.

* sui metodi Foundation relativi all'utente. Ovvero, in FUser saranno inclusi due metodi, loadSupporters e loadSupporting, che restituiscono stringhe contenenti query sql per il caricamento di una lista di utenti supportati/che supportano. Tali metodi sono stati inclusi in FUser poichè queste query restituiscono un array di EUser.

# Scenario Supporter

## Pre-requisiti:
1. L'utente non deve essere di tipo Guest.
2. L'utente deve accedere alla pagina del musicista che intende supportare.

## Scenario di successo
1. Se l'utente non supporta ancora il musicista, il sistema includerà nella pagina un bottone che contiene un link per l'operazione di 'Support'.
2. L'utente invia la richiesta al sistema che lo indirizzerà a una pagina dove compaiono nome artista, contributo da versare, periodo e due bottoni per accettare o meno.
3. L'utente invia la richiesta al sistema. Il sistema verifica la correttezza e salva l'associazione tra i due utenti nella table supporter.
4. Se l'operazione ha avuto successo, l'utente verrà reindirizzato alla pagina precedente e il sistema cambierà il bottone in "UnSupport" ed aggiungerà l'utente supportato alla lista dei Supporting presente nella propria pagina profilo.

# Scenario UnSupporter

## Pre-requisiti:
1. L'utente non deve essere di tipo Guest.
2. L'utente deve accedere alla pagina del musicista che intende supportare.

## Scenario di successo
1. Se l'utente supporta il musicista, il sistema includerà nella pagina un bottone che contiene un link per l'operazione di 'UnSupport'.
2. L'utente invia la richiesta al sistema. Il sistema verifica la correttezza e rimuove l'associazione tra i due utenti nella table supporter.
3. Se l'operazione ha avuto successo, il sistema cambierà il bottone in "Support" ed rimuoverà l'utente supportato dalla lista dei Supporting presente nella propria pagina profilo.

# Scenario Supporting

## Pre-requisiti:

1. L'utente deve essere di tipo Musicista.
2. L'utente deve accedere alla propria pagina profilo.

## Scenario di successo
1. Il sistema visualizzerà nella pagina profilo dell'utente un link che lo indirizzerà su un'altra pagina contenente la form da compilare. (Al primo accesso la form sarà trovata già settata con parametri iniziali di default) 
2.  Il sistema riceve i dati, verifica che la richiesta dell'utente sia lecita e salva nel database le nuove informazioni relative all'utente.
3. Se l'operazione ha avuto successo, il sistema ricaricherà la pagina aggiornata.

