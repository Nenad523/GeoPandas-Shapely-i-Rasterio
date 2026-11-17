# Teorija: osnove

> Pravila: svojim riječima, u kratkim tačkama. Pišem dok učim.
> Ispod svake bilješke link izvora, pa isti prepišem u izvori.md.

## 1.1 Geoprostorni podaci, vektor i raster
(Podsjetnik: šta su geoprostorni podaci, razlika vektor/raster, primjer iz mog rada: granice opština i WorldCover)

## 1.2 Koordinatni sistemi
(Podsjetnik: geografski naspram projektovanog, jedinice, zašto vektor i raster moraju biti u istom sistemu, zašto se bafer pravi u metrima, EPSG kodovi)

## 1.3 Python u GIS-u
(Podsjetnik: zašto Python, šta rade tri biblioteke ukratko, prelaz na dio 2)

## 3.1 Podaci za primjer: WorldCover klase i NoData
(Podsjetnik: šifre klasa i šta znače, šta je NoData i zašto se izbacuje iz brojanja)

## Izvori
-

_______________________________________________________________________________________________

## 1.1 Geoprostorni podaci, vektor i raster

### Šta su geoprostorni podaci
- Podaci koji pored opisa pojave sadrže i njen položaj na Zemlji, izražen koordinatama u određenom koordinatnom sistemu.
- Bez koordinatnog sistema brojevi nemaju značenje, jer isti brojevi znače različita mjesta u različitim sistemima.
- Dvije osnovne vrste: vektor i raster.

### Vektor
- Opisuje oblike preko koordinata njihovih tačaka: tačka (npr. grad), linija (rijeka, put) i poligon (granica opštine).
- Uz svaki oblik ide tabela sa atributima (npr. ime i ISO šifra opštine).
- Uvećan ostaje oštar, a preciznost zavisi od broja tačaka.
- Prikladan za predmete sa jasnim rubom (granice, putevi, zgrade).
- Primjeri formata: GeoJSON, Shapefile, GeoPackage. [provjeriti izvorom]

### Raster
- Mreža ćelija (piksela), a svaka ćelija ima jednu vrijednost (šifra zemljišta, visina, temperatura, boja). Položaj ćelije se zna iz njenog mjesta u mreži i podataka o položaju rastera.
- Uvećan pokazuje kvadratiće, a preciznost zavisi od veličine ćelije (rezolucija).
- Prikladan za pojave koje se neprekidno mijenjaju (visina, vegetacija, satelitski snimak).
- Primjer formata: GeoTIFF. [provjeriti izvorom]

### Razlika u jednoj tabeli
| | Vektor | Raster |
|---|--------|--------|
| Šta čuva | oblike preko koordinata | vrijednosti u mreži ćelija |
| Uvećano | oštar | vide se ćelije |
| Preciznost | broj tačaka | veličina ćelije |
| Prikladno za | granice, putevi, zgrade | visina, vegetacija, snimci |

### Moji podaci
- Granice opština (geoBoundaries ADM1, 2017) su vektor: 23 poligona sa imenom i šifrom.
- WorldCover 2021 (v200) je raster: ćelije sa šifrom klase zemljišta, spojen u 25 200 x 22 200 ćelija (EPSG:4326, jedna traka).
- Isjecanje rastera oblikom opštine je trenutak kad se vektor i raster susretnu.

### Pretvaranje
- Rasterizacija je pretvaranje vektora u raster, a vektorizacija obrnuto. U mom radu se ne pretvara jedno u drugo, nego se kombinuju. [dopuniti iz izvora ako ostane prostora]

### Izvori

__________________________________________________________________________________________________________________________________-

## 1.2 Koordinatni sistemi
- Stepeni nijesu stalna duzina, pa celija nije 10m x 10m, a povrsine se racunaju u metarskom sistemu.

## 3.1 Podaci za primjer: WorldCover klase i NoData
- WorldCover pločice su 3x3 stepena u EPSG:4326, NoData je 0, granice su iz 2017. i imaju 23 opštine.

## 1.2 Koordinatni sistemi

### Šta je koordinatni sistem
- Način da se položaj tačke na Zemlji zapiše brojevima. Isto mjesto može se zapisati na više načina, pa brojevi imaju smisla samo uz sistem u kojem su dati.

### Geografski sistem (EPSG:4326, WGS 84)
- Koordinate su uglovi mjereni iz centra Zemlje: širina (sjever-jug, 0° do 90°) i dužina (istok-zapad, od Griniča, 0° do 180°).
- Stepen je ugao, a ne dužina. Jedan stepen širine je svuda oko 111 km, a stepen dužine se skraćuje prema polu (kod nas oko 81 km). [moj račun, provjeriti izvorom]
- Zato se u stepenima ne mjere dužine ni površine.
- U kodu redoslijed je (dužina, širina), npr. `Point(19.26, 42.44)`.

### Projektovani sistem (npr. EPSG:32634, UTM zona 34N)
- Koordinate su u metrima (x = istok, y = sjever), pa se mogu mjeriti dužine, površine i praviti baferi.
- UTM dijeli svijet na 60 zona širine 6°. Zona 34 pokriva 18° do 24° istočno, pa i Crnu Goru.

### Projekcije i iskrivljenje
- Zemlja je loptasta, a karta je ravna, pa svaka projekcija nešto iskrivi i čuva jedno svojstvo (oblike, površine ili dužine).
- UTM u svojoj zoni ima malo iskrivljenje. Web Mercator (EPSG:3857) jako razvlači površine daleko od ekvatora (kod nas oko 1,9 puta). [moj račun, provjeriti izvorom]

### Šta to znači za moj rad
- Vektor i raster moraju biti u istom sistemu prije isjecanja, inače se brojevi ne mogu uporediti (u probi greška `Input shapes do not overlap raster`).
- Ćelija WorldCover rastera je u stepenima, pa nije 10 x 10 m, nego oko 6,8 x 9,3 m. [moj račun]
- Površine i baferi se računaju u metarskom sistemu (EPSG:32634), a ne u stepenima.
- Rez rastera treba da ide po liniji mreže ćelija, inače se sadržaj pomjeri bez upozorenja (provjereno na probnom rasteru).

