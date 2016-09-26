
<a name="PImage"></a>
<h3>PImage</h3>
PImage on muuttuja tyyppi, johon tallennetaan kuvia Prossing ohjelmissa.

<a name="loadImage"></a>
<h3>loadImage("kuvan_osoite")</h3>
loadImage lataa kuvan verkosta tai tiedostosta tietokoneelta. Jos kuva on tallennettu ohjelman data-kansioon riittää että annetaan ainoastaan kuvatiedoston nimi. Tämä metodi tulee ajaa setup-metodin sisällä ja saattaa kestää hetken jos kuva on iso.

<a name="image"></a>
<h3>image(kuva, x, y)</h3>
image piirtää annetun kuvan haluttuihin koordinaatteihin.

Esim. seuraava ohjelma lataa verkosta linnun kuvan ja piirtää sitä sitten kursorin osoittamaan paikkaan.
```processing
// esitellään kuva muuttuja
PImage kuva;

void setup() {
  size(800, 600);
  // ladataan kuva verkosta
  kuva = loadImage("http://www.wpclipart.com/animals/birds/_Miscellaneous/generic_colors/clip_art_bird_blue.jpg");
}

// uudelleen ja uudellen ajettava koodi
void draw() {
  background(255);
  // piirtää kuvan kursorin kohdalle
  image(kuva, mouseX, mouseY);
}
```

