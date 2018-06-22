# **STRUTTURA LIVELLO FOUNDATION**

Lo strato Foundation si occupa del salvataggio in maniera persistente di dati applicativi. Ciò significa:
* ricavare da un oggetto Entity valori da inserire in una query SQL.
* ricavare da una tupla del DB un oggetto Entity.

Questa comunicazione avviene all'interno della classe FPersistantManager, il cui unico attributo è $db, un'istanza PDO di una connessione verso il dbms in cui sono mantenute le table dell'applicazione. Presenta i seguenti metodi:
* _store(Entity $object)_ : riceve un oggetto Entity e lo salva nel DB.
* _load(string $className, int $id, string $target = null) _: restituisce, a partire da un id e il nome della classe, un oggetto Entity (se esiste). Un parametro opzionale, contenuto nella classe FTarget, specifica caricamenti di più oggetti Entity in un array secondo criteri specifici.
* _update(Entity $object)_ : riceve un oggetto Entity e aggiorna, se esiste, la sua tupla nel db con i nuovi valori.
* _remove(string $className, int $id)_ : dato il nome della classe e un id, elimina l'oggetto dal DB (se esiste).
* _exists(string $className, string $target = null, $value1, $value2 = null)_ : restituisce, a partire dal nome della classe e dal nome del campo di cui si vuole verificare l'esistenza, un id associato all'oggetto nel DB. Oltre ad un valore, può essere necessario specificarne anche un secondo nel momento in cui tale oggetto è definito univocamente con due valori.

FPersistantManager riesce a distinguere tra le varie istanze di classi grazie al meccanismo di **reflection**. Considerando la funzione store:
```
 function load(string $class, int $id, string $target=NULL)
    {
        $sql='';
        
        if ( class_exists( $class ) ) // si verifica che l'oggetto Entity esista
        {
            $resource = substr($class,1); // si ricava il nome della risorsa corrispondente all'oggetto Entity
            $foundClass = 'F'.$resource; // si ricava il nome della corrispettiva classe Foundation
            
            if($target) // se il target e' specificato
                $method = 'load'.$target; // il metodo sarà loadTarget
            else 
                $method = 'load'.$resource; // altrimenti coinciderà con il nome della risorsa
            
            if(method_exists($foundClass, $method)) // se il metodo esiste si esegue
                $sql = $foundClass::$method();  
        }
        
        if($sql) // se la stringa sql è stata definita, si esegue la load
            return $this->execLoad($class, $id, $sql, $target);
        else return NULL;
    }
```
La funzione dal nome della classe Entity ricava il nome della corrispettiva classe Foundation e prova ad eseguire il metodo. Una classe Foundation è dotata dei segunti metodi:
* _loadObject, storeObject, updateObject, removeObject_ : metodi per le operazione crud (create-read-update-delete), restituiscono una stringa sql.
* _bindValues_ : associa ad ogni valore della Entity il corretto campo della query.
* _createObjectFromRow_ : da una tupla del DB costruisce un oggetto Entity.
* funzioni per l'esistenza in base a particolari specifiche e caricamento di collezioni di oggetti in base a particolari parametri. Ritornano una stringa SQL.

# RELAZIONE TRA LE VARIE ENTITA'

[[images/Diagramma_ER.JPG]]

# **PRECISAZIONE SUI PARAMETRI $className E $target**
I parametri _$className_ e _$target_ non sono casuali e sono scelti in base ai seguenti criteri:
* _$className_ : è il nome della classe della Entity di cui utilizzare l'analoga classe Foundation. Tale stringa è ottenuta attraverso l'espressione `EClass::class`.
* _$target_ : deve essere una costante contenuta in FTarget. La classe FTarget contiene stringhe da utilizzare come parametro per FPersistantManager affinchè, in funzionalita come load o exists, si possano specificare i tipi di query che si vogliono utilizzare per una data classe. In particolare:
    - EUser supporta: _EXISTS_NICKNAME_, _EXISTS_MAIL_, _EXISTS_USER_
    - ESong supporta: _EXISTS_SONG_, _LOAD_MUSICIAN_SONG_
    - EFollower supporta **necessariamente**: _LOAD_FOLLOWERS_, _LOAD_FOLLOWING_, _EXISTS_FOLLOWER_
    - ESupporter supporta **necessariamente**: _LOAD_SUPPORTERS_, _LOAD_SUPPORTING_, _EXISTS_SUPPORTER_