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

 - **Nazione inserita correttamente** : La Nazione viene mostrata nella pagina di riepilogo
 - **Trovata correzione per la Nazione inserita** : La correzione viene suggerita nella pagina di riepilogo
 - **Nessuna corrispondenza trovata per la Nazione inserita** : Viene segnalato un errore nella pagina di riepilogo

Il sistema di correzione testuale per la correzione dei nomi della nazioni implementa:

 + Confronto iniziale con eventuali correzioni già validate
 + Catena d'esecuzione di algoritmi per il calcolo della distanza
   + Sistema di votazione per la migliore corrispondenza individuata, permette di salvare le relative statistiche nel DB
 + Possibilità di validazione manuale nei casi di corrispondenze salvate tramite algoritmo, permette l'aggiunta di correzioni suggerite 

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



