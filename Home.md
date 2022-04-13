- Application root: [live-link](http://localhost:8080/CorsoSpringWeb/)
- Cartella risorse esterne: [link](https://drive.google.com/drive/u/1/folders/10lJAryI4obJZplE8NrYH3rujGT3Ejd1F)

# Navigazione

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

# Funzionalità

## Creazione nuovo treno
Ogni utente può creare un nuovo Treno tramite l'inserimento di una sigla e della relativa Nazione.

## Correzione inserimento Paese

L'inserimento di un Paese prevede un controllo del testo inserito effettuando un confronto

1. con il nome delle nazioni presenti nel dizionario
2. calcolando la distanza/differenza rispetto alo nome delle Nazioni presenti nel dizionario

al termine di queste valutazioni i possibili stati sono:

 - **EXACT**: Un inserimento corretto visualizza il Paese nella pagina "Visualizzazione dettagli Treno"

 - **MATCH**: se viene trovata una possibile corrispondenza per una correzione del Paese inserito, questa viene proposta nella pagina "Visualizzazione dettagli Treno"
   - Viene considerata valida la correzione di una parola con distanza minore(/uguale) di 2;
   - Proseguire nell'inserimento del Treno salva la correzione come validata

 - **MISSING**: Se non viene trovata alcuna corrispondenza nel Dizionario viene visualizzato un messaggio (alert)

