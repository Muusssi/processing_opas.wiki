<h3>println("teksti");</h3>
println-funktio kirjoittaa annetun tekstin konsoliin. Huomaa, että tekstin tulee olla lainaus merkeissä.
Esim. seuraava ohjelma kirjoittaa konsoliin tekstin "Hei maailma!":
<pre>println("Hei maailma!");</pre>

<h3>size(leveys, korkeus);</h3>
size-funktio määärää piirtoikkunan koon eli sen leveyden ja korkeuden pikseleinä.
Esim. seuraava ohjelma luo 400 pikseliä leveän ja 300 pikseliä korkean ikkunan:
<pre>size(400,500);</pre>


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
width (leveys) ja height (korkeus) -muuttujissa on tallessa piirtoikkunan levyes ja korkeus. Esim. seuraava ohjelma piirtää piirtoikkunan keskelle ellipsin joka täyttää koko ikkunan riippumatta siitä kuinka iso ikkuna on.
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



<h3>if ja else</h3>
<pre>if (ehto) {
  suoritetaan jos ehto täyttyy
}</pre>
if-komennon avulla voi ohjata mikä osa ohjelmasta ajetaan. if lauseessa sulkujen sisään kirjoitetan jokin ehto, joka täyttyy tai ei täyty. Jos ehto täyttyy aaltosulkeiden välissä olevat käskyt suoritetaan. Jos ehto ei täyty koko kohdan yli hypätään.
Esim. seuraava ohjelma piirtää vihreitä ympyröitä hiiren kohdalle jos hiiri on yli 200 pikselin päässä vasemmasta reunasta ja jos hiiri on alle 200 pikselin päässä vasemmasta reunasta piirtää punaisia ympyröitä. Muulloin ei tehdä mitään.
<pre>void setup() {
  size(400, 300);
}

void draw() {
  if (mouseX > 200) {
    // Tämä tehdään vain jos ehto täyttyy
    fill(0,200,0);
    ellipse(mouseX, mouseY, 30, 30);
  }
  if (mouseX &lt 200) {
    // Tämä tehdään vain jos toinen ehto täyttyy
    fill(200,0,0);
    ellipse(mouseX, mouseY, 30, 30);
  }
}</pre>

If-komennon kanssa voidaan käyttää myös else-komentoa, joka määrä mitä tehdään jos if-komennon ehto ei täyty.
<pre>if (ehto) {
  suoritetaan jos ehto täyttyy
}
else {
  suoritetaan jos ehto ei täytty
}</pre>
Esim. edellinen ohjelma voidaan kirjoittaa myös näin.
<pre>void setup() {
  size(400, 300);
}

void draw() {
  if (mouseX > 200) {
    // Tämä tehdään vain jos ehto täyttyy
    fill(0,200,0);
    ellipse(mouseX, mouseY, 30, 30);
  }
  else {
    // Tämä tehdään vain jos ehto ei täytty
    fill(200,0,0);
    ellipse(mouseX, mouseY, 30, 30);
  }
}</pre>



