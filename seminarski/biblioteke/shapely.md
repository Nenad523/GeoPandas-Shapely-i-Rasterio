> Pravila: pišem svojim riječima, u kratkim tačkama. Pišem dok radim, ne unaprijed.
> Ispod svake bilješke stavim link izvora i prepišem ga u izvori.md.
> Isječak koda ide samo ako sam ga sam pokrenuo. Prazno mjesto dopunim iz dokumentacije prije PDF-a.

# Shapely

## 1. Čemu služi i koje probleme rješava
- Biblioteka za rad sa pojedinačnim geometrijskim oblicima u Pythonu: tačka, linija, poligon.
- Bez nje bi za svaku operaciju (površina poligona, presjek dva oblika, provjera da li se preklapaju) trebalo ručno pisati geometrijske formule.
- Shapely daje gotove operacije (`buffer`, `intersection`, `difference`, `area`) koje se pozivaju jednom naredbom.
- Ograničenje po dizajnu: radi samo sa koordinatama kao brojevima — ne zna šta ti brojevi znače (stepeni ili metri), niti zna za atribute (ime opštine, šifru klase). Za koordinatne sisteme služi GeoPandas, a za atribute tabela.
- Zato je Shapely temelj: GeoPandas interno čuva oblike kao Shapely objekte, a Rasterio prima oblike preko Shapelyjeve `mapping()` funkcije.

## 2. Glavne karakteristike
- Radi sa jednim oblikom: jedan poligon, jedna tačka, jedan presjek. Nema tabele, nema kolona — samo geometrija.
- Pojedinačni oblik ne zna svoj koordinatni sistem; to dodaje tek GeoSeries ili GeoDataFrame.
- Radi samo ravan račun nad brojevima koordinata — ne zna ništa o obliku Zemlje. Zato presjek sa ivicom rastera treba raditi u stepenima, gdje je ivica prava linija.
- Nudi gotove tipove: `Point`, `Polygon`, `MultiPolygon`, `LineString` i druge, sa provjerom ispravnosti (`is_valid`).

## 3. Najvažnije mogućnosti (4 do 5, uz kratak isječak)
 
**Tipovi i osnovni oblici**
- `Point(dužina, širina)`: prva koordinata je x (dužina), druga y (širina). Izvori često pišu obrnuto (širina pa dužina), pa treba paziti na redoslijed.
- `box(lijevo, dolje, desno, gore)`: pravougaonik iz četiri broja (pravio sam okvir rastera).
 
**Odnosi i operacije nad oblicima**
- `intersection`: dio koji dva oblika dijele.
- `geometrija.buffer(r)` vraća poligon svih tačaka na udaljenosti do `r` od geometrije. Poluprečnik je u jedinicama koordinatnog sistema, pa buffer treba praviti u metričkom CRS-u (npr. EPSG:32634), ne u stepenima. Krug je aproksimiran mnogouglom, pa je površina blago manja od π·r².
- `veci.difference(manji)` vraća dio `veci` koji ne pripada `manji` — ono što ostaje kad se manji oblik "izreže" iz većeg. Koristim za prstenove: `krugovi_m.iloc[i].difference(krugovi_m.iloc[i-1])` daje pojas između dva poluprečnika, bez dvostrukog brojanja ćelija bliže centru.
- `difference` poredi dvije geometrije direktno, broj po broj, bez automatskog prevođenja CRS-a — obje moraju već biti u istom sistemu, inače rezultat nema smisla, bez upozorenja. Za razliku od toga, `buffer` prima samo jednu geometriju i jedan broj, pa pitanje "poklapanja CRS-a" tu ne postoji — bitno je samo da taj broj (poluprečnik) bude u istim jedinicama kao CRS te geometrije.
- `poligon.area` vraća površinu u kvadratnim jedinicama CRS-a.

## 4. Formati i tipovi podataka
- Tipovi oblika: Polygon (jedan komad) i MultiPolygon (više odvojenih komada, npr. Herceg Novi).

## 5. Prednosti i ograničenja
**Prednosti:**
- Jednostavan i čitljiv zapis geometrije — složene operacije (buffer, presjek, razlika) se rade jednom naredbom.
- Provjera ispravnosti oblika (`is_valid`) — otkriva probleme (npr. granica koja siječe samu sebe) prije nego što naprave tihu grešku.
 
**Ograničenja:**
- Ne zna koordinatni sistem: `buffer(5000)` u stepenima ne daje krug od 5 km, nego besmisleno veliku elipsu. CRS mora dodati GeoPandas.
- Ne zna za atribute: ne može zapamtiti da je poligon "Podgorica" ili da ima šifru "MNE-001" — za to služi tabela (GeoPandas).
- Operacije nad dva oblika (`difference`, `intersection`) ne provjeravaju da li su oblici u istom CRS-u — ako nisu, rezultat je pogrešan, bez upozorenja.

## 6. Odnos prema drugim bibliotekama
 
**mapping(): veza između Shapelyja i Rasterija**
- `mapping(geometrija)` pretvara Shapely geometriju u GeoJSON rječnik (`{'type': ..., 'coordinates': ...}`).
- Rasterio ne razumije Shapely objekte, ali razumije taj rječnik, pa `mapping()` služi kao prevodilac između dvije biblioteke.
- Koristim je pri isjecanju: `mask(src, [mapping(red.geometry)], crop=True)`. Lista je potrebna jer `mask` prima više oblika odjednom.
- Primjer: `mapping(Point(19.26, 42.44))` vraća `{'type': 'Point', 'coordinates': (19.26, 42.44)}`.
 
## Izvori
- Shapely dokumentacija: https://shapely.readthedocs.io/en/stable/