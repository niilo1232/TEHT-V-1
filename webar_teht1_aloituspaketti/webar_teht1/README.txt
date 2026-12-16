# WebAR-tehtävä 1 – 3D-auton esittely

Tämä on aloitusversio WebAR-sovelluksesta. Se käyttää:
- AR.js + A-Frame
- Khronos Groupin ToyCar-esimerkkimallia (glTF/GLB, CC0)
- kolmea malliin sijoitettua napautettavaa hotspot-pistettä

## Käyttö paikallisesti
1. Avaa kansio VS Codessa.
2. Käynnistä Live Server -laajennuksella `index.html`.
3. Testaa ensin tietokoneen selaimessa (kameralupa tarvitaan).
4. Puhelimella sivu pitää avata HTTPS-yhteydellä. GitHub Pages sopii tähän.

## GitHub Pages -julkaisu
1. Luo GitHubiin uusi Public repository, esim. `webar-teht1`.
2. Lataa `index.html` repositorion juureen.
3. Avaa repositorion Settings -> Pages.
4. Valitse Deploy from a branch, branch `main`, folder `/ (root)`, Save.
5. Odota julkaisua ja avaa GitHub Pagesin antama HTTPS-osoite puhelimella.
6. Salli kameran käyttö.

## Marker
Sovellus käyttää AR.js:n valmista HIRO-merkkiä (`preset="hiro"`).
Tulosta HIRO-merkki AR.js:n marker-esimerkistä tai avaa se toisella näytöllä:
https://ar-js-org.github.io/AR.js-Docs/marker-based/

## Hotspotit
1. Moottori
2. Ohjaamo
3. Renkaat

Napauta värillisiä pisteitä kameranäkymässä. Jos pisteet eivät osu auton osiin täydellisesti, niiden sijaintia voi säätää `position`-arvoilla `index.html`-tiedostossa.

## Mallin lähde ja lisenssi
Khronos Group, glTF Sample Assets – ToyCar:
https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar
Mallin lisenssi on CC0 (Public Domain Dedication) malliluettelon mukaan.

## Palautus
Kun sovellus toimii puhelimessa:
1. Tee puhelimen näytöstä enintään 1 minuutin tallenne.
2. Näytä kameralla merkki, 3D-malli ja napauta kaikki kolme hotspotia.
3. Lataa video YouTubeen (Unlisted).
4. Lisää videon linkki PDF:ään nimellä `Etunimi_Sukunimi_teht1.pdf`.
