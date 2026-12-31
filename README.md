# Šetnja stanom

Interaktivna 3D šetnja kroz obje etaže mog stana: dnevni boravak, blagovaonicu, kuhinju, stepenice i donju etažu sa spavaćim sobama. Služi za isprobavanje namještaja, boja i rasvjete prije kupnje.

**Otvori:** https://petarlovricc.github.io/stan/

## Instalacija na mobitel

Na iPhoneu otvori link u **Safariju**, stisni **Podijeli** i odaberi **Dodaj na početni zaslon**. Na početnom zaslonu pojavi se ikona **Stan**. Kad je otvoriš, šetnja se prikaže preko cijelog ekrana, bez Safarijeve trake, a radi i kad okreneš mobitel vodoravno.

Na Androidu otvori link u Chromeu, otvori izbornik **⋮** i odaberi **Dodaj na početni zaslon**.

## Upravljanje

| | Mobitel | Računalo |
|---|---|---|
| Hodanje | joystick dolje lijevo | W A S D ili strelice |
| Gledanje | povuci prstom po ekranu | povuci mišem |
| Brzi skok | gumbi Ulaz, Kauč i stolić, Sofa, TV zid, Blagovaonica, Kuhinja | isto |

**Glavni gumbi:**
- **Uredi** otvara uređivanje: dodirni komad i povuci ga, okreni, kopiraj ili ukloni. **+ Dodaj** ubacuje nove komade (krevet, ormar, komoda, stol…) po tvojim mjerama, a **Tlocrt** prikazuje etažu odozgo. Razmaci do zidova i drugih komada pišu u centimetrima. Gumb **Regal** u opcijama na istom zidu mijenja Shtef 03 i Kave Home Adumu (100 × 40 × 65,5 cm) u tamnom hrastu, hrastu i bordo laku. Uz Adumu dolazi slika 70 × 100 cm, a gumb **Slika** mijenja motiv ili je miče. Početni izgled ima Match XL s ležaljkom, bordo Adumu sa slikom, fikus, Nymåne i kuhinju u greigeu. Regalu Shtef mijenjaš kompoziciju i visinu od poda, a male stvari vučeš s police na policu ako po visini stanu.
- **Večer / Dan** mijenja dnevno svjetlo i večernju rasvjetu.
- **Sjedni** spušta pogled na visinu sjedenja.
- **Odluke** prikazuje popis odluka o uređenju s obrazloženjem.
- **⤢ Horizontalno** okreće šetnju za 90°, za gledanje vodoravno dok je zakretanje ekrana zaključano.

**Svjetla ▾** sadrži prekidač za svaku lampu i dimmer za stropnu lampu:
- Tidal (strop)
- Onda (stol)
- podna lampa uz kauč
- Økensand (kut)

Kut uz kuhinjski prozor ima kamen do stropa, policu od tamnog hrasta u obliku slova L s LED trakom na 150 cm i mjesto za aparat za kavu. U **Uredi** se polica s aparatom može ukloniti.

U kuhinji **dodirni ladicu, vrata ili uređaj** da se otvori (na računalu klik ili tipka E). **Opcije → Kuhinja: otvori sve** otvara što se može istodobno otvoriti bez sudara. Okovi su Blum: LEGRABOX, CLIP top BLUMOTION, AVENTOS HK top i SPACE TWIN. Raspored: tri ladice od 104 cm i izvlačni element od 26 cm, indukcija od 60 cm na osi ladica, jedna široka ladica ispod sudopera i otvorena kamena niša ispod elementa s bojlerom.

**Opcije ▾** sadrži izbore:
- Tidal 60 / 45
- podna lampa Nymåne / IKEA PS 2026 / Arigato
- kauč: Match XL s ležaljkom 175 / Aire / Match XL / Match L s ležaljkom 165
- TV 55" / 65"
- boja lampi Onda
- drvo: natural oak / european walnut
- gornji kuhinjski elementi: greige / hrast / orah
- zavjese

Postavke se pamte na uređaju (lokalno u pregledniku).

## Namještaj u šetnji

| Prostor | Komad |
|---|---|
| Dnevni boravak | Prostoria Match XL s ležaljkom, 240 × 100, ležaljka 175, tkanina Orsetto 01/2 |
| | za usporedbu: Aire 110 s otokom 90, Match XL 240 × 100 s otokom 83 × 100 i Match L s ležaljkom 240 × 165 (gumb „Kauč”) |
| | Prostoria Polygon stolić Ø72 |
| | Linie Design Asko tepih 200 × 300, Steel |
| TV zid | Calligaris Lake 225 (CS6076-7), P12 Smoke, keramička ploča Bronze |
| | Sony Bravia 6 OLED 65" (ili 55") |
| Blagovaonica | Calligaris Silhouette 160 × 90, bronca |
| | 6 × Calligaris Oleandro, Hemp (šesta stoji u ulazu) |
| Rasvjeta | Lodes Tidal 60, champagne, s dimmerom |
| | Grupa Onda × 2 |
| | IKEA Nymåne, 3 reflektora |
| | IKEA Økensand |
| Ostalo | bijele lanene zavjese, pod usklađen s postojećim laminatom |

Mjere namještaja su iz tehničkih listova i modela proizvođača (OBJ, SKP i DWG). Stan je izmodeliran prema tlocrtu. Šetnja je ilustracija za odlučivanje, a ne izvedbeni projekt. Prije narudžbe sve mjere treba provjeriti na licu mjesta.

## Datoteke

| Datoteka | Sadržaj |
|---|---|
| `index.html` | cijela aplikacija (Three.js r128 s cdnjs) |
| `data.json` | geometrija namještaja i zidova |
| `bake.json`, `lm_*.webp` | unaprijed izračunato dnevno svjetlo i svjetlo svake lampe |
| `match.json`, `match_l.json`, `match_xl.json` | Prostoria Match XL i oba Matcha s ležaljkom, učitava se tek kad se odabere |
| `shtef_NN.json` | Prostoria Shtef, 12 kompozicija u tvorničkim mjerama |
| `le_*.webp`, `probes.json` | svjetlo praznog stana, za pomaknut i dodan namještaj |
| `floor.jpg`, `tread.jpg`, `marble.jpg`, `orsetto*.jpg` | pod, gazišta, kupaonske pločice i tkanina kauča |
| `pano.jpg` | ilustracija pogleda kroz prozor |
| `oak.jpg`, `walnut.jpg`, `ceramic.jpg` | teksture drva i keramike |
| `tvscreen.jpg` | slika na ekranu televizora |
| `manifest.webmanifest`, `icon-*.png` | postavke i ikone za instalaciju na početni zaslon |

Lokalno se pokreće tako da se u mapi repozitorija pokrene web poslužitelj, npr. `python3 -m http.server`, pa se otvori `http://localhost:8000`. Stranica mora ići preko poslužitelja jer se podaci učitavaju preko `fetch`, pa ne radi kad se `index.html` otvori izravno kao datoteka.

Modeli namještaja izvedeni su iz datoteka proizvođača (Prostoria, Calligaris) i ovdje su samo za osobnu uporabu.

Na mobitelu su svi gumbi u izborniku **☰** gore lijevo. Zatvori se sam kad nešto odabereš ili dodirneš sobu.
