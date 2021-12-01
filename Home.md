# Karitan dokumentaatio
Olen tehnyt base.html:n, jossa on header ja footer. Sen lisäksi olen väsännyt Lahoselle logon, etusivun ja yhteystietosivun. Hoidin myöhemmin myös mobiilioptimoinnin ja ajanvaraussivun pohjan, sekä ulkonäön.

## Pohjan luominen
Aloitin projektin aktivoimalla venvin ja asentamalla djangon [näiden](https://github.com/Raision-seudun-koulutuskuntayhtyma/django-projekti/wiki/Toinen-harjoitteluprojekti#ohjeita) ohjeiden mukaisesti.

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

## Base
![Header](https://i.imgur.com/99lKu9H.png)

![Footer](https://i.imgur.com/7qHRSEv.png)

![Title](https://i.imgur.com/ghAjbeF.png)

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

# Yhteystietosivu
![Yhteystietosivu](https://i.imgur.com/f4dBYEl.png)

## Kartta
Käytin [tätä](https://www.embedgooglemap.net/) sivua liittääkseni Google Maps -näkymän yhteystietosivuun. Asetin itse paikan ja sopivan koon elementille, jonka jälkeen sivu loi automaattisesti tarvittavan html- ja css-koodin.

![Kartan luominen](https://i.imgur.com/IlxIQGu.png)

# Etusivu
![Etusivu](https://i.imgur.com/phSXKSn.png)

## Kuvakaruselli
Käytin [tätä](https://www.w3schools.com/howto/howto_js_slideshow.asp) tutoriaalia kuvakarusellin pohjana. Tätä kautta pääsi myös käyttämään JavaScriptiä.

![Kuvakaruselli](https://i.imgur.com/TyFinPO.png)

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

## Kuvakarusellin automisointi
Saimme asiakasryhmältämme pyynnön, että kuvakaruselleista tehtäisiin automaattinen. Muutin siis aikaisempaa koodia hieman.

Kuvaindeksi lisääntyy joka kuudes sekunti, jolloin näytettävä kuva vaihtuu. `SetTimeout` asettaa toimintoon tarvittavan ajastimen.

``` JavaScript
kuvaIndeksi++;
            if (kuvaIndeksi > slides.length) {
                kuvaIndeksi = 1;
            }
            slides[kuvaIndeksi - 1].style.display = "block";
            setTimeout(naytaNakymat, 6000);
                slides[kuvaIndeksi - 1].style.display = "block";
        }
``` 

# Ajanvaraussivu
Käytin pohjan luomiseen Vernerin kanssa samaa tapaa. Katsoin [ohjeita](https://github.com/KaritaLaine/Autokorjaamo/wiki#vernerin-dokumentaatio) hänen dokumennoinnistaan.

![Ajanvaraussivu](https://i.imgur.com/ULTD3Wc.png)


# CSS
## Yhdistäminen
`Load static` lataa staattisia tiedostoja, mitkä voivat olla esim. kuvia tai css-tiedostoja. Sen alapuolella linkkasin css-tiedoston html-tiedostoon `<link>`-tägin avulla.

```html  
<head>
    {% load static %}
    <link rel="stylesheet" href="{% static 'base.css'%}"> 
</head>   
```

## Flexboksit

Flexboksit mahdollistavat helpon elementtien asettelun sivulla. Kuva on poimittu [css-tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)-sivulta, josta luin myös ohjeita sen käyttöön.

![flexboksit](https://i.imgur.com/KdEBiZf.png)

Alla olevassa esimerkissä flexbox luodaan `display`-elementillä, jolla diville annetaan flex-ominaisuudet. `Flex-wrap: wrap` sallii elementtien siirtymisen toiselle riville, elleivät ne mahdu samaan riviin. `Justify-content: space-between` tasaa flexin sisällä olevat elementit niin, että niiden väliin jää mahdollisimman paljon tilaa. `Align-items: center` keskittää flexin sisällä olevat elementit.

```css 
header {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
}
```

## Wrapper
Wrapper on vähän niinkuin pussi, jonka sisälle kaikki elementit tulevat. Sen avulla on helppo optimoida esim. sivun kokoa.

`Min-height: 100vh` asettaa wrapperin, eli sivun minipituudeksi 100vh, eli `view height`, joka on tässä tapauksessa sata prosenttia [viewportin](https://github.com/KaritaLaine/Autokorjaamo/wiki#mobiilioptimisointi) korkeudesta. `Width: 100%` tekee wrapperista 100% ruudun levyisen.

```css 
.wrapper {
    width: 100%;
    min-height: 100vh;
}
```

# Mobiilioptimisointi
## Pohjan luominen
Aloitin mobiilioptimoinnin asetamalla css-tiedostoon säännön, jolloin ruudun koon ollessa alle 900px tietyt elementit muuttuvat.

```css
@media only screen and (max-width: 900px)
```

`Viewport` mahdollistaa eri laitteille sopivan skaalauksen. Alla oleva esimerkkikuva on otettu [W3Schoolsista.](https://www.w3schools.com/css/css_rwd_viewport.asp)

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

![viewport](https://i.imgur.com/Daswyd2.png)

## Header burgermenu
Käytin tätä [ohjetta](https://www.w3schools.com/howto/howto_js_topnav_responsive.asp) pohjana. Burgermenu näkyy alempana avattuna.

![Burgeri](https://i.imgur.com/thH5jO2.jpg)

Aluksi asetetaan burgermenu css:n sisällä siten, että vain klikattava ikoni on näkyvillä.

```css 
.mobile-nav-links #menu {
  display: none;
}
```

Sitten lisätään html-tiedostoon onclick-komento, jonka avulla menu toimii.

```html 
<p onclick="menu()">&#9776;</p>
```

Menun saa responsiiviseksi JavaScriptin avulla. If tarkistaa, onko menu auki vai ei. Jos se on auki, niin onclick sulkee menun. Jos se ei ole, menu avataan.

```JavaScript
var menu = document.getElementById("menu")

if (menu.style.display === "block"){
    menu.style.display = "none";
} else {
    menu.style.display = "block";
}
```

# Vernerin dokumentaatio

## Models
Tehdään models.py tiedostoon model lomakkeelle:

```python
from django.db import models

class Palaute(models.Model):
    #Luo taulun ja kentät tietokantaan
    nimi = models.CharField(max_length=50)
    palaute = models.TextField(max_length=1000)
    sposti = models.EmailField(max_length=150)

    def __str__(self):
        return self.palaute
```

## Views
Tehdään modelille näkymä views.py tiedostoon:

```python
def asiakaspalaute(request):
    submitted = False
    if request.method == 'POST': 
    #Jos lomaketta ollaan lähettämässä, siirrytään tähän lohkoon
        form = PalauteLomake(request.POST)
        if form.is_valid(): 
            #Varmistaa, että lomake on täytetty oikein ennen sen tallentamista
            form.save()
            return HttpResponseRedirect('/palautelomake?submitted=True')
    else: 
        #Jos lomake ollaan lähetetty jo, siirrytään tähän lohkoon
        form = PalauteLomake
        if 'submitted' in request.GET:
            submitted = True
    #Palautetaan syötetyt tiedot sekä muuttujan `submitted` totuusarvo (True tai False)
    return render(request, 'palautelomake.html', {'form':form, 'submitted':submitted})
```
`submitted` muuttujaa käytetään seuraamisessa, onko lomake täytetty vai ei.

## Forms
Luodaan forms.py tiedosto, johon tehdään itse lomake joka käyttää `Palaute` nimistä modelia.

```python
from django import forms
from django.forms import ModelForm
from .models import Palaute


class PalauteLomake(forms.ModelForm):
    class Meta:
        model = Palaute
        fields = ('nimi', 'sposti', 'palaute')
        labels = {
            'nimi': '',
            'sposti': '',
            'palaute': ''
        }
        widgets = {
            'nimi': forms.TextInput(attrs={'placeholder': 'Nimi...', 'class': 'palaute_nimi'}),
            'palaute': forms.Textarea(attrs={'placeholder': 'Anna palautetta...', 'class': 'palaute_textarea'}),
            'sposti': forms.EmailInput(attrs={'placeholder': 'Sähköposti...', 'class': 'palaute_sposti'})
        }
```
* `model = Palaute` Määritetään mitä modeliä käytetään lomakkeessa.
* `fields` Annetaan lomakkeelle tieto halutuista kentistä, mitkä ovat `Palaute`-modelissa.
* `labels` On `Dictionary`, johon tehdään avainparit kenttien nimistä ja millä nimellä ne halutaan näyttää. Tässä tapauksessa jokaisen kentän `label` on `''`, mikä näyttää tyhjää.
* `widgets` On Django Forms muuttuja, jolla muotoillaan lomakkeen ulkonäköä. `attrs` on `Dictionary`, johon annetaan atribuutteja käyttäen `html` ja `css` kuten `'class': 'palaute_nimi'` (`palaute_nimi` on css tiedostosta).

```css
.palaute_nimi {
  width: 15%;
  height: 45px;
  padding: 12px 5px;
  border: 5px solid #ccc;
  border-radius: 4px;
  background-color: #24252a;
  font-size: large;
  font-family: "Montserrat", sans-serif;
  color: white;
}
```

## HTML Palautesivu

```html
   <div class="palaute_otsikko">
       <h1>Palautelomake</h1>
       </div>
       <br/><br/><br/><br/>
       {% if submitted %}
           Kiitos palautteesta!
       {% else %}

       <form action="" method=POST>
           {% csrf_token %}
           {{ form.nimi }}
           <br/><br/>
           {{ form.sposti }}
           <br/><br/>
           {{ form.palaute }}
           <br/><br/>
           <input type="submit" value="Lähetä" class="palaute_painike">
       </form>
       {% endif %}
```

* `{% if submitted %} Tarkistaa onko `submitted` muuttujan arvo tosi, jos on niin sivu näyttää käyttäjälle `Kiitos palautteesta!`.
* `{% form. %}` Hakee lomakkeen tietyn kentän ja näyttää sen palautesivulla.