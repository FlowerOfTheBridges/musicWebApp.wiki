# **STRUTTURA LIVELLO ENTITY**

Lo strato entity dell'applicazione fornisce una modellazione delle risorse per i livelli View e Controller.
Inoltre fornisce un collegamento verso il database per salvare i dati dell'utente, poichè grazie alla classe Entity nominata  'EObject' si instaura una relazione tra gli identificativi del database e gli identificativi dell'URL presenti nello strato View.

Le classi create per la realizzazione dell'applicazione sono
- EObject : caratterizza un oggetto Entity a partire dal suo Id.
- EUser : contiene tutti gli attributi e metodi base che sono adoperati da tutte le tipologie di utente. Contiene metodi per impostare, ottenere, validare i suoi attributi.
- EUserInfo : pensata per contenere tutte le informazioni sull'utente che non sono necessarie in fase di autenticazione/registrazione/ricerca. Proprio per questo, estende la classe EObject avendo come id lo stesso identificativo dell'utente a cui appartengono.
- EListener : rappresenta l'utente base dell'applicazione. Puo' seguire altri utenti e, in caso di musicisti, puo' supportarli.
- EMusician : rappresenta una tipologia di utente piu' avanzata di quella di EListener (di cui infatti eredita i metodi). Un utente istanza di EMusician ha infatti un genere musicale, ricavato dalla lista di canzoni che egli stesso puo' caricare.
- EGuest : estende la classe padre EUser e implementa la tipologia di utente Guest.
- EModerator : estende la classe EUser e implementa la tipologia di utenti Moderator.
- ESupporter : mette in relazione un utente e il musicista che vuole seguire.
- ESupInfo : utilizzata da un EMusician per fornire agli altri utenti dell'applicazione le informazioni per supportarlo: tali informazioni riguardano il contributo e il periodo in cui versarlo e sono mantenuti in costanti.
- ESong : caratterizza le canzoni su cui si basa l'applicazione. Oltre a caratteristiche generali, quali nome artista e genere, la classe permette di impostare la visibilita' del brano in modo tale da proporlo a specifiche categorie di utenti. Inoltre, una canzone racchiude al suo interno anche i commenti lasciati dagli altri utenti.
- EMp3 : associata a ESong, contiene il file audio.
- EImg : gestisce l'immagine dell'utente.
- EFollower : fornisce un modello per il caso d'uso 'Segui Utente'. Un'istanza di tale classe mette in relazione un utente con un ulteriore utente, che ha deciso di seguirlo.
- EReport :  La classe EReport implementa le segnalazioni effettuate dall'utente. Come tale, avrà  un identificativo dell'utente che ha effettuato la segnalazione, l'id e il tipo dell'oggetto segnalato. Metodi specifici permetteranno, a partire da questi due ultimi attributi, di ricostruire l'oggetto Entity associato. Un ulteriore identificativo simboleggia il moderatore che in caso si e' fatto carico della segnalazione.
 
## DIAGRAMMA UML

[[images/UML_classi.JPG]]

## IMPLEMENTAZIONE

Ogni Entity, oltre ai metodi getter e setter, possiede dei metodi per attuare un primo controllo sull'integrità dei dati, ovvero verifica che i dati degli attributi siano inerenti e corretti. Inoltre, nel caso di Entity con più oggetti associati (ad esempio un musicista può detenere più canzoni) sono presenti dei metodi che ritornano tali oggetti. Infine  Entity che hanno come attributi altre Entity presentano metodi per il salvataggio e il recupero dal database di quest'ultime.

