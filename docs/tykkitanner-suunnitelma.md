# Tykkitanner: suunnitelma

Vuoropohjainen, sivulta kuvattu tykkipeli Scorched Earthin hengessä. Pelaajat säätävät kulman ja voiman, ampuvat palikoista rakennetun maaston yli ja ostavat kierrosten välissä parempia ammuksia ja varusteita.

## 1. Lähtökohdat

| Asia | Päätös |
|---|---|
| Pelin nimi | Tykkitanner (kansio tai repositorio: `tykkitanner`) |
| Kohderyhmä | Alakouluikäiset |
| Pelimuodot | 2–4 pelaajaa samalla laitteella, kukin ihminen tai tietokone |
| Laitteet | Tietokone ja tabletti (vaakasuunta) |
| Tähtäys | Kulma- ja voimasäätimet |
| Ominaisuudet | Erilaiset ammukset, rahat ja kauppa, kilvet ja varusteet, tuuli |
| Ulkoasu | Retro-pikseligrafiikka, palikkamaailma |
| Tekniikka | Yksi HTML-tiedosto, Canvas 2D, tavallinen JavaScript, ei kirjastoja |
| Äänet | Vasta myöhemmässä vaiheessa, mutta niihin varaudutaan alusta asti |

**Ei mukana:** verkkopeli, puhelimen näytölle sovitettu käyttöliittymä, käyttäjätilit.

### Oletukset, jotka voi vielä muuttaa

- Pelaajia on enintään neljä.
- Ottelu kestää oletuksena 3 kierrosta (valittavissa 1, 3 tai 5).
- Alla olevat hinnat, vahingot ja fysiikka-arvot ovat lähtöarvoja, jotka säädetään pelaamalla.

## 2. Teema

Palikkamaailma tuo Minecraftin mieleen, mutta grafiikka, äänet ja nimet tehdään itse. Minecraftin tekstuureja, hahmoja, logoa tai nimeä ei käytetä, joten pelin julkaiseminen on mutkattomampaa.

- Maasto: ruoho, multa, kivi ja pohjakivi
- Tykit: pelaajan värinen kärry, jossa on puinen runko ja metallinen putki
- Raha: kristallit
- Taivas: vaihtuva vuorokaudenaika kierroksittain (päivä, iltarusko, yö)

## 3. Pelin kulku

```text
Aloitusvalikko → Kierros 1 → Kauppa → Kierros 2 → Kauppa → ... → Lopputulos
```

### Vuoron tilat

```text
TÄHTÄYS → LENTO → RÄJÄHDYS → PUTOAMINEN → TARKISTUS → seuraavan pelaajan TÄHTÄYS
                                              └→ KIERROS PÄÄTTYY
```

Säätimet toimivat vain `TÄHTÄYS`-tilassa ja vain, kun vuorossa on ihminen.

### Säännöt

- Jokaisella tykillä on 100 kestopistettä kierroksen alussa.
- Kierros päättyy, kun jäljellä on enintään yksi tykki. Jos viimeiset tuhoutuvat yhtä aikaa, kierros on tasapeli.
- Ottelun voittaa eniten kierroksia voittanut. Tasatilanteen ratkaisee koko ottelussa tehty vahinko.
- Aloittava pelaaja vaihtuu joka kierroksella.
- Oma ammus voi vahingoittaa myös ampujaa.
- Tuuli arvotaan jokaisen vuoron alussa.

## 4. Näyttö ja ohjaus

Pelialue piirretään 512 × 288 pikselin tarkkuudella ja skaalataan näytölle ilman pehmennystä (`imageSmoothingEnabled = false`, `image-rendering: pixelated`). Kuvasuhde säilyy.

Valikot, säätimet ja kauppa tehdään tavallisina HTML-elementteinä canvasin ympärille. Ne ovat terävämpiä ja helpompia käyttää sormella kuin canvasiin piirretyt.

```text
┌───────────────────────────────────────────────┐
│ Pelaaja 1 ♥ 80 ◆ 450      Tuuli → 12          │
│                                               │
│                   PELIALUE                    │
│                                               │
├───────────────────────────────────────────────┤
│ Kulma  [−] ────●──── [+] 45°    [Ammus ▾]     │
│ Voima  [−] ──────●── [+] 70     [  AMMU!  ]   │
└───────────────────────────────────────────────┘
```

