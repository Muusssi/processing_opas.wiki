<h3>println("teksti");</h3>
println-funktio kirjoittaa annetun tekstin konsoliin. Huomaa, että tekstin tulee olla lainaus merkeissä.
Esim. seuraava ohjelma kirjoittaa konsoliin tekstin "Hei maailma!":
<pre>println("Hei maailma!");</pre>

<h3>size(leveys, korkeus);</h3>
size-funktio määärää piirtoikkunan koon eli sen leveyden ja korkeuden pikseleinä.
Esim. seuraava ohjelma luo 400 pikseliä leveän ja 300 pikseliä korkean ikkunan:
<pre>size(400,500);</pre>

<h3>line(alkupisteX, alkupisteY, loppupisteX, loppupisteY);</h3>
line-funktio piirtää viivan kahden annetun pisteen välille.
Esim. seurava ohjelma piirtää ikkunaan päättömän tikku-ukon
<pre>size(300,400);
line(50,50,150,125);   // vasen käsi
line(250,50,150,125);  // oikea käsi
line(150,100,150,250); // varatalo
line(150,250,75,350);   // vasen jalka
line(150,250,225,350);  // oikea jalka</pre>

<h3>ellipse(keskusX, keskusY, leveys, korkeus);</h3>
ellipse-funktio piirtää ellipsin, jonka keskipiste on annetussa paikassa. Leveys ja korkeus määräävät ellipsin muodon. Jos leveys ja korkeus ovat samat, kyseessä on ympyrä.
Esim. seurava ohjelma piirtää ikkunaan yksinkertaiset kasvot
<pre>size(200,200);
ellipse(100,100,150,150); // pää
ellipse(75,75,40,30); // vasen silmä
ellipse(125,75,40,30); // oikea silmä
ellipse(100,130,80,30); // suu</pre>

<h3>fill(harmaanSävy); TAI fill(punainen, vihreä, sininen);</h3>
fill-funktio asettaa kuvioiden täyttö värin. Värit annetaan numeroina välillä 0-255. 0 tarkoittaa ei lainkaan väriä (eli mustaa) ja 255 tarkoittaa valkoista. Jos annetaan vain yksi väri arvo niin värit ovat harmaan sävyjä. Väri voidaan antaa myös punaisen, vihreän ja sinisen sekoituksena.
Esim. seurava ohjelma piirtää ikkunaan eri väreillä täytettyjä ympyröitä.
<pre>size(400,400);
// Ensimmäinen rivi
fill(0);              // Musta
ellipse(50,40,40,40);
fill(100);            // Tumman harmaa
ellipse(100,40,40,40);
fill(200);            // Vaalean harmaa
ellipse(150,40,40,40);
fill(255);            // Valkoinen
ellipse(200,40,40,40);
// Kolmella värillä
fill(0,0,0);          // Musta
ellipse(250,40,40,40);
fill(100,100,100);    // Harmaa
ellipse(300,40,40,40);
fill(255,255,255);    // Valkoinen
ellipse(350,40,40,40);

// toinen rivi
// punainen
fill(255,0,0);
ellipse(50,100,40,40);
fill(200,0,0);
ellipse(100,100,40,40);
fill(100,0,0);
ellipse(150,100,40,40);

// Vihreä
fill(0,255,0);
ellipse(50,150,40,40);
fill(0,200,0);
ellipse(100,150,40,40);
fill(0,100,0);
ellipse(150,150,40,40);

// Sininen
fill(0,0,255);
ellipse(50,200,40,40);
fill(0,0,200);
ellipse(100,200,40,40);
fill(0,0,100);
ellipse(150,200,40,40);

// Väri sekoituksia
fill(255,255,0); //Keltainen
ellipse(50,250,40,40);
fill(255,100,0); // Oranssi
ellipse(100,250,40,40);
fill(150,0,100); //Violetti
ellipse(150,250,40,40);</pre>


<h3>background(harmaanSävy); TAI background(punainen, vihreä, sininen);</h3>
stroke-funktio asettaa taustavärin. Värit annetaan numeroina välillä 0-255. Katso lisää väreistä kohdasta 'fill'. Esim. seuraava ohjelma värittää taustavärin vaalean siniseksi.
<pre>size(200,200);
background(150,200,255);</pre>

<h3>stroke(harmaanSävy); TAI stroke(punainen, vihreä, sininen);</h3>
stroke-funktio asettaa piirtovärin eli niin sanotusti 'kynän värin'. Värit annetaan numeroina välillä 0-255. Katso lisää väreistä kohdasta 'fill'. Esim. seuraava ohjelma piirtää ensin valkoisen viivan ja sitten punaisen viivan harmaalle pohjalle.
<pre>size(200,200);
background(150);
stroke(255);       // Valkoinen
line(50,50,150,50);
stroke(200,0,0);       // punainen
line(50,100,150,100);</pre>


<h3>triangle(kulma1x, kulma1y, kulma2x, kulma2y, kulma3x, kulma3y);</h3>
triangle-funktio piirtää kolmion jonka kulmat ovat annetuissa pisteissä. Esim. seuraava ohjelma piirtää kaksi kolmiota.
<pre>size(200,200);
triangle(30,150,100,150,180,40);
triangle(10,10,10,100,100,100);</pre>

