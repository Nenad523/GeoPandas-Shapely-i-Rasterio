# Teorija: osnove

> Pravila: svojim riječima, u kratkim tačkama. Pišem dok učim.
> Ispod svake bilješke link izvora, pa isti prepisujem u izvori.md.

## Sadržaj
- 1.1 Geoprostorni podaci, vektor i raster
- 1.2 Koordinatni sistemi
- 1.3 Python u GIS-u *(nije rađeno)*
- 3.1 Podaci za primjer: WorldCover klase i NoData

---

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
- Primjeri formata: GeoJSON, Shapefile, GeoPackage. *[provjeriti izvorom]*

### Raster
- Mreža ćelija (piksela), a svaka ćelija ima jednu vrijednost (šifra zemljišta, visina, temperatura, boja). Položaj ćelije se zna iz njenog mjesta u mreži i podataka o položaju rastera.
- Uvećan pokazuje kvadratiće, a preciznost zavisi od veličine ćelije (rezolucija).
- Prikladan za pojave koje se neprekidno mijenjaju (visina, vegetacija, satelitski snimak).
- Primjer formata: GeoTIFF. *[provjeriti izvorom]*

### Razlika u jednoj tabeli

| | Vektor | Raster |
|---|--------|--------|
| Šta čuva | oblike preko koordinata | vrijednosti u mreži ćelija |
| Uvećano | oštar | vide se ćelije |
| Preciznost | broj tačaka | veličina ćelije |
| Prikladno za | granice, putevi, zgrade | visina, vegetacija, snimci |

### Moji podaci
- Granice opština (geoBoundaries ADM1, 2017) su vektor: 23 poligona sa imenom i šifrom.
- WorldCover 2021 (v200) je raster: ćelije sa šifrom klase zemljišta, spojen u 25 200 × 22 200 ćelija (EPSG:4326, jedna traka).
- Isjecanje rastera oblikom opštine je trenutak kad se vektor i raster susretnu.

### Pretvaranje
- Rasterizacija je pretvaranje vektora u raster, a vektorizacija obrnuto. U mom radu se ne pretvara jedno u drugo, nego se kombinuju. *[dopuniti iz izvora ako ostane prostora]*

### Izvori
- *(upisati ovdje ili pratiti brojeve iz izvori.md)*

---

## 1.2 Koordinatni sistemi

### Šta je koordinatni sistem
- Način da se položaj tačke na Zemlji zapiše brojevima. Isto mjesto može se zapisati na više načina, pa brojevi imaju smisla samo uz sistem u kojem su dati.

### Geografski sistem (EPSG:4326, WGS 84)
- Koordinate su uglovi mjereni iz centra Zemlje: širina (sjever–jug, 0° do 90°) i dužina (istok–zapad, od Griniča, 0° do 180°).
- Stepen je ugao, a ne dužina. Jedan stepen širine je svuda oko 111 km, a stepen dužine se skraćuje prema polu (kod nas oko 82 km).
- Zato se u stepenima ne mjere dužine ni površine.
- U kodu redoslijed je (dužina, širina), npr. `Point(19.26, 42.44)`.

### Projektovani sistem (npr. EPSG:32634, UTM zona 34N)
- Koordinate su u metrima (x = istok, y = sjever), pa se mogu mjeriti dužine, površine i praviti baferi.
- UTM dijeli svijet na 60 zona širine 6°. Zona 34 pokriva 18° do 24° istočno, pa i Crnu Goru.

### Projekcije i iskrivljenje
- Zemlja je loptasta, a karta je ravna, pa svaka projekcija nešto iskrivi i čuva jedno svojstvo (oblike, površine ili dužine).
- UTM u svojoj zoni ima malo iskrivljenje. Web Mercator (EPSG:3857) jako razvlači površine daleko od ekvatora (kod nas oko 1,9 puta). *[moj račun, provjeriti izvorom]*

### Zašto stepen dužine nije isti kao stepen širine
- Stepen širine (sjever–jug) je uvijek oko 111 km, jer se mjeri duž meridijana, a svi meridijani su polovine velikih krugova iste dužine.
- Stepen dužine (istok–zapad) mjeri se duž paralele. Meridijani se sustižu na polovima, pa je razmak između njih sve manji što se ide ka polu. Zato je stepen dužine kraći od stepena širine: približno 111 km × cos(geografska širina).
- Na ekvatoru je cos 0° = 1, pa su oba stepena jednaka (oko 111 km). Na 42,44° N (Podgorica) je cos ≈ 0,74, pa je stepen dužine oko 82 km. Na polu bi bio 0.
- Posljedica: ista udaljenost izražena u stepenima nije ista u svim pravcima, pa krug napravljen u stepenima izgleda kao elipsa na terenu. Zato se buffer pravi u metrima.
- Intuicija: narandža isječena na kriške. Dužina kriške (sjever–jug) je svuda ista, a širina kriške (istok–zapad) se sužava ka vrhu.
- Napomena: 111 km po stepenu širine je zaokružena vrijednost. Pravi broj blago varira (od oko 110,6 do 111,7 km) jer Zemlja nije savršena kugla, nego blago spljoštena. Za ovaj rad razlika je zanemarljiva.
- **Provjereno iz izvora** (Wikipedia, Latitude/Longitude — vidi izvori.md): formula i red veličine se poklapaju.

