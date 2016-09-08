<h3>if ja else</h3>
```processing
if (ehto) {
  suoritetaan jos ehto täyttyy
}
```
if-komennon avulla voi ohjata mikä osa ohjelmasta ajetaan. if lauseessa sulkujen sisään kirjoitetan jokin ehto, joka täyttyy tai ei täyty. Jos ehto täyttyy aaltosulkeiden välissä olevat käskyt suoritetaan. Jos ehto ei täyty koko kohdan yli hypätään.
Esim. seuraava ohjelma piirtää vihreitä ympyröitä hiiren kohdalle jos hiiri on yli 200 pikselin päässä vasemmasta reunasta ja jos hiiri on alle 200 pikselin päässä vasemmasta reunasta piirtää punaisia ympyröitä. Muulloin ei tehdä mitään.
```processing
void setup() {
  size(400, 300);
}

void draw() {
  if (mouseX > 200) {
    // Tämä tehdään vain jos ehto täyttyy
    fill(0,200,0);
    ellipse(mouseX, mouseY, 30, 30);
  }
  if (mouseX &lt; 200) {
    // Tämä tehdään vain jos toinen ehto täyttyy
    fill(200,0,0);
    ellipse(mouseX, mouseY, 30, 30);
  }
}
```

If-komennon kanssa voidaan käyttää myös else-komentoa, joka määrä mitä tehdään jos if-komennon ehto ei täyty.
```processing
if (ehto) {
  suoritetaan jos ehto täyttyy
}
else {
  suoritetaan jos ehto ei täytty
}
```
Esim. edellinen ohjelma voidaan kirjoittaa myös näin.
```processing
void setup() {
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
}
```