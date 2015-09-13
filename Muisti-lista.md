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

### background(harmaanSävy); TAI background(punainen, vihreä, sininen);
stroke-funktio asettaa taustavärin. Värit annetaan numeroina välillä 0-255. 0 tarkoittaa ei lainkaan väriä (eli mustaa) ja 255 tarkoittaa valkoista. Jos annetaan vain yksi väri arvo niin värit ovat harmaan sävyjä.
Väri voidaan antaa myös punaisen, vihreän ja sinisen sekoituksena.

### stroke(harmaanSävy); TAI stroke(punainen, vihreä, sininen);
stroke-funktio asettaa piirtovärin eli niin sanotusti 'kynän värin'. Värit annetaan numeroina välillä 0-255. Katso lisää väreistä kohdasta 'background'.

# Toinen kerta