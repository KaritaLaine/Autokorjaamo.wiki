# PostgreSQL tietokannan luonti

## Uusi käyttäjä ja tietokannan luonti
Uuden käyttäjän ja tietokannan luomiseen ohjeet läytyvät [täältä.](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/wiki/PostgreSQL#postgresql-ja-django)

### Tiedot tähän projektiin
Käyttäjä: `application `

Salasana: `Q2werty`

Tietokannan nimi:`autokorjaamo`

## Editorissa tehtävät muutokset
1. Asenna psycopg2-ajuri Django-projektin virtuaaliympäristöön. HUOM! Varmista, että virtuaaliympäristö on aktiivinen eli (venv) näkyy komentokehotteen rivillä.

`pip install psycopg2`

2. Poista tai nimeä uudelleen vanha sqlite3- tietokanta projektista ja suorita migraatiot uudestaan.

`python manage.py migrate `

3. Luo uusi superuser.

`python manage.py createsuperuser`

Käyttäjä: `autokorjaamo`

Salasana: `salasana1`