### Zašto se koordinatni sistemi mijenjaju u toku rada
U jednom radu isti podatak često treba zapisati u dva koordinatna sistema, jer svaki od njih služi za drugi posao.

- **Geografski sistem (EPSG:4326, stepeni)** zapisuje položaj uglovima. Rasteri (kao WorldCover) su obično u njemu: svaka ćelija ima adresu u stepenima. Nije pogodan za mjerenje, jer stepen nije svuda isti u kilometrima.
- **Projektovani sistem (EPSG:32634, UTM zona 34N, metri)** zapisuje položaj u metrima. Pogodan je za mjerenje udaljenosti i površina u području koje zona pokriva.

Zato se u primjeru radi ovim redom:
1. tačka centra se zapisuje u stepenima,
2. prevodi se u metre (`to_crs`),
3. oko nje se pravi `buffer` poluprečnika 1, 3, 5 i 10 km: u metrima je poluprečnik jednak u svim pravcima, dok bi u stepenima krug postao elipsa,
4. krugovi se prevode nazad u CRS rastera,
5. rasterom se isijeca (`mask`) tek kad se vektor i raster poklapaju u CRS-u.

Vektor se prevodi u CRS rastera, a ne obrnuto: prevođenje rastera iznova računa sve njegove ćelije (preuzorkovanje) i mijenja ih, a prevođenje vektora od nekoliko poligona je brzo i ne dira podatke.

Opšte pravilo: **mjeri se u metričkom sistemu, a sječe se u sistemu rastera.** Promjena sistema ne pomjera objekat na Zemlji, mijenja samo način zapisa.

### Vektorske operacije (difference, intersection, union)
- Kombinuju dva oblika u treći. `difference(A, B)` = A minus dio koji se preklapa sa B. Koriste se kad treba izdvojiti pojas ili dio koji se ne preklapa, umjesto cijele oblasti.
- `difference` poredi dvije geometrije direktno, broj po broj, bez automatskog prevođenja CRS-a — obje moraju već biti u istom sistemu, inače rezultat nema smisla (bez upozorenja).
- `buffer` prima samo jednu geometriju i jedan broj (poluprečnik), pa pitanje "poklapanja CRS-a" tu ne postoji — bitno je samo da taj broj bude u istim jedinicama kao CRS te geometrije.

### Šta to znači za moj rad
- Vektor i raster moraju biti u istom sistemu prije isjecanja, inače se brojevi ne mogu uporediti (u probi greška `Input shapes do not overlap raster`).
- Ćelija WorldCover rastera je u stepenima, pa nije 10×10 m, nego oko 6,8 × 9,3 m. *[moj račun]*
- Površine i baferi se računaju u metarskom sistemu (EPSG:32634), a ne u stepenima.
- Rez rastera treba da ide po liniji mreže ćelija, inače se sadržaj pomjeri bez upozorenja (provjereno na probnom rasteru).
- Ćelija u stepenima nije svuda iste površine; na opsegu od 20 km (prstenovi u primjeru) razlika je mala (procjena oko 0,3%), pa se udjeli računaju brojanjem ćelija.

---

## 1.3 Python u GIS-u

### Zašto Python
- Python je jedan od najčešće korišćenih jezika za obradu geoprostornih podataka, jer ima veliki broj biblioteka za taj posao i čitljivu sintaksu.
- Za razliku od desktop GIS programa (npr. QGIS), Python omogućava automatizaciju: isti postupak se može ponoviti na bilo kojem skupu podataka bez ručnog kliktanja.

### Tri biblioteke i kako se dopunjuju
- **Shapely** radi sa pojedinačnim geometrijskim oblicima (tačka, poligon) i nudi operacije nad njima (presjek, razlika, buffer, površina). Ne zna za koordinatne sisteme ni za tabele.
- **GeoPandas** spaja geometrije sa tabelom atributa u jednu strukturu (GeoDataFrame), dodaje koordinatni sistem i omogućava prebacivanje između sistema. Interno čuva oblike kao Shapely objekte.
- **Rasterio** čita i obrađuje rasterske podatke (mreže ćelija). Oblike za isjecanje prima iz Shapelyja, a GeoPandas ih priprema (CRS, provjera).
- Zajedno pokrivaju cijeli tok: učitavanje podataka → priprema geometrija → isjecanje rastera → analiza rezultata → vizualizacija.

### Okruženje i kernel
- Biblioteke se instaliraju u izolovano conda okruženje (`gis`), jer zavise od GDAL-a koji se teško instalira preko pip-a.
- Kod se piše u Jupyter notebook-u unutar VS Code-a. Kernel je veza između editora i okruženja: kad se pokrene ćelija, kod se šalje u okruženje `gis`, tamo izvršava, a rezultat se vraća nazad u notebook.

---

## 3.1 Podaci za primjer: WorldCover klase i NoData
- WorldCover pločice su 3×3 stepena u EPSG:4326, NoData je 0, granice opština su iz 2017. godine i imaju 23 opštine.
- Šifre klasa i šta znače: vidi rječnik `NAZIVI` u notebooku (10 šuma, 20 žbunje, 30 travnjak, 40 njive, 50 izgrađeno, 60 golo tlo, 70 snijeg i led, 80 voda, 90 močvara, 95 mangrove, 100 mahovina i lišajevi).
- NoData (šifra 0) se izbacuje iz brojanja prije računanja procenata, inače bi se udio računao od cijelog pravougaonika isječka, a ne od stvarne površine oblika.