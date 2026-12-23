# Tykkitanner

Vuoropohjainen tykkipeli selaimeen. Määrittely ja vaiheiden tarkistuslista: `docs/tykkitanner-suunnitelma.md`.

## Rajaukset

- Koko peli on tiedostossa `index.html`. Ei kirjastoja, käännösvaihetta eikä ulkoisia tiedostoja.
- Pelilogiikka (osa 2) ei käytä canvasia eikä DOMia.
- Säädettävät arvot ovat vakioina tiedoston alussa.
- Käyttöliittymän tekstit suomeksi, koodin nimet ja kommentit englanniksi.
- Ei Minecraftin grafiikkaa, nimiä tai ääniä.
- Toteutetaan yksi vaihe kerrallaan. Seuraava aloitetaan vasta käyttäjän pyynnöstä.

## `index.html`:n rakenne

1. Vakiot ja data
2. Pelilogiikka: `createGame`, `fire`, `updateGame`, `simulateShot`, `explodeTerrain`
3. Tekoäly (tyhjä, vaihe 3)
4. Piirto: maasto omalla canvasillaan, päivitys kun `worldVersion` muuttuu
5. Käyttöliittymä
6. Äänet: tyhjä `playSound(name)`; logiikka lisää äänten nimet `game.events`-listaan
7. Pelisilmukka, sitten testit ja käynnistys

## Päätökset, jotka tarkentavat suunnitelmaa

- Kulmasäädin on peilattu (180° vasemmalla), jotta se liikkuu samaan suuntaan kuin piippu.
- Nuolinäppäin muuttaa arvoa 5, Shift + nuoli ja painikkeet 1.
- Räjähdyksen etäisyys mitataan osumapisteestä palikan keskipisteeseen, raja mukaan lukien.
- Laukaus on ohi myös, kun ammus putoaa kentän alareunan alle.
- Vaiheessa 1 palikat ja tykki jäävät leijumaan ja tuuli on 0. Vaihe 2 jatkaa funktiosta `endTurn`.

## Ajaminen ja testit

- Peli: avaa `index.html` selaimessa. `?seed=123` toistaa saman kentän.
- Testit: avaa `index.html?test=1`. Tulos näkyy sivulla ja otsikossa (`Testit: n/n läpi`).
- Tabletti: `python -m http.server 8000` projektin kansiossa, sitten tabletilla `http://<tietokoneen IP>:8000`.
- Uusi logiikka saa testin `runTests`-funktioon.