<h3>int</h3>
int määrittää kokonaisluku muuttujan. Muuttujiin voi tallettaa lukuja, joita voi käyttää muualla ohjelmassa. Muuttuja määritetään näin: <code>int muuttujan_nimi = alku_arvo;</code>. Muuttujan nimen saa itse keksiä ja se kannattaa nimetä niin, että sen tarkoituksen muistaa myöhemminkin. Muuttujan nimi pitää kirjoittaa yhteen ja siinä voi käyttää isoja tai pieniä kirjaimia A-Z, a-z sekä alaviivaa _ ja numeroita. Muuttujan nimessä ei voi käyttää ääkkösiä, eikä se saa alkaa numerolla. Esimerrkejä muuttujien nimistä voisi olla: <code>pallon_nopeus, pallo1, pallo2, pallojenKoko</code>
Esim. seuraavassa ohjelmassa kaikkien ympyröiden kokoa ja väriä voi muuttaa muuttamalla muuttujien arvoa ensimmäisillä riveillä. Mieti kuinka paljon työtä olisi muuttaa yksitellen kaikkien ellipsien kokoa erikseen:
<pre>size(400,400);
int ellipsien_halkaisja = 30;
int ellipsien_vari = 100;

fill(ellipsien_vari);
ellipse(50,40,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(100,40,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(150,40,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(200,40,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(250,40,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(300,40,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(350,40,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(50,100,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(100,100,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(150,100,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(50,150,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(100,150,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(150,150,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(50,200,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(100,200,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(150,200,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(50,250,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(100,250,ellipsien_halkaisja, ellipsien_halkaisja);
ellipse(150,250,ellipsien_halkaisja, ellipsien_halkaisja);</pre>

<h3>width ja height</h3>
width (leveys) ja height (korkeus) -muuttujissa on tallessa piirtoikkunan levyes ja korkeus. Esim. seuraava ohjelma piirtää piirtoikkunan keslelle ellipsin joka täyttää koko ikkunan riippumatta siitä kuinka iso ikkuna on.
<pre>size(200,300); //Kokeile muuttaa ikkunan kokoa
// ellipsin keskipiste on puolessa välissä
ellipse(width/2, height/2, width, height);</pre>

<h3>setup() {} ja draw() {}</h3>
setup- ja draw-funktioita tarvitaan kun halutaan tehdä ohjelmia, jotka eivät pääty heti kun kaikki komennot on suoritettu. Niitä tarvitaan myös kaikissa interaktiivissa ohjelmissa. Ensiksi määritellään <code>setup()</code> eli valmistelu funktio. setup-funktioon kirjoitetaan koodi, joka suoritetaan ohjelman aluksi valmisteluna. Esimerkiksi <code>size()</code> pitää määrittää setup-funktiossa. <code>draw()</code> eli piirrä funktion sisältö ajetaan uudestaan ja uudestaan, joten sen avulla voidaan esimerkiksi animoida.
Esim. seuraava ohjelma käyttää setup() ja draw() funktioita ja piirtää ympyröitä kursorin osoittaamaan kohtaan.
<pre>// valmistelut
void setup() {
  size(400,300);
}

// uudelleen ja uudellen ajettava koodi
void draw() {
  // piirtää ympyrän kursorin kohdalle
  ellipse(mouseX, mouseY, 30, 30);
}</pre>

<h3>mouseX ja mouseY</h3>
mouseX ja mouseY -muuttujissa on tallessa kursorin (eli hiiren) sen hetkiset koordinaatit. Esim. seuraava ohjelma piirtää piirtoikkunan keskelle ellipsejä, joiden korkeus riippuu kursorin etäisyydesta ylä reunasta ja leveys korsorin etäisyydesta ikkunan vasemmasta reunasta.
<pre>void setup() {
  size(400,400);
}

void draw() {
  ellipse(width/2, height/2, mouseX, mouseY);
}
</pre>


<h3>if</h3>
<pre>if (ehto) {
  ajetaan jos ehto täyttyy
}</pre>
if-komennon avulla voi ohjata mikä osa ohjelmasta ajetaan. if lauseessa sulkujen sisään kirjoitetan jokin ehto, joka täyttyy tai ei täyty. Jos ehto täyttyy aaltosulkeiden välissä olevat käskyt suoritetaan. Jos ehto ei täyty koko kohdan yli hypätään.
Esim. seuraava ohjelma piirtää vihreitä ympyröitä hiiren kohdalle jos hiiri on yli 200 pikselin päässä vasemmasta reunasta ja jos hiiri on alle 100 pikselin päässä vasemmasta reunasta piirtää punaisia ympyröitä. Muulloin ei tehdä mitään.
<pre>void setup() {
  size(400, 300);
}

void draw() {
  if (mouseX > 200) {
    // Tämä tehdään vain jos ehto täyttyy
    fill(0,200,0);
    ellipse(mouseX, mouseY, 30, 30);
  }
  if (mouseX &lt 100) {
    // Tämä tehdään vain jos toinen ehto täyttyy
    fill(200,0,0);
    ellipse(mouseX, mouseY, 30, 30);
  }
}</pre>

<h3>vertaulut</h3>