| Toiminto | Kosketus tai hiiri | Näppäimistö |
|---|---|---|
| Kulma 0–180° | Liukusäädin, − ja + | ← → |
| Voima 0–100 | Liukusäädin, − ja + | ↑ ↓ |
| Tarkka säätö | − ja + (yksi askel) | Shift + nuoli |
| Ammuksen valinta | Kuvakevalikko | 1–6 |
| Ammu | Painike | Välilyönti |

- Painikkeiden koko on vähintään 48 × 48 CSS-pikseliä.
- Kulma 0° osoittaa oikealle, 90° ylös ja 180° vasemmalle.
- Peli muistaa kunkin pelaajan edellisen kulman ja voiman.
- Tekstiä on vähän, ja kuvakkeet kertovat pääasiat.
- **Tähtäysapu** valitaan pelaajakohtaisesti: pois, lyhyt tai pitkä pisteviiva. Näin eri-ikäiset voivat pelata tasaisemmin.
- Pystyasennossa peli pyytää kääntämään tabletin.

## 5. Maasto

Maasto on 64 × 36 ruudun taulukko, ja yksi palikka on 8 × 8 pikseliä. Palikkaruudukko sopii teemaan paremmin kuin pikselintarkka korkeuskartta.

```js
const COLS = 64, ROWS = 36, BLOCK = 8;
const AIR = 0, GRASS = 1, DIRT = 2, STONE = 3, BEDROCK = 4;
const world = new Uint8Array(COLS * ROWS);
```

**Luonti**

1. Lasketaan pinnan korkeus summaamalla muutama satunnainen siniaalto.
2. Täytetään sarakkeet: ruoho pintaan, sen alle multaa, sitten kiveä ja alimmaksi pohjakivi.
3. Sijoitetaan tykit tasavälein pienellä satunnaisuudella ja tasoitetaan niiden alusta.

Satunnaisluvut tulevat siemenluvusta, jotta saman kentän voi luoda uudelleen testausta varten.

**Räjähdys**

- Multa ja ruoho tuhoutuvat koko säteeltä.
- Kivi tuhoutuu vain säteen sisemmältä puolikkaalta.
- Pohjakivi ei tuhoudu.

**Putoaminen**

- Tykki putoaa, kunnes sen alla on kiinteä palikka.
- Ilmaan jääneet palikat putoavat suoraan alas. Tykki kannattelee päällensä kertyneitä palikoita.
- Tykki kestää yhden palikan pudotuksen. Sen jälkeen jokainen palikka vie 3 kestopistettä.

**Hautautunut tykki** voi ampua: laukaus raivaa ensin piipun edestä yhden palikan vahingoittamatta tykkiä. Näin kukaan ei jää jumiin.

## 6. Fysiikka

| Vakio | Lähtöarvo |
|---|---|
| Aika-askel | 1/120 s |
| Painovoima | 200 px/s² |
| Lähtönopeus täydellä voimalla | 360 px/s |
| Tuulen kiihtyvyys enintään | ±40 px/s² (helppo tila ±20) |

Täysi voima 45 asteen kulmassa kantaa tyynessä noin 650 pikseliä, eli hieman koko kentän yli. Ammus liikkuu askeleessa noin 3 pikseliä, joten se ei hyppää 8 pikselin palikan läpi.

```js
function launch(tank, angleDeg, power) {
  const a = angleDeg * Math.PI / 180;
  const v = 360 * power / 100;
  return {
    x: tank.muzzleX,
    y: tank.muzzleY,
    vx: Math.cos(a) * v,
    vy: -Math.sin(a) * v
  };
}

function step(p, wind) {
  p.vx += wind * DT;
  p.vy += GRAVITY * DT;
  p.x += p.vx * DT;
  p.y += p.vy * DT;
}
```

