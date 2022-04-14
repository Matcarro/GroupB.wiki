# Modello di Persistenza
* [Modello Persistenza](https://drive.google.com/file/d/1-oBZGsv-qVZuJNLKeq3lg9ZYjY5R829u/view?usp=sharing)
* [File SQL](https://drive.google.com/file/d/1iIoNGfsaSiBYRvR0tvAX5oZOnYvIB34x/view?usp=sharing)

# Tabella "countries"
Contiene un unico campo:
* country: **primary key** di tipo varchar

# Tabella "users"

* username: varchar **primary key**
* password: varchar (nota: la lunghezza per ora è 10. teoricamente sul db non si salvano le password in chiaro ma per ora è stata fatta una semplificazione)

# Tabella "trains"

* id: campo intero **primary key**
* owner_username: **foreign key** che punta alla primary key di 'users'
* build_country: **foreign key** che punta alla primary key di 'countries'; indica la nazione di costruzione
* sigla: varchar

# Tabella "searches"

* search: valore della ricerca che corrisponde alla nazione standard, **primary key**
* standard_country: **foreign key** che punta alla primary di key di 'countries'
* method: varchar che specifica il metodo utilizzato per la corrispondenza (es: levenshtein, manual, contains)
* insert_data: tipo date, data dell'inserimento della search

#DAO

*