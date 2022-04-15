# Modello di Persistenza

* [Modello Persistenza](https://drive.google.com/file/d/1-oBZGsv-qVZuJNLKeq3lg9ZYjY5R829u/view?usp=sharing)
* [File SQL](https://drive.google.com/file/d/1iIoNGfsaSiBYRvR0tvAX5oZOnYvIB34x/view?usp=sharing)

## Tabella "**countries**"

* **`country`**  : VARCHAR() [PK]

## Tabella "**users**"

* **`username`** : VARCHAR() [PK]
* `password`     : VARCHAR() [NN]

> Nota: la lunghezza per ora è 10. Teoricamente sul db non si salvano le password in chiaro ma per ora è stata fatta una semplificazione

## Tabella "**trains**"

* **`id`**: INTEGER [PK]
* _`owner_username`_ : VARCHAR() [FK @ users.username]
* _`build_country`_  : VARCHAR() [FK @ countries.country]
* `sigla`              : VARCHAR()

## Tabella "**searches**"

* **`search`**          : VARCHAR() [PK] (testo ricerca)
* _`standard_country`_  : VARCHAR() [FK @ countries.country] (soluzione corretta al testo della ricerca)
* `method`              : VARCHAR() [NN] (metodo utilizzato per la corrispondenza)
* `insert_data`         : DATE [NN] (data inserimento)

# DAO