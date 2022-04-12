# Progetto Web - Gruppo B

Root link: [live-link](http://localhost:8080/CorsoSpringWeb/)

Cartella risorse esterne: [link](https://drive.google.com/drive/u/1/folders/10lJAryI4obJZplE8NrYH3rujGT3Ejd1F)


## Funzionalità

1 . **Login**
E' possibile accedere ed ottenere una sessione inserendo qualsiasi valore nei campi "username" e "password".

2 . **Profilo personale**
- Elenco Treni creati per ogni utente.
- Pulsante "aggiungi Treno"

2 . **Inserimento Treno**

- inserimento sigla Treno;

  La composizione di una sigla prevista è:
  + L : Locomotiva
  + P : Vagone Passeggeri
  + R : Vagone Ristorante
  + C : Vagone Cargo

> Sigle malformate generano un errore. Sarà necessario riscrivere correttamente la sigla.

- inserimento Paese associato al Treno;

> Nome di Nazione non individuato genera un errore.

3 . **Visualizzazione dettagli Treno**
Con l'inserimento di una sigla corretta è possibile visualizzare la struttura del treno.
Viene visualizzata la bandiera del paese inserito (se necessario correggendo l'input dell'utente)

## Correzione inserimento Paese
L'inserimento di un Paese prevede un controllo del testo inserito:

 - **CORRETTO**: Un inserimento corretto visualizza il Paese nella pagina "Visualizzazione dettagli Treno"

 - **MATCH**: se viene trovata una possibile corrispondenza per una correzione del Paese inserito, questa viene proposta nella pagina "Visualizzazione dettagli Treno"
   - Viene considerata valida la correzione di una parola con distanza minore(/uguale) di 2;
   - Proseguire nell'inserimento del Treno salva la correzione come validata

 - **MISSING**: Se non viene trovata alcuna corrispondenza nel Dizionario viene visualizzato un messaggio (alert)

