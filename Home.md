## Funzionalità
[Raccolta risorse aggiuntive](https://drive.google.com/drive/u/1/folders/10lJAryI4obJZplE8NrYH3rujGT3Ejd1F)

### Login
E' possibile accedere ed ottenere una sessione inserendo qualsiasi valore nei campi "username" e "password".

### Inserimento Treno
E' possibile inserire un treno tramite una sigla.
La composizione di una sigla prevista è:
+ L : Locomotiva
+ P : Vagone Passeggeri
+ R : Vagone Ristorante
+ C : Vagone Cargo

### Visualizzazione dettagli Treno
Con l'inserimento di una sigla (corretta) è possibile visualizzare la struttura del treno.
Viene visualizzata la bandiera del paese inserito (se necessario correggendo l'input dell'utente)

## Architettura
+ SpringMVC
+ Hibernate

## Struttura package
* com
  * course
    * controller
    * model
    * dao
    * exceptions
