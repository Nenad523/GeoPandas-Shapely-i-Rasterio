> Pravila: pišem svojim riječima, u kratkim tačkama. Pišem dok radim, ne unaprijed.
> Ispod svake bilješke stavim link izvora i prepišem ga u izvori.md.
> Isječak koda ide samo ako sam ga sam pokrenuo. Prazno mjesto dopunim iz dokumentacije prije PDF-a.

# Shapely

## 1. Čemu služi i koje probleme rješava
(Podsjetnik: sa čim radi i šta bi bilo teško bez nje)

## 2. Glavne karakteristike
(Podsjetnik: na čemu je zasnovana, radi li sa jednim oblikom ili sa tabelom, poznaje li koordinatne sisteme i atribute)

## 3. Najvažnije mogućnosti (4 do 5, uz kratak isječak)
(Podsjetnik: tipovi geometrija, bafer, presjek/unija/razlika, provjere odnosa, provjera valjanosti geometrije)

## 4. Formati i tipovi podataka
(Podsjetnik: tekstualni i binarni zapis geometrija, veza sa GeoJSON-om)

## 5. Prednosti i ograničenja
(Podsjetnik: šta je jednostavno, a šta ne zna. Dopuni iz dnevnika.)

## 6. Odnos prema drugim bibliotekama
(Podsjetnik: ko koristi Shapely i kako se njegovi oblici predaju drugima)

## Izvori
-

__________________________________________________________________________________________________________

## 2. Glavne karakteristike
- Pojedinačni oblik ne zna svoj koordinatni sistem; to dodaje tek GeoSeries ili GeoDataFrame.

## 3. Najvažnije mogućnosti
- `box(lijevo, dolje, desno, gore)`: pravougaonik iz četiri broja (pravio sam okvir rastera).
- `intersection`: dio koji dva oblika dijele.
- `geometrija.buffer(r)` vraća poligon svih tačaka na udaljenosti do `r` od geometrije. Poluprečnik je u jedinicama koordinatnog sistema, pa buffer treba praviti u metričkom CRS-u (npr. EPSG:32634), ne u stepenima. Krug je aproksimiran mnogouglom, pa je površina blago manja od π·r².
- `poligon.area` vraća površinu u kvadratnim jedinicama CRS-a.

## difference(): prsten od dva kruga

- `veci.difference(manji)` vraća dio `veci` koji ne pripada `manji` — ono što ostaje kad se manji oblik "izreže" iz većeg.
- Koristim za prstenove: `krugovi_m.iloc[i].difference(krugovi_m.iloc[i-1])` daje pojas između dva poluprečnika, bez dvostrukog brojanja ćelija bliže centru.
- Za razliku od `buffer`, ovdje oba oblika moraju biti u istom CRS-u (ovdje metri), jer se poredi njihova stvarna geometrija, ne samo udaljenost od tačke.
- `difference` poredi dvije geometrije direktno, broj po broj, bez automatskog prevođenja CRS-a — obje moraju već biti u istom sistemu, inače rezultat nema smisla (bez upozorenja). `buffer` prima samo jednu geometriju i jedan broj, pa pitanje "poklapanja CRS-a" tu ne postoji — bitno je samo da taj broj (poluprečnik) bude u istim jedinicama kao CRS te geometrije.

## 4. Formati i tipovi podataka
- Tipovi oblika: Polygon (jedan komad) i MultiPolygon (više odvojenih komada, npr. Herceg Novi).

## 5. Prednosti i ograničenja
- Radi samo ravan račun nad brojevima koordinata. Zato presjek sa ivicom rastera treba raditi u stepenima, gdje je ivica prava linija.
- `Point(dužina, širina)`: prva koordinata je x (dužina), druga y (širina). Izvori često pišu obrnuto, pa treba paziti na redoslijed.
__________________________________________________________________________________________________________

## mapping(): veza između Shapelyja i Rasterija

- `mapping(geometrija)` pretvara Shapely geometriju u GeoJSON rječnik
  (`{'type': ..., 'coordinates': ...}`).
- Rasterio ne razumije Shapely objekte, ali razumije taj rječnik,
  pa `mapping()` služi kao prevodilac između dvije biblioteke.
- Koristim je pri isjecanju: `mask(src, [mapping(red.geometry)], crop=True)`.
  Lista je potrebna jer `mask` prima više oblika odjednom.
- Primjer: `mapping(Point(19.26, 42.44))` vraća
  `{'type': 'Point', 'coordinates': (19.26, 42.44)}`.
