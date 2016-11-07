TUI eli Tommin UI-kirjasto sisältää erilaisia syötteiden käsittelyssä auttavia toimintoja. Uusin versio on 1.0 ja sen voi ladata [täältä](https://github.com/Muusssi/processing_opas/releases/tag/tui-1.0)

<a name="Nappitarkkailija"></a>
<h2>Nappitarkkailija</h2>
Nappitarkkailija on työkalu, joka seuraa mikä painike on painettuna ja mikä ei. Se tekee pelin ohjauskomentojen käsittelystä sujuvampaa.

Jotta tarkkailijan saa käyttöön tulee seuraavat asiat lisätä ohjelmaasi.

<a name="Nappitarkkailija.aloita()"></a>
<h4>Nappitarkkailija.aloita(this);</h4>
Kutsu tätä funktioita setup()-metodissa kertoaksesi mitä ohjelmaa tarkkailija tarkkailee.

<a name="Nappitarkkailija.huomaa_painallus()"></a>
<h4>Nappitarkkailija.huomaa_painallus();</h4>
Kutsu tätä funktioita keyPressed()-metodissa kertoaksesi sille, että jotakin nappia on painettu.

```processing
void keyPressed() {
    Nappitarkkailija.huomaa_painallus();
}
```

<a name="Nappitarkkailija.huomaa_vapautus()"></a>
<h4>Nappitarkkailija.huomaa_vapautus();</h4>
Kutsu tätä funktioita keyReleased()-metodissa kertoaksesi sille, että jokin nappi on vapautettu.

```processing
void keyReleased() {
    Nappitarkkailija.huomaa_vapautus();
}
```


Kun nämä funktiokutsut ovat paikallaan niin voit missä tahansa ohjelmassasi kysyä tarkkailijalta onko jokin nappi painettuna vai ei.
<a name="Nappitarkkailija.painettu()"></a>
<h4>Nappitarkkailija.painettu(napin numero tai merkki);</h4>
Tämä funktio kertoo onko kysytty nappi painettuna vai ei. Argumentti voi olla napin koodi numero tai kirjain (huomaa käytä isoa kirjainta)

Esimerkki Nappitarkkailijan käytöstä:

```processing
import tui.*;

void setup() {
  size(400, 300);
  Nappitarkkailija.aloita(this);
}

void draw() {
  background(200);
  if (Nappitarkkailija.painettu('A')) {
    background(255, 0, 0);
  }
  // Shift
  if (Nappitarkkailija.painettu(16)) {
    background(0, 255, 0);
  }
}

void keyPressed() {
  Nappitarkkailija.huomaa_painallus();
}

void keyReleased() {
  Nappitarkkailija.huomaa_vapautus();
}
```




