Abbiamo individuato come tracker un fornitore gratuito di redmine (hostedredmine.com)

# Compilazione di un nuovo ticket

Le regole per la creazione dei ticket:

* Per tutte le categorie tranne pianificazione creare 1 ticket per 1 problema evitando ticket tipo: riassunto problemi con una sfilza di roba dentro.
* Stabilire la categoria del ticket (in automatico lo assegnerà a chi è in capo a quella categoria)
* Stabilire un assegnatario se diverso dal gestore della categoria
* Stabilire un titolo significativo da cui si capisca quale è il problema
* Inserire la versione o, se ancora da pianificare, lasciare vuoto
* Allegare eventuali screenshot (in caso di cross-browsing bug) o file necessari
* Inserire una descrizione chiara comprensiva di:

  * Un link dove è possibile vedere il comportamento incriminato
  * La serie di azioni da eseguire per riprodurre il problema (ad es: clicko su contatti, compilo il form e spingo annulla)
* Inserire la priorità seguendo queste regole:

  * Immediate: Grave malfunzionamento del sito online che ne pregiudica la fruibilità in maniera grave (pagine rotte, gente che muore ed esplosioni atomiche)
  * Urgent: Nuova feature di altissima rilevanza da sviluppare il prima possibile o bug che pregiudica la fruibilità del sito online (pagine mezze rotte, gente in fin di vita ed esplosioni di C-4)
  * Hight: Nuova feature di medio/alta rilevanza da sviluppare o bug che non pregiudica la fruibilità del sito (pagine con un errore grave, gente ferita gravemente ed esplosioni di dinamite)
  * Normal: Nuova feature di medio/bassa rilevanza da sviluppare quando possibile o bug minore (pagine con un errorino, gente ferita ed esplosioni di magnum)
  * Low: proposte, discussioni e feature minori (pagine con una imperfezione, sbucciature sulle ginocchia e miniciccioli)

# Workflow del ticket:
 * I ticket nascono con stato **New**
 * Chi si mette al lavoro su un ticket se lo assegna (cambia lo stato in **Assigned** e, se non era assegnato a lui se lo assegna) in questo modo evitiamo, non sapendolo, di lavorare in due sulla stessa cosa
 * Ogni volta che si fanno processi di cui può essere significativo tenere traccia vengono annotati sul ticket
 * Una volta implementata la soluzione si spiega cosa/come si è fatto e si mette in stato **Resolved**. Se è una cosa che non necessita un deploy su produzione si salta il punto seguente e si gira direttamente a chi l'ha aperto, diversamente
 * Quando si fa un rilascio su produzione chi lo fa si passa tutti i ticket **Resolved** e li riassegna a chi ha aperto il ticket (senza cambiare lo stato) per una seconda verifica
 * Chi ha segnalato inizialmente il problema verifica che tutto funzioni come si aspetta e setta lo stato del ticket a **Closed**, se invece ancora qualcosa non funziona, lo rimette in stato **New** e lo gira a chi ci ha lavorato eventualmente alzando la priorità se l'errore (ora su produzione) merita attenzione immediata