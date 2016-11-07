Ohjelmoinnissa on kätevää se, että muiden tekemiä valmiita ohjelman osia voi hyödyntää, eikä kaikkea aina tarvitse osata tai viitsiä tehdä itse. Tuomalla tasohyppelypelikirajaston ohjelmaasi saat käyttöösi tällä sivulla esiteltävät metodit.

<h3>Asentaminen</h3>
Kirjaston uusin versio on 3.2 ja nämä ohjeet koskevat tätä versiota.
Lataa kirjasto (tasohyppely.zip) [täältä](https://github.com/Muusssi/processing_opas/releases/tag/hahmo-3.2) ja pura se processingin sketchbook:in kansioon libraries (Yleensä Windows: <code>My Documents/Processing/libraries</code> & OSX: <code>~/Documents/Processing/libraries</code>). Käynnistä vielä Prosessing editori uudestaan, jotta se havaitsee uuden kirjaston.


<h3>Käyttö</h3>
Kun Kirjasto on asennettu sen ominaisuudet voi tuoda omaan ohjelmaan valitsemalla valikosta Sketch->Import Library -> Tasohyppelyhahmot. Joloin ohjelman alkuu ilmestyy rivi <code>
import hahmot.*;</code>. Kirjaston mukana saat käyttöösi neljä uutta luokkaa: Pelikentta, Tasohyppelyhahmo, Taso ja Seina. Näiden luokkien avulla voit tehdä pelejä.

<a name="Pelikentta"></a>
<h3>Pelikentta(this, kentän_leveys, kentän_korkeus) TAI Pelikentta(this, taustakuva)</h3>
Tämä komento luo uuden pelikentän ja tallettaa sen muuttujaan pelikentta. Haluttaessa kentälle voidaan antaa mitat tai taustakuva, jolloin kentän koko on taustakuvan koko.
```processing
Pelikentta pelikentta = new Pelikentta(this, 2000, 1000);
```

Pelikenttällä on seuraavia metodeita: (huomaa, että pelikentän koordinaatistoa on muutettu siten, että y-akseli alkaa maasta ja kasvaa ylöspäin)

<a name="pelikentta.luo_tasohyppelyhahmo()"></a>
<h4>pelikentta.luo_tasohyppelyhahmo(hahmon kuva);</h4>
luo_tasohyppelyhahmo() metodi luo pelikentalle uuden tasohyppelyhahmon. Hahmo on tyyppiä <a href="#Tasohyppelyhahmo">Tasohyppelyhahmo</a>.

<a name="pelikentta.luo_taso()"></a>
<h4>pelikentta.luo_taso(x, korkeus, leveys);</h4>
luo_taso() metodi luo uuden tason pelikentälle ja palauttaa <a href="#Taso">Taso</a> tyyppisen objektin. Tasonjen päälle hahmot voivat hyppiä.

<a name="pelikentta.piirra_tasot()"></a>
<h4>pelikentta.piirra_tasot();</h4>
piirra_tasot() metodi piirtää tasot.

<a name="pelikentta.luo_seina()"></a>
<h4>pelikentta.luo_seina(x, y, korkeus);</h4>
luo_seina() metodi luo uuden seinan pelikentälle ja palauttaa <a href="#Seina">Seina</a> tyyppisen objektin.

<a name="pelikentta.piirra_seinat()"></a>
<h4>pelikentta.piirra_seinat();</h4>
piirra_seinat() metodi piirtää seinat.

<a name="pelikentta.piirra_tausta()"></a>
<h4>pelikentta.piirra_tausta();</h4>
piirra_tausta() metodi piirtää pelikentän taustan, jos kuva on annettu.

<a name="pelikentta.mouse_x()"></a>
<a name="pelikentta.mouse_y()"></a>
<h4>pelikentta.mouse_x(); ja pelikentta.mouse_y();</h4>
mouse_x() ja mouse_y() metodit palauttavat kursorin osoittaman pisteen pelikentän koordinaateissa.

<a name="pelikentta.piirra_naytolle()"></a>
<h4>pelikentta.mouse_x(); ja pelikentta.mouse_y();</h4>
Tämän komennon jälkeen piirrettävät asiat piirretään näytön (eli ei pelimaailman) koordinaatistoon. Pelimailman koordinaatistoon siirrytään heti kun jotain pelimaailmassa piiretään.


<a name="Tasohyppelyhahmo"></a>
<h3>Tasohyppelyhahmo</h3>
Uusi tasohyppelyhahmo luodaan näin:
```processing
Tasohyppelyhahmo hahmo = pelikentta.luo_tasohyppelyhahmo(loadImage("kuva.png"));
```
Jokaisella hahmolla on siis oma kuva. Se voi olla periaatteessa mikä tahansa kuva, mutta sen kannattaa olla melko pieni (~100 pikseliä korkea). [Täältä](https://github.com/Muusssi/processing_opas/blob/master/Hahmoja/data) voit ladata neljä sopivaa kokeiluhahmoa: <code>kala.png</code>, <code>velho.png</code>, <code>tiikeri.png</code> ja <code>otus.png</code>

Tasohyppelyhahmoilla on tällaisia metodeita:

<a name="hahmo.aseta()"></a>
<code>hahmo.aseta(x, y);</code> siirtää hahmon annettuun paikkaan.

<a name="hahmo.aseta_nopeus()"></a>
<code>hahmo.aseta_nopeus(nopeus);</code> asettaa hahmolle annetun liikkumis nopeuden. Normaali nopeus on 5.

<a name="hahmo.aseta_hyppynopeus()"></a>
<code>hahmo.aseta_hyppynopeus(hyppynopeus);</code> asettaa hamolle hyppynopeuden. Normaali hyppynopeus on 8.

<a name="hahmo.piirra()"></a>
<code>hahmo.piirra();</code> piirtää hahmon.

<a name="hahmo.liiku_vasemmalle()"></a>
<code>hahmo.liiku_vasemmalle();</code> liikuttaa hahmoa vasemmalle.

<a name="hahmo.liiku_oikealle()"></a>
<code>hahmo.liiku_oikealle();</code> liikuttaa hahmoa oikealle.

<a name="hahmo.hyppy()"></a>
<code>hahmo.hyppy();</code> hahmo hyppää jos koskee maahan.

<a name="hahmo.liiku_itsestaan()"></a>
<code>hahmo.liiku_itsestaan(vasen_raja, oikea_raja);</code> hahmo liikku itsestään edestakaisin sivusuunnassa annetuissa rajoissa.

<a name="hahmo.koskee()"></a>
<code>hahmo.koskee(toinen_hahmo);</code> palauttaa tosi jos hahmo koskee toiseen hahmoon muuten palauttaa epätoden.

<a name="hahmo.tyonna()"></a>
<code>hahmo.tyonna(toinen_hahmo);</code> tällä metodilla hahmo voi työntää toista hahmoa osuessaan siihen.

<a name="hahmo.ala_seurata_kameralla()"></a>
<code>hahmo.ala_seurata_kameralla();</code> oletuksena kamera seuraa hahmoa, joka on lisätty pelikentälle ensimmäisenä, mutta ala_seurata_kameralla-metodi siirtää kameran seuraamaan tätä hahmoa.

<a name="hahmo.kohdista_kamera()"></a>
<code>hahmo.kohdista_kamera();</code> kohdistaa kameran suoraan hahmoon.



<a name="Taso"></a>
<h3>Taso</h3>

Tasohyppelypeli tarvitsee myös tasoja. Tasojen päällä voi liikkua. Uusi taso määritellään komenolla <code>pelikentta.luo_taso(sivulle, korkeus_pohjasta, pituus_oikealle);</code> Tasot piirretään komenolla <code>pelikentta.piirra_tasot();</code>. Tasoilla on myös muutama oma metodi:

<a name="Taso.oletus_paksuus()"></a>
<code>Taso.oletus_paksuus(uusi_oletus_paksuus);</code> muuttaa kaikkien sen kutsumisen jälkeen luotavien tasojen paksuutta. Oletus paksuus on 3.

<a name="taso.poista()"></a>
<code>taso.poista();</code> poistaa tason pelikentältä.

<a name="taso.palauta()"></a>
<code>taso.palauta();</code> palauttaa poistetun tason takaisin pelikentälle.

<a name="taso.onko_kohdalla()"></a>
<code>taso.onko_kohdalla(hahmo);</code> kertoo onko hahmo tason kohdalla eli sen alla tai päällä.

<a name="taso.onko_paalla()"></a>
<code>taso.onko_paalla(hahmo);</code> kertoo onko hahmo tason päällä.

<a name="taso.onko_alla()"></a>
<code>taso.onko_alla(hahmo);</code> kertoo onko hahmo tason alla.



<a name="Seina"></a>
<h3>Seina</h3>
Seinät ovat kuten tasot, mutta pystyssä.

<a name="Seina.oletus_paksuus()"></a>
<code>Seina.oletus_paksuus(uusi_oletus_paksuus);</code> muuttaa kaikkien sen kutsumisen jälkeen luotavien seinien paksuutta. Oletus paksuus on 3.


<a name="seina.poista()"></a>
<code>seina.poista();</code> poistaa seinän pelikentältä.

<a name="seina.palauta()"></a>
<code>seina.palauta();</code> palauttaa poistetun seinän takaisin pelikentälle.

<a name="seina.onko_kohdalla()"></a>
<code>seina.onko_kohdalla(hahmo);</code> kertoo onko hahmo seinän kohdalla korkeus suunnassa.