- Ammus saa lentää kuvan yläreunan yli. Reunassa näkyy silloin nuoli sen kohdalla.
- Laukaus päättyy ohi, kun ammus on yli 64 pikseliä sivureunan ulkopuolella.
- Vahinko pienenee tasaisesti räjähdyksen reunaa kohti. Etäisyys mitataan tykin lähimpään reunaan, joten suora osuma tekee täyden vahingon.

## 7. Ammukset ja varusteet

### Ammukset

| Ammus | Vaikutus | Säde (palikkaa) | Vahinko | Hinta |
|---|---|---:|---:|---:|
| Kivikuula | Perusammus, rajaton määrä | 2 | 35 | 0 |
| Multakuorma | Kasaa multaa ja hautaa vastustajan | 3 | 0 | 200 |
| Limapallo | Pomppaa enintään kolme kertaa | 2 | 40 | 350 |
| Iso pommi | Suuri räjähdys | 4 | 60 | 400 |
| Kolmoislaukaus | Jakautuu kolmeen osaan lakipisteessä | 2 | 3 × 25 | 500 |
| Porakuula | Porautuu 4 palikkaa ennen räjähdystä | 3 | 55 | 600 |

### Varusteet

| Varuste | Vaikutus | Hinta |
|---|---|---:|
| Laskuvarjo | Estää yhden putoamisen vahingon | 150 |
| Puukilpi | Ottaa vastaan 30 vahinkoa | 300 |
| Korjaussarja | Palauttaa 30 kestopistettä, käyttö vie vuoron | 400 |
| Rautakilpi | Ottaa vastaan 60 vahinkoa | 600 |

Kilpi ja laskuvarjo valitaan kaupassa ja toimivat itsestään seuraavalla kierroksella. Vain yksi kilpi voi olla käytössä kerrallaan. Käyttämättömät ammukset ja varusteet säilyvät ottelun loppuun.

### Kristallit

| Tapahtuma | Palkkio |
|---|---:|
| Kierrokseen osallistuminen | 500 |
| Yksi piste vahinkoa vastustajalle | 10 |
| Vastustajan tuhoaminen | 250 |
| Kierroksen voitto | 500 |

Osallistumispalkkio pitää myös häviäjän mukana kaupankäynnissä. Oman tykin vahingoittamisesta ei saa palkkiota.

Ammukset ja varusteet määritellään datana, jotta uusia voi lisätä ilman muutoksia kauppaan tai valikoihin:

```js
const WEAPONS = {
  stone: { name: 'Kivikuula', price: 0,   radius: 2, damage: 35, behavior: 'basic' },
  slime: { name: 'Limapallo', price: 350, radius: 2, damage: 40, behavior: 'bounce', bounces: 3 }
};
```

## 8. Tietokonevastustaja

1. Käy läpi kulmat ja voimat harvalla ruudukolla ja simuloi jokaisen laukauksen samalla `step`-funktiolla kuin pelissä.
2. Pisteyttää tuloksen: vahinko vastustajille miinus vahinko itselle. Jos mikään ei osu, lähin ohilaukaus voittaa.
3. Lisää valittuun laukaukseen satunnaisvirheen.
4. Odottaa noin sekunnin ja kääntää piippua näkyvästi ennen laukausta.

| Taso | Kulmavirhe | Voimavirhe | Ostokset |
|---|---:|---:|---|
| Helppo | ±8° | ±10 | Vain halpoja ammuksia |
| Tavallinen | ±4° | ±5 | Satunnaisesti sopivia |
| Vaikea | ±1,5° | ±2 | Kilpi ensin, sitten tehokkain ammus |

Simulointi ei saa muuttaa pelin oikeaa maastoa eikä tykkejä. Jos laskenta nykii tabletilla, se jaetaan usealle ruudunpäivitykselle.

## 9. Koodin rakenne

Yhden tiedoston sisällä osat pidetään erillään tässä järjestyksessä:

1. **Vakiot ja data:** fysiikka, ammukset, varusteet, väripaletti
2. **Pelilogiikka:** maasto, ammukset, vahinko, talous, tilakone
3. **Tekoäly**
4. **Piirto:** maasto, tykit, ammukset, partikkelit
5. **Käyttöliittymä:** valikot, säätimet, kauppa
6. **Äänet:** aluksi tyhjä `playSound(name)`-funktio
7. **Pelisilmukka**

Periaatteet:

- Pelilogiikka ei käytä canvasia eikä DOMia.
- Maasto piirretään erilliselle canvasille ja päivitetään vain sen muuttuessa.
- Pikseligrafiikka määritellään koodissa pieninä taulukkoina, joten kuvatiedostoja ei tarvita.
- Asetukset ja pelaajien nimet tallennetaan `localStorage`en `try/catch`-lohkossa. Peli toimii myös ilman tallennusta.
- Osoitteen parametri `?test=1` ajaa logiikan testit ja näyttää tuloksen.

## 10. Toteutusvaiheet

### Vaihe 1: Laukaus toimii
- [x] Canvas, skaalaus ja pelisilmukka
- [x] Palikkamaaston luonti ja piirto
- [x] Yksi tykki, kulma- ja voimasäätimet
- [x] Ammuksen lento, osuma ja kraatteri

**Valmis, kun** tykillä voi ampua ja maasto hajoaa sekä tietokoneella että tabletilla.

### Vaihe 2: Pelattava kaksinpeli
- [ ] Tilakone, vuorot ja tuuli
- [ ] Kestopisteet, vahinko ja putoaminen
- [ ] Kierroksen voitto ja uusi kierros
- [ ] Tähtäysapu

**Valmis, kun** kaksi pelaajaa voi pelata kierroksen alusta loppuun. *Tässä kohtaa kannattaa pelata lasten kanssa ja säätää arvoja ennen jatkamista.*

### Vaihe 3: Koko ottelu ja tietokonevastustaja
- [ ] Aloitusvalikko: 2–4 pelaajaa, ihminen tai tietokone, nimi ja väri
- [ ] Useita kierroksia ja lopputulos
- [ ] Tietokonevastustajan kolme tasoa

**Valmis, kun** ottelun voi pelata millä tahansa ihmisten ja tietokoneiden yhdistelmällä.

### Vaihe 4: Ammukset ja kauppa
- [ ] Kristallit ja palkkiot
- [ ] Viisi erikoisammusta
- [ ] Kauppa, kilvet ja muut varusteet
- [ ] Tietokoneen ostokset

**Valmis, kun** jokaista tuotetta voi ostaa ja käyttää, eikä mikään niistä ole selvästi muita parempi.

### Vaihe 5: Viimeistely
- [ ] Partikkelit, savuvana ja ruudun tärähdys (tärähdyksen voi poistaa)
- [ ] Vuorokaudenajat ja viimeistelty pikseligrafiikka
- [ ] Lyhyt kuvallinen ohje ensimmäisellä pelikerralla

### Vaihe 6: Äänet
- [ ] Laukaus, lento, räjähdys, osuma, osto ja voitto
- [ ] Äänet luodaan Web Audio API:lla ilman äänitiedostoja
- [ ] Mykistyspainike ja äänenvoimakkuus

Selaimet sallivat äänen vasta käyttäjän painalluksen jälkeen, joten äänet käynnistetään **Aloita peli** -painikkeesta.

## 11. Testattavat asiat

- Sama siemenluku, kulma, voima ja tuuli tuottavat aina saman osumakohdan.
- Kivi, multa ja pohjakivi hajoavat sääntöjen mukaan.
- Räjähdyksen jälkeen ilmaan ei jää palikoita eikä tykkejä.
- Kilpi vähentää vahinkoa ennen kestopisteitä, ja ylimenevä osa osuu tykkiin.
- Tykin tuhoutuminen omaan laukaukseen ja kaikkien tuhoutuminen yhtä aikaa toimivat oikein.
- Hautautunut tykki pystyy ampumaan.
- Rahat eivät mene kaupassa miinukselle.
- Peli pyörii sujuvasti tabletilla neljällä pelaajalla.
- Kosketus ei vieritä tai zoomaa sivua kesken pelin.

## 12. Myöhempiä ideoita

- Lisää ammuksia, esimerkiksi ilotulitusraketti tai jääpallo
- Erilaisia maailmoja: aavikko, lumi ja luola
- Joukkuepeli 2 vastaan 2
- Oma kenttäeditori
