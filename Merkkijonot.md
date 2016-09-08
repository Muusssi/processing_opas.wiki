<h3>String</h3>
<code> String </code> eli merkkijono on muuttuja tyyppi, johon talletetaan tekstiä. Tervehdys "Moi maailma!" voidaan tallettaa viesti-nimiseen muuttujaan näin: <code>String viesti = "Moi maailma!";</code> Teksti voi olla myös tyhjä, jolloin kirjoitetaan <code>String tyhja = "";</code> Merkkijonoja voi yhdistellä eli tallettaa peräkkäin käyttämällä plus merkkiä. Esim. seuraava ohjelma tulostaa ensiksi tyhjän rivin ja sitten tekstit "Moi", "Hei kaikki" ja "Hei kaikki ihmiset!".
<pre>
'''processing
String viesti = "";
String toinen_viesti = "Hei kaikki";
String loppu = " ihmiset!";

println(viesti); // tulostaa tyhjän rivin
viesti = "Moi.";
println(viesti); // tulostaa "Moi."
println(toinen_viesti); // tulostaa "Hei kaikki"
viesti = toinen_viesti + loppu; // "Hei kaikki" + " ihmiset!"
println(viesti); // tulostaa "Hei kaikki ihmiset!"
'''</pre>