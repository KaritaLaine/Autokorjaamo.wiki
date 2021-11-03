# Dokumentaatio
### Pohjan luominen
Aloitimme projektin aktivoimalla venvin ja asentamalla djangon [näiden](https://github.com/Raision-seudun-koulutuskuntayhtyma/django-projekti/wiki/Toinen-harjoitteluprojekti#ohjeita) ohjeiden mukaisesti.

### Näkymät ja linkkaaminen
Loin näkymät käyttämällä funktion parametrina `request`-komentoa, jota django käyttää tilan välittämiseen. Palautusarvona on käytetty `renderiä`, joka palauttaa html-näkymän.

```python
def etusivu(request):
    return render(request, 'etusivu.html')
```

Näkymien linkkaaminen on hoidettu urls.py-tiedostossa. Yhdistin tiedostoon aikaisemmat näkymät, eli views.py-tiedoston käyttämällä `import`-komentoa.

```python
from . import views

urlpatterns = [
    path('', views.etusivu, name='etusivu'), 
]
```

# HTML
### Header ja footer
Tallensin perusrakenteen erilliseen base.html-tiedostoon. Headerin sisältä löydämme `titlen`, eli sivun nimen, mikä on tässä tapauksessa Lahonen.

```html  
<header>
    <title>Lahonen</title>
</header>
```

Sen lisäksi headerissä on logo ja navigaatio. Footerista löytyy aukioloajat ja yhteystiedot.

Jotta header näkyisi jokaisella sivulla siten, ettei koodia tarvitse toistaa, olen määrittänyt `blockin 'body'` headerin ja footerin väliin.

```html   
<header> </header>
{% block body %}{% endblock %}
<footer> </footer>
```

Block voidaan täyttää esim. etusivu.html-tiedostossa, jonne header ja footer halutaan. `Extends-komentoa` käyttämällä valittu etusivu-tiedosto perii base.html:stä headerin ja footerin.

```html   
{% extends "base.html" %}
{% block body %}
    <body>
        <h1>Palaute</h1>
        <p> Tästä pitäs jatkaa.. </p>
    </body>
{% endblock %}
```

# CSS
### Yhdistäminen
`Load static` lataa staattisia tiedostoja, mitkä voivat olla esim. kuvia tai css-tiedostoja. Sen alapuolella linkkasin css-tiedoston html-tiedostoon `<link>`-tägin avulla.

```html  
<head>
    {% load static %}
    <link rel="stylesheet" href="{% static 'base.css'%}"> 
</head>   
```

