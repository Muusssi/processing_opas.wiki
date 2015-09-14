# Ensimmäinen kerta
### println("teksti");
println-funktio kirjoittaa annetun tekstin konsoliin. Huomaa, että tekstin tulee olla lainaus merkeissä.
Esim. seuraava ohjelma kirjoittaa konsoliin tektin "Hei maailma!":
<pre>println("Hei maailma!");</pre>

### size(leveys, korkeus);
size-funktio määärää piirtoikkunan koon eli sen leveyden ja korkeuden pikseleinä.
Esim. seuraava ohjelma luo 400 pikseliä leveän ja 300 pikseliä korkean ikkunan:
<pre>size(400,500);</pre>

### line(alkupisteX, alkupisteY, loppupisteX, loppupisteY);
line-funktio piirtää viivan kahden annetun pisteen välille.
Esim. seurava ohjelma piirtää ikkunaan päättömän tikku-ukon
<pre>size(300,400);
line(50,50,150,125);   // vasen käsi
line(250,50,150,125);  // oikea käsi
line(150,100,150,250); // varatalo
line(150,250,75,350);   // vasen jalka
line(150,250,225,350);  // oikea jalka</pre>

### ellipse(keskusX, keskusY, leveys, korkeus);
ellipse-funktio piirtää ellipsin, jonka keskipiste on annetussa paikassa. Leveys ja korkeus määräävät ellipsin muodon. Jos leveys ja korkeus ovat samat, kyseessä on ympyrä.
Esim. seurava ohjelma piirtää ikkunaan yksinkertaiset kasvot
<pre>size(200,200);
ellipse(100,100,150,150); // pää
ellipse(75,75,40,30); // vasen silmä
ellipse(125,75,40,30); // oikea silmä
ellipse(100,130,80,30); // suu</pre>

### fill(harmaanSävy); TAI fill(punainen, vihreä, sininen);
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

### background(harmaanSävy); TAI background(punainen, vihreä, sininen);
stroke-funktio asettaa taustavärin. Värit annetaan numeroina välillä 0-255. Katso lisää väreistä kohdasta 'fill'.

### stroke(harmaanSävy); TAI stroke(punainen, vihreä, sininen);
stroke-funktio asettaa piirtovärin eli niin sanotusti 'kynän värin'. Värit annetaan numeroina välillä 0-255. Katso lisää väreistä kohdasta 'fill'.

# Toinen kerta