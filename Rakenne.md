# Sovelluksen tiedostorakenne

***
<pre>
WEATHER-APP\SRC
|   App.css
|   App.js
|   App.test.js
|   index.css
|   index.js
|   serviceWorker.js
|   Structure.txt
|   
+---assets
|   |   canvasjs.min.js
|   |   canvasjs.react.js
|   |   
|   \---images
|           001-wind.svg
|           002-wind-1.svg
|           003-air.svg
|           004-rain.svg
|           005-water.svg
|           006-cloud.svg
|           007-beach.svg
|           008-sun.svg
|           009-sun-1.svg
|           010-sunset.svg
|           011-ozean.svg
|           012-frost.svg
|           013-sturm.svg
|           logo.svg
|           
+---components
|   |   SiteInfo.js
|   |   SiteInfo.module.css
|   |   
|   +---Logo
|   |       Logo.js
|   |       Logo.module.css
|   |       
|   +---Navigation
|   |   +---NavigationItems
|   |   |   |   NavigationItems.js
|   |   |   |   NavigationItems.module.css
|   |   |   |   
|   |   |   \---NavigationItem
|   |   |           NavigationItem.js
|   |   |           NavigationItem.module.css
|   |   |           
|   |   +---SideDrawer
|   |   |   |   SideDrawer.js
|   |   |   |   SideDrawer.module.css
|   |   |   |   
|   |   |   \---DrawerToggle
|   |   |           DrawerToggle.js
|   |   |           DrawerToggle.module.css
|   |   |           
|   |   \---Toolbar
|   |           Toolbar.js
|   |           Toolbar.module.css
|   |           
|   +---UI
|   |   +---Backdrop
|   |   |       Backdrop.js
|   |   |       Backdrop.module.css
|   |   |       
|   |   +---Button
|   |   |       Button.js
|   |   |       Button.module.css
|   |   |       
|   |   +---Input
|   |   |       Input.js
|   |   |       Input.module.css
|   |   |       
|   |   +---Modal
|   |   |       Modal.js
|   |   |       Modal.module.css
|   |   |       
|   |   +---Spinner
|   |   |       Spinner.js
|   |   |       Spinner.module.css
|   |   |       
|   |   \---Tabs
|   |           Tabs.js
|   |           Tabs.module.css
|   |           
|   \---Weather
|       |   WeatherLine.js
|       |   WeatherLine.module.css
|       |   
|       \---WeatherCard
|               WeatherCard.js
|               WeatherCard.module.css
|               
+---containers
|   \---WeatherApp
|       |   WeatherApp.js
|       |   
|       +---ResultsContainer
|       |       ResultsContainer.js
|       |       ResultsContainer.module.css
|       |       
|       +---SearchBar
|       |       SearchBar.js
|       |       SearchBar.module.css
|       |       
|       \---WeatherChart
|               WeatherChart.js
|               WeatherChart.module.css
|               
\---hoc
    +---Auxiliary
    |       Auxiliary.js
    |       
    +---Layout
    |       Layout.js
    |       Layout.module.css
    |       
    \---withErrorHandler
            withErrorHandler.js
</pre>


***
## Components
Componentit ovat React-komponentteja, jotka eivät sisällä State-ominaisuutta (stateless), joten ne on määritelty funktoina.

### Logo
Logo on yksinkertainen React-komponentti, joka sisältää kuvan ja sille muutaman tyylimäärittelyn. Logo on erillinen komponentti, jotta sen käyttö eri osissa sovellusta olisi helpompaa.

### Navigation
Navigointi sisältää Navigointiobjektit-kokonaisuuden, joka koostuu erillisistä navigaatiobjekteista (yksi navigointipainike).

Navigaatio on jaettu kahteen osaan, Toolbar ja SideDrawer. Suuremmilla resoluutiolla navigointi tapahtuu sivuston yläpalkista, pienemmillä navigointi tapahtuu vasemmasta laidasta esiin "vedettävästä" (painike yläkulmassa) navigointialueesta.

### UI

UI-kansio sisältää yleisiä käyttöliittymässä käytettäviä objekteja, kuten painikkeita, välilehtivalitsimia, sekä backdropin ja modalin. Näitä on käytössä useissa paikoissa sovelluksessa, jonka takia niistä on tehty omat objektit.

## Containers
Containerit ovat React-komponentteja, jotka sisältävät State-ominaisuuden, eli ne on määritelty luokkana.

### WeatherApp
WeatherApp on ns. "päänäkymä" sovelluksessa. Se sisältää hakupalkin, sekä tuloksien esittely"laatikon".

## HOC
HOC eli higher order component tarkoittaa ylemmän tason komponenttia, joka "kääritään" alemman tason komponentin päälle.

### Auxiliary
Auxiliary on ns. "dummy"-komponentti, joka auttaa ylitsepääsemään Reactin/(jsx:n) rajoituksen siitä, että renderöitävä objekti on aina käärittävä johonkin, eli rinnakkaisia objekteja ei voi renderöidä. Tällaisessa tilanteessa renderöinti voidaan tehdä "Aux-objektin" sisälle.

### Layout
Layout sisältää sovelluksen aina näkyvissä olevan osuuden, eli tässä tapauksessa navigointiosion. Layoutin sisällä näkyvää "sivua" vaihdellaan käyttäen React-Router-lisäosaa.

### Error Handler
Tämä komponentti on käytössä kaikissa osiossa sovellusta, joissa käytetään axiosta. Axiosta käyttävä osio kutsutaan error handlerin sisällä ja käsittelijälle annetaan myös käytetty axios-instanssi. Virheiden käsittelijä käyttää "interceptoreita" kaapatakseen mahdollisen virheviestin, ja näyttää sen sitten käyttäen aiemmin mainittuja modalia/backdroppia.


***


## CSS-moduulit
Projektissa käytetään CSS-moduuleita, jotka mahdollistavat saman luokkanimen käyttämisen erilaisilla määrittelyillä. Jokaisella komponentilla/kontilla on oma CSS-moduuli, joka tuodaan (import) käyttökohteeseen.





<table>
<thead>
<tr>
<th align="center"><a href="https://github.com/SamiHonkasalo/weather-app/wiki/Johdanto">Edellinen Sivu</a></th>
<th align="center"><a href="https://github.com/SamiHonkasalo/weather-app/wiki/UML-Kaavio">Seuraava Sivu</a></th>
</tr>
</thead>
<table/>


