Harjoitustyönä on tehty selaimessa toimiva sääsovellus, jolla voidaan hakea minkä tahansa kaupungin tämän hetkinen sää, sekä tulevan kymmenen päivän sää.

Harjoitustyö tehtiin yksin ja sen teki Sami Honkasalo, TTV19SM.

Työssä käytettyjä tekniikoita:
* React
* React-Router
* CanvasJS
* HTML5
* CSS
* Axios

Työ koostuu käytännössä kokonaan Reactista, jota käytettiin hieman opintojakson loppupuolella. Sovellus on ns. "SPA" (Single Page Application), mutta React-Router-lisäosaa käyttämällä sivustolle saatiin tehtyä "eri sivuja". Axios-lisäosaa käytettiin API-rajapintojen yhteydessä.

Sovellus käyttää kahta eri rajapintaa. Ensimmäisellä etsitään hakutulokseen sopivia kaupunkeja ja toisella haetaan etsittävän kaupungin säätietoja. Jälkimmäiseen rajapintaan tehdään yhteensä kolme eri kutsua (nykyinen sää, viiden päivän sää ja kymmenen päivän sää). Käytetyt rajapinnat ovat:
* [https://rapidapi.com/dev132/api/city-geo-location-lookup](https://rapidapi.com/dev132/api/city-geo-location-lookup)
* [https://rapidapi.com/community/api/open-weather-map](https://rapidapi.com/community/api/open-weather-map)


Sovelluksessa käytettävät komponentit ym. osiot on rakennettu ns. "pitkästä tavarasta", eli valmiita komponentteja/lisäosia ei juurikaan käytetty. Esimerkiksi hakupalkki on tehty itse.


<table>
<thead>
<tr>
<th align="center"><a href="https://github.com/SamiHonkasalo/weather-app/wiki/Home">Edellinen Sivu</a></th>
<th align="center"><a href="https://github.com/SamiHonkasalo/weather-app/wiki/Rakenne">Seuraava Sivu</a></th>
</tr>
</thead>
<table/>