- Application root: [live-link](http://localhost:8080/CorsoSpringWeb/)
- Cartella risorse esterne: [link](https://drive.google.com/drive/u/1/folders/10lJAryI4obJZplE8NrYH3rujGT3Ejd1F)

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

# Navigazione

1 . **Home**

La pagina `/home` include un breve tutorial riguardante l'utilizzo dell'applicazione.

2 . **Login**

E' possibile accedere inserendo i dati di login tramite la pagina `/login`.

3 . **Profilo personale**

Il profilo di ogni utente, alla pagina `/profile`, permette di:

- Avviare la procedura di inserimento di un nuovo treno
- Visualizzare l'elenco dei treni di ogni utente

    3b . **Pannello di controllo**

    > Accessibile solo ad utenti con permessi di Amminiistratore.

    Il pannello di controllo, alla pagina `/admin`, permette di

    - Gestire tutti gli utenti registrati
    - Gestire tutti i treni inseriti
    - Gestire le correzioni di tutte le parole

4 . **Inserimento Treno**

Alla pagina `/insertTrain` è possibile inserire
- Sigla Treno;

> Sigle malformate generano un errore. Sarà necessario riscrivere correttamente la sigla.

- Paese associato al Treno;

> Nome di Nazione non individuato genera un errore.

3 . **Visualizzazione dettagli Treno**

Con l'inserimento di una sigla corretta è possibile visualizzare la struttura del treno nella pagina `/viewTrain`.

Viene visualizzata l'eventuale correzione della Nazione inserita con la rispettiva bandiera.



