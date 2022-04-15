# Modello di Persistenza

* [Modello Persistenza](https://drive.google.com/file/d/1-oBZGsv-qVZuJNLKeq3lg9ZYjY5R829u/view?usp=sharing)
* [File SQL](https://drive.google.com/file/d/1iIoNGfsaSiBYRvR0tvAX5oZOnYvIB34x/view?usp=sharing)


## Tabella "countries"
Contiene un unico campo:
* **country**: varchar [PK]

## Tabella "users"

* **username**: varchar [PK]
* password: /t varchar [NN]

> Nota: la lunghezza per ora è 10. Teoricamente sul db non si salvano le password in chiaro ma per ora è stata fatta una semplificazione

## Tabella "trains"

* **id**: campo intero [PK]
* _owner_username_: **foreign key** [FK@'users']
* _build_country_: **foreign key** [FK@'countries']
* sigla: varchar

## Tabella "searches"

* **search**: varchar [PK] (valore della ricerca che corrisponde alla nazione standard)
* _standard_country_: varchar [FK@'countries'] che punta alla primary di key di 'countries'
* method: varchar [NN] (specifica il metodo utilizzato per la corrispondenza, es: levenshtein, manual, contains)
* insert_data: date [NN] (data dell'inserimento della search)

# DAO