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
        <h1>Etusivu</h1>
    </body>
{% endblock %}
```

## Yhteystietosivu
### Kartta
Käytin [tätä](https://www.embedgooglemap.net/) sivua liittääkseni Google Maps -näkymän yhteystietosivuun. Asetin itse paikan ja sopivan koon elementille, jonka jälkeen sivu loi automaattisesti tarvittavan html- ja css-koodin.

![Kartan luominen](https://i.imgur.com/IlxIQGu.png)

## Etusivu
### Kuvakaruselli
Käytin [tätä](https://www.w3schools.com/howto/howto_js_slideshow.asp) tutoriaalia kuvakarusellin pohjana. Tätä kautta pääsi myös käyttämään JavaScriptiä.

![Kuvakaruselli](https://i.imgur.com/64zWwQ3.png)

Alempana näkyy HTML-napit, joita painaessa suoritetaan `lisays`-komento.

```HTML
    <a class="prev" onclick="lisays(-1)">&#10094;</a>
    <a class="next" onclick="lisays(1)">&#10095;</a>
```

Tällöin `kuvaIndeksi` lisääntyy tai vähentyy sen mukaan, onko painetun napin `lisays` -1 vai 1.

```JavaScript  
var kuvaIndeksi = 1;
naytaNakymat(kuvaIndeksi);
    
function lisays(n) {
        naytaNakymat(kuvaIndeksi = kuvaIndeksi + n);
    }
```

Sen jälkeen muuttujaan `slides` tallenetaan jokainen class-elementti, jonka nimi on `mySlides`. 

``` JavaScript
function naytaNakymat(n) {
        var slides = document.getElementsByClassName("mySlides");
```

`Slides`-muuttujan sisällä olevien elementtien, eli kuvien määrä saadaan numerona `.length`-komennon avulla. Jos `lisays` on suurempi, kuin kuvien määrä, palataan takaisin ensimmäiseen kuvaan.

``` JavaScript
if (n > slides.length) {
            kuvaIndeksi = 1
        }
```

Jos `lisays` on pienempi kuin yksi, näytetään viimeinen kuva.

``` JavaScript
if (n < 1) {
            kuvaIndeksi = slides.length
        }
```

`Style.display = "none"` piiloittaa muut kuvat, jotka eivät ole aktiivisia karusellissa. `Style.display = "block"` näyttää aktiivisen kuvan.

``` JavaScript
for (i = 0; i < slides.length; i++) {
            slides[i].style.display = "none";
        }
            slides[kuvaIndeksi-1].style.display = "block";
 }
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

# Django forms
`Forms.py` tiedoston luonti appiin, jonne lomakekoodin saa kirjoitettua ulkomuotoa varten.

```python
from django import forms
from django.forms import ModelForm
from .models import Palaute


class PalauteLomake(ModelForm):
    class Meta:
        model = Palaute
        fields = ('nimi', 'palaute')

        widgets = {
            'nimi': forms.TextInput(attrs={'class':'form-control'}) #Muuttaa ulkomuotoa, ei pakollinen

        }
```

`PalauteLomake(ModelForm)` class käyttää `Palaute` nimistä class:ia `models.py` tiedostosta.

Näkymäfunktiossa `asiakaspalaute` on muuttuja `submitted`, mikä seuraa onko palautetta annettu.

```python
def asiakaspalaute(request):
    submitted = False
    if request.method == 'POST':
        form = PalauteLomake(request.POST)
        if form.is_valid():
            form.save()
            return HttpResponseRedirect('/palautelomake?submitted=True')
    else:
        form = PalauteLomake
        if 'submitted' in request.GET:
            submitted = True
    return render(request, 'palautelomake.html', {'form':form, 'submitted':submitted})  
```
Return palauttaa lomakkeen ja totuusarvon muuttujan submitted tilasta.

### Django forms palautelomake.html sivulla

```html
        {% if submitted %}
            Kiitos palautteesta!
        {% else %}

        <form action="" method=POST>
            {% csrf_token %}
            {{ form.as_p }}

            <input type="submit" value="Lähetä" class="btn btn-secondary">

        </form>
        {% endif %}
```

Djangon if lauseke tarkistaa onko arvo `True`. Jos on niin se näyttää näkymän "Kiitos palautteesta!". Muussa tapauksessa se näyttää näkymän täytettävästä lomakkeesta.