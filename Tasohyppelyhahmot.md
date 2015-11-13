Ohjelmoinnissa on kätevää se, että muiden tekemiä valmiita ohjelman osia voi hyödyntää, eikä kaikkea aina tarvitse osata tai viitsiä tehdä itse. Nämä seuraavat komennot ovat siis käytössä jos olet liittänyt tarvittavan koodin omaasi.

Tasohyppelyhahmo-luokka on valmiiksi kirjoitettu ohjelman osa ja sen koodi löytyy [täältä](https://raw.githubusercontent.com/Muusssi/processing_opas/master/Hahmoja/Tasohyppelyhahmo.pde). Jos liität tämän koodin omaan ohjelmaasi voit luoda helposti tasohyppely hahmoja ja vaikkapa pelin helposti. Uuden tasohyppelyhahmon voi luoda komennolla <code>Tasohyppelyhahmo hahmo = new Tasohyppelyhahmo(loadImage("velho.png"));</code>. Näin hahmo on myös tallessa muuttujassa, jonka nimi on <code>hahmo</code>. Jokaisella hahmolla on siis myös oma kuva. Se voi olla periaatteessa mikä tahansa kuva, mutta sen kannattaa olla melko pieni. [Hahmopaketissa](https://github.com/Muusssi/processing_opas/blob/master/Hahmoja) on mukana neljä sopivaa kokeiluhahmoa: <code>kala.png</code>, <code>velho.png</code>, <code>tiikeri.png</code> ja <code>otus.png</code>

<h3>Hahmot</h3>

Tasohyppelyhahmoilla on muutama erityinen komento.

<code>hahmo.aseta(siulle, alas);</code> siirtää hahmon annettuun paikkaan. 

<code>hahmo.aseta_nopeus(nopeus);</code> asettaa hahmolle annetun nopeuden. Normaali nopeus on 5.

<code>hahmo.aseta_hyppynopeus(hyppynopeus);</code> asettaa hamolle hyppynopeuden. Normaali hyppynopeus on 8.

<code>hahmo.piirra();</code> piirtää hahmon.

<code>hahmo.liiku_vasemmalle();</code> liikuttaa hahmoa vasemmalle.

<code>hahmo.liiku_oikealle();</code> liikuttaa hahmoa oikealle.

<code>hahmo.hyppy();</code> hahmo hyppää jos koskee maahan. Jos hyppy nopeutta ei muuta hahmot voivat hypätä reilun sadan pikselin korkeuteen.

<code>hahmo.liiku_itsestaan(vasen_raja, oikea_raja);</code> hahmo liikku itsestään edestakaisin sivusuunnassa annetuissa rajoissa. 

<code>hahmo.koskee(toinen_hahmo);</code> palauttaa tosi jos hahmo koskee toiseen hahmoon muuten palauttaa epätoden. 

<h3>Tasot</h3>

Tasohyppelyhahmot tarvitsevat myös tasoja. Tasojen päällä voi liikkua. Uusi taso määritellään komenolla <code>new Taso(sivulle, korkeus_pohjasta, pituus_oikealle);</code> Tasot piirretään komenolla <code>piirra_tasot();</code>




