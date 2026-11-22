# Dnevnik rada

| Stavka | Šta upisati |
|--------|-------------|
| Urađeno | Šta ste stigli, u jednoj ili dvije rečenice |
| Problem i rješenje | Na šta ste naišli i šta je pomoglo. Ako je bilo greške, zapišite je. |
| Naučeno | Jedna stvar koju ste razumjeli, svojim riječima |
| Za rad | U koji dio PDF-a ta stvar ide (npr. 1.2, 2.1, 3.3). Ovo je najvažnija stavka. |

## Šta se isplati zapisati

- Poruke grešaka i kako ste ih riješili.
- Nešto što vas je iznenadilo ("nisam očekivao da...").
- Ključni brojevi: broj opština, rezolucija rastera, veličina fajla.
- Odluke i razlog ("izabrao sam EPSG:32634 jer je metarski sistem za ovu zonu").

## Šta ne treba

- Svaki red koda (to je u notebook-u).
- Dugi opisi i prepisana dokumentacija.
- Zapisi bez odredišta. Ako ne znate gdje bi ušlo u rad, vjerovatno vam ne treba.

---

## 16.11. (prva sesija)

**Urađeno**
- Instaliran Miniforge (dolazi sa condom) za pravljenje okruženja u koje se instaliraju tražene biblioteke. Instalacija je rađena na Linuxu (Pop!_OS).

**Problem i rješenje**
- Na probleme nisam naišao, instalacija je samo trajala malo duže (oko 15 minuta).

**Naučeno**
- Biblioteke se instaliraju u izolovano conda okruženje, a kod pišem normalno u VS Code-u. Kad pokrenem ćeliju, kod se šalje u okruženje, tamo izvršava, a rezultat se vraća nazad. Razlog za condu je što instalacija ovih biblioteka preko pip-a, naročito na Windowsu, zna praviti probleme, jer zavise od GDAL-a (`conda create...`, `conda activate...`, `conda install...`).

**Za rad**
- 2.3 Rasterio: instalacija i zavisnost od GDAL-a (ograničenja)
- 1.3 Python u GIS-u: kako kod i okruženje rade zajedno

## 16.11. (druga sesija)

**Urađeno**
- U `analiza.ipynb` izabran kernel `gis` i pokrenuta ćelija sa uvozima. Verzije: GeoPandas 1.2.0, Rasterio 1.5.2.

**Problem i rješenje**
- Nije bilo problema.

**Naučeno**
- Kernel je most između VS Code-a i okruženja: u njemu biram okruženje `gis` koje sam prethodno napravio, pa se kod iz notebook-a izvršava tamo.

**Za rad**
- 1.3 Python u GIS-u: kako kod i okruženje rade zajedno

## 16.11. (treća sesija)

**Urađeno**
- Preuzeta WorldCover 2021 (v200) pločica N42E018 (raster zemljišta) preko `wget`. Veličina fajla (92 152 214 bajtova) poklapa se sa veličinom koju je prije skidanja prijavio server, pa je preuzet cio.

**Problem i rješenje**
- Cijeli sloj Map je oko 120 GB i ne bi stao na disk, pa sam umjesto toga odlučio da skinem samo jednu pločicu koja treba da pokriva Crnu Goru (oko 92 MB). Da li pokriva cijelu zemlju, tek treba provjeriti (jug može tražiti drugu pločicu).

**Naučeno**
- Karta svijeta je podijeljena na pločice od 3×3 stepena, a naziv (N42E018) označava donji lijevi ugao pločice. Veličinu fajla i postojanje mogu provjeriti prije skidanja preko zaglavlja (`curl -sI`).

**Za rad**
- 3.1 Primjer: problem i podaci

## 16.11. (četvrta sesija)

**Urađeno**
- Preuzete granice opština sa geoBoundaries (Montenegro, ADM1, godina 2017, izvor OpenStreetMap/Wambacher, licenca CC BY 4.0). Preuzet je ZIP sa više fajlova, a za učitavanje je izabrana puna verzija `geoBoundaries-MNE-ADM1.geojson` (ne pojednostavljena). Učitano u GeoPandas (`gpd.read_file`), ispisan broj poligona, koordinatni sistem i nazivi kolona. Upoređen okvir granica (`total_bounds`) sa okvirom rastera (`src.bounds`).

**Problem i rješenje**
- Fajl ima 23 opštine, a danas ih ima 25. Na spisku nema Tuzi i Zete (pretpostavka: uključene su u opštinu Podgorica, još nije provjereno). Okvir granica ima donju ivicu na 41,85°, a raster počinje od 42,0°, pa uzak južni pojas zemlje nije pokriven ovom pločicom. Koliko je koja opština pogođena, mjereno u sljedećem koraku.

**Naučeno**
- GeoDataFrame je tabela u kojoj svaki red ima oblik (kolona `geometry`). `total_bounds` daje okvir svih oblika zajedno, pa se može uporediti sa okvirom rastera. U podacima su neki oblici POLYGON, a neki MULTIPOLYGON (opština sastavljena od više odvojenih komada). Imena opština imaju nastavak "Municipality", pa se Podgorica traži po dijelu imena.

**Za rad**
- 2.2 GeoPandas: GeoDataFrame, učitavanje
- 3.1 Primjer: problem i podaci (23 opštine, godina podataka, pokrivenost rastera)
- 4.2 Zaključak: ograničenja podataka (stare granice, bez Tuzi i Zete, jug izvan pločice)

## 17.11. (prva sesija)

**Urađeno**
- Izmjeren dio svake opštine koji leži unutar preuzetog rastera (pločica N42E018). Oblik okvira rastera napravljen iz `src.bounds` (`box`), presječen sa opštinama u stepenima (`intersection`), pa presjek i cijele opštine prebačeni u EPSG:32634 i podijeljene površine.

**Problem i rješenje**
- Jedna pločica ne pokriva cijelu zemlju. Rezultat: Ulcinj 22,9% unutar rastera, Bar 94,5%, a preostalih 21 opština 100,0%. Odlučeno da se skine i pločica N39E018 (39°–42° sjeverno) i spoji sa prvom. Prva verzija ćelije je presjek radila u metrima i dala netačne procente, pa je redoslijed ispravljen: presjek u stepenima, pa tek onda površina u metrima.

**Naučeno**
- Mreža pločica je fiksna, a ivica na 42° prolazi kroz Crnu Goru, pa nijedna pločica ne pokriva cijelu zemlju. Pretpostavka (još nije isprobana): kad opština samo djelimično leži u rasteru, Rasterio bi mogao izračunati udjele samo na onom dijelu bez upozorenja, što je tiha greška — zato se pokrivenost provjerava prije računanja. Površina se ne računa u stepenima nego u metarskom sistemu. Pravougaonik koji je ivica rastera treba sjeći u stepenima, jer se pri prebacivanju u metre njegove ivice pomjere.

**Za rad**
- 2.3 Rasterio: ograničenje (pločice i pokrivenost)
- 1.2 Koordinatni sistemi: zašto se površina računa u metrima, a presjek u stepenima
- 3.1 Primjer: problem i podaci (potrebne dvije pločice)
- 4.2 Zaključak: ograničenja podataka

## 17.11. (druga sesija)

**Urađeno**
- Preuzeta druga pločica N39E018 (60 148 624 bajtova, veličina se poklapa sa onom koju je prijavio server). Obje pločice spojene funkcijom `merge`, uz okvir 18,35 / 41,80 / 20,45 / 43,65, da se u memoriju ne učitavaju cijele pločice. Rezultat je niz oblika (1, 22200, 25200), sačuvan kao `podaci/obradjeno/worldcover_crna_gora.tif`. Otvoren i provjeren okvir, veličina i NoData (0).

**Problem i rješenje**
- Nova provjera pokrivenosti daje 100% za sve opštine, uključujući Ulcinj i Bar. Okvir je biran tako da brojevi padaju na mrežu ćelija, da se ćelije pri izrezivanju ne pomjere.

**Naučeno**
- `merge` vraća dvije stvari: niz brojeva (`mozaik`) i `transform` (gdje je gornji lijevi ugao i koliko je velika ćelija). Ćelije se iz fajla čitaju tek u `merge`, a ne pri `rasterio.open`. Prvi broj u obliku niza je broj traka. Za pisanje novog rastera treba profil (opis rastera), koji se uzme od postojećeg i prepravi.

**Za rad**
- 2.3 Rasterio: spajanje, profil, transform, traka
- 3.1 Primjer: problem i podaci (dvije pločice)

## 17.11. (treća sesija)

**Urađeno**
- Provjerena ispravnost oblika granica i izračunate površine opština. Ispravnost provjerena sa `is_valid.all()`, tipovi oblika sa `geom_type.value_counts()`, a površine računate nakon prebacivanja u EPSG:32634 (metarski sistem) i dijeljenja sa 1e6 za km².

**Problem i rješenje**
- Nije bilo problema. Svih 23 oblika su ispravna (`True`). Ima 22 Polygon i 1 MultiPolygon (po ranijem ispisu to je Herceg Novi, ali to je zaključak, nije posebno provjeren). Zbir površina je 13 882 km², što je malo više od oko 13 800 km² koliko se pamti za Crnu Goru — zvaničnu brojku još treba provjeriti iz izvora. Najveće opštine: Nikšić 2022, Podgorica 1465, Pljevlja 1369, Bijelo Polje 955, Cetinje 915 (km²). Podgorica je u ovim podacima veća od današnje opštine, jer obuhvata i Tuzi i Zetu.

**Naučeno**
- Oblik može biti neispravan (npr. granica siječe samu sebe), a biblioteke to ne prijavljuju same, pa se ispravnost provjerava prije isjecanja. Površina se računa u metarskom sistemu, a ne u stepenima. Zbir površina je brza kontrola da ništa nije izgubljeno ili udvostručeno.

**Za rad**
- 2.1 Shapely: valjanost oblika, Polygon i MultiPolygon
- 2.2 GeoPandas: `to_crs`, `.area`
- 1.2 Koordinatni sistemi: zašto se površina računa u metrima
- 3.1 Primjer: problem i podaci (provjera podataka)

## 17.11. (četvrta sesija)

**Urađeno**
- Prođena teorija o koordinatnim sistemima: zašto se površina ne računa u stepenima, šta su geografska širina i dužina, šta čuvaju projekcije i zašto rez rastera treba da ide po liniji mreže ćelija.

**Problem i rješenje**
- Nije bilo jasno kako stepen može biti metar. Razjašnjeno: stepen je ugao, a ne dužina, pa koliko metara na tlu odgovara jednom stepenu zavisi od mjesta. Takođe, "10 m" ćelija rastera je približna oznaka, jer je raster u stepenima.

**Naučeno**
- Širina i dužina su uglovi mjereni iz centra Zemlje. Stepen širine je svuda oko 111 km, a stepen dužine se skraćuje prema polu (kod nas oko 81 km, moj račun). Nijedna ravna karta ne čuva sve: UTM čuva oblike i ima vrlo malo iskrivljenje površina u svojoj zoni, a Web Mercator jako razvlači površine daleko od ekvatora (kod nas oko 1,9 puta, moj račun). Rez rastera treba da ide po liniji mreže, inače se ćelije pomjere, a ništa se ne prijavi.

**Za rad**
- 1.2 Koordinatni sistemi
- 2.3 Rasterio: ćelija nije 10×10 m, rez po mreži
- 3.1 Primjer: problem i podaci

## 17.11. (peta sesija)

**Urađeno**
- Provjereno da su granice i raster u istom koordinatnom sistemu (`opstine.crs == src.crs` je `True`) i napravljen `opstine_r` sa `to_crs(src.crs)`.

**Problem i rješenje**
- Kod mene problema nije bilo, jer su i granice i raster u EPSG:4326. Ipak je provjereno šta bi se desilo da nisu. Na probnom obliku koji je bio u metrima (prva tačka 335 142 i 4 685 023 u EPSG:32634, a to je mjesto sa koordinatama 19,0 i 42,3 u stepenima) raster je izbacio grešku `ValueError: Input shapes do not overlap raster`, jer su ti brojevi daleko van okvira rastera (stepeni, od 18,35 do 20,45 i od 41,8 do 43,65). Isto mjesto na Zemlji zapisano je različitim brojevima, pa se oblik i raster ne mogu preklopiti.

**Naučeno**
- Oblik i raster moraju biti u istom koordinatnom sistemu prije isjecanja. Koordinatni sistem se može ispisati kao kratka oznaka (EPSG:4326) ili kao dugi opis (WKT). Treba provjeriti i da je isti model Zemlje (datum), npr. WGS 84. Pretpostavka (nije provjerena): ako su oba u stepenima, ali u različitim datumima, nema greške, nego se oblik pomjeri za manju razdaljinu.

**Za rad**
- 1.2 Koordinatni sistemi
- 2.2 GeoPandas: `to_crs`
- 2.3 Rasterio: greška pri isjecanju
- 3.3 Primjer: koraci

## 17.11. (šesta sesija)

**Urađeno**
- Završena minimalna teorija 1.1 (geoprostorni podaci, vektor i raster) i 1.2 (koordinatni sistemi) u `teorija.md`. Prođena širina i dužina kao uglovi iz centra Zemlje, projektovane koordinate (x, y), UTM zone i razlika između vektora i rastera. Dodat i rječnik koji predstavlja klase pokrivenosti zemljišta i njihove oznake.

**Problem i rješenje**
- Nije bilo jasno kako stepen može biti dužina, zašto se jedan stepen dužine skraćuje prema polu i zašto zone postoje. Razjašnjeno: stepen je ugao, a dužina luka zavisi od veličine kruga po kojem se mjeri (paralele se smanjuju prema polu), a ravna karta se podudara sa loptom samo uz jednu liniju, pa se svijet dijeli na uske zone.

**Naučeno**
- Širina je sjever–jug, a dužina istok–zapad, a meridijan je linija od pola do pola. U projektovanom sistemu x je istok, a y sjever, u metrima. Metri se koriste za račun jer je metar stalna jedinica, a stepen dužine nije. UTM dijeli svijet na 60 zona širine 6°, a Crna Gora je u zoni 34 (od 18° do 24° istočno, središnji meridijan 21°). Vektor opisuje oblike preko koordinata, a raster je mreža ćelija sa jednom vrijednošću po ćeliji. Moji podaci: granice opština su vektor, WorldCover je raster.

**Za rad**
- 1.1 Geoprostorni podaci, vektor i raster
- 1.2 Koordinatni sistemi
- 3.1 Primjer: problem i podaci

---

## 19.11. (prva sesija)

**Urađeno**
- Napravljen rječnik `NAZIVI`: šifre klasa WorldCover-a → nazivi (11 klasa), originalni engleski nazivi u komentarima.
- Pripremljena ćelija 5a: isjecanje opštine Tivat.

**Problem i rješenje**
- Granice opština iz geoBoundaries (2017) obuhvataju samo kopno, pa su udjeli klasa računati od kopnene površine opštine, bez morskog dijela. Provjereno na Tivtu: površina poligona 42,40 km², ćelije sa podacima oko 42,06 km². Razlog velikog broja ćelija "izvan poligona" (šifra 0): to su ćelije unutar minimalnog pravougaonika isječka, koje nijesu unutar granica date opštine.

**Naučeno**
- `DataFrame.rename(columns=NAZIVI)` mijenja zaglavlja kolona prema rječniku, brojevi ostaju isti, original se ne mijenja. Koristiće se u koraku 6.
- `mapping()` (Shapely) pretvara geometriju u GeoJSON rječnik koji Rasterio razumije.
- `mask()` (Rasterio) izrezuje raster po poligonu: unutra ostaje, izvan postaje NoData (0); `crop=True` skraćuje na okvir poligona.
- `mask` vraća `isjecak` (niz ćelija) i `tr` (gdje isječak leži na Zemlji). Za brojanje klasa treba samo `isjecak`.

**Za rad**
- Pokrenuti NAZIVI i Tivat ćelije, upisati rezultate
- U izvori.md upisati stranicu legende ESA WorldCover po kojoj su provjerene šifre
- Nastaviti sa 5b: funkcija za procente klasa, bez NoData (0)

## 19.11. (druga sesija)

**Urađeno**
- Pokrenut korak 5a (Tivat): isječak oblika (1, 1380, 1452), 2 003 760 ćelija, od toga 1 336 103 sa šifrom 0 (izvan poligona).
- Provjera: površina poligona 42,40 km², ćelije sa podacima oko 42,06 km² (razlika manja od 1%).
- Napisana funkcija `udjeli(geometrija)`: isječe raster, izbaci šifru 0, vrati procente po klasama.
- Udjeli za Tivat: šuma 65,8%, žbunje 17,6%, izgrađeno 9,2%, travnjak 4,0%, voda 1,6%, močvara 0,9%, golo tlo 0,8%, njive 0,1% (zbir 100).

**Problem i rješenje**
- Očekivano je da će zaliv ući u šifru 80. Slika nula je pokazala da poligon Tivta u geoBoundaries obuhvata samo kopno, pa more nije u proračunu.

**Naučeno**
- `np.unique(niz, return_counts=True)` vraća dva odvojena niza: šifre i brojeve.
- `pd.Series(broj, index=vrijednosti)` spaja ih u jednu listu u kojoj je svaki broj označen šifrom.
- `.sum()` sabira sve brojeve u Series-u; `drop(0)` mora ići prije `sum()`, inače procenti idu od cijelog pravougaonika.
- `series.rename(index=NAZIVI)` zamjenjuje šifre nazivima.

**Za rad**
- Ograničenje za PDF: udjeli su računati od kopnene površine opštine (granice 2017, bez mora)
- Sljedeće: 5c, petlja kroz 23 opštine

## 19.11. (treća sesija)

**Urađeno**
- Korak 5c: petlja kroz svih 23 opštine pomoću `udjeli()`, rezultati skupljeni u `tabela`.
- Oblik tabele: (23, 10), dakle 23 opštine i 10 klasa (šifre 10, 20, 30, 40, 50, 60, 70, 80, 90, 100).
- Provjera: zbir udjela je 100 u svakoj opštini (`np.allclose(tabela.sum(axis=1), 100)` dalo `True`).
- Klase 70 (snijeg i led) i 100 (mahovina i lišajevi) pojavljuju se u nekim opštinama, a u Tivtu ne — tek treba provjeriti u kojima i koliko.

**Naučeno**
- `pd.DataFrame(rezultati).T`: iz rječnika Series-a nastaju kolone po opštinama, a `.T` okreće tabelu da opštine budu redovi.
- `.fillna(0)` upisuje 0 gdje opština nema neku klasu.
- `sum(axis=1)` sabira po redu (po opštini), a `sum(axis=0)` po koloni.
- `np.allclose(a, 100)` provjerava jednakost brojeva uz toleranciju na zaokruživanje.

**Za rad**
- Korak 6: `rename(columns=NAZIVI)`, tabela, provjera klasa 70 i 100, karta

## 19.11. (četvrta sesija)

**Urađeno**
- Korak 6: `rename(columns=NAZIVI)` na tabeli udjela (23 opštine × 10 klasa).
- Karta udjela izgrađenog po opštinama, sačuvana u `slike/karta_izgradjeno_opstine.png`. Najveći udio izgrađenog: Tivat 9,2%, Budva 5,3%; Podgorica 2,5%.
- Klase 70 i 100 su zanemarljive (najviše Žabljak: 0,002% i 0,010%).
- Nacrtano šest karata klasa (šuma, travnjak, žbunje, voda, močvara, izgrađeno) na jednoj slici: `slike/karte_klase_opstine.png`.
- Tabela sačuvana u `podaci/obradjeno/udjeli_po_opstinama.csv`, provjereno da su CSV i slike u folderima.
- Provjera vode: karta ćelija sa šifrom 80 za Bar i Podgoricu pokazuje jedno veliko vodno tijelo na jugoistoku; poređenjem sa mapom potvrđeno da je to Skadarsko jezero. Ravne ivice jezera na karti su granica poligona (poligon siječe jezero), a ne obala.

**Problem i rješenje / viđeno na kartama**
- Voda: visok udio u Baru (17,9%) i Podgorici (7,3%), blizu nule u većini ostalih opština — potiče iz Skadarskog jezera.
- Žbunje: oštar sjever–jug obrazac, na sjeveru blizu 0, na jugu do 17,6%; uzrok nije provjeren.
- Močvara: najviše u Ulcinju (7,0%), Podgorica (3,8%), Cetinje (2,2%); uzrok nije provjeren.
- Skala šume i travnjaka ne počinje od nule, pa razlike vizuelno izgledaju veće nego što jesu.

**Naučeno**
- `series.map(drugi_series)` traži vrijednost po nazivu, praktično join po nazivu opštine.
- `plt.subplots` pravi platno (`fig`) i polje za crtanje (`ax`); `fig.savefig` snima sliku.
- `mask` prima listu više oblika odjednom, pa je moguće isjeći raster po više opština u jednom pozivu.
- `tr` iz `mask` služi da se isječak nacrta sa pravim koordinatama: gornji lijevi ugao (`tr.c`, `tr.f`) i veličina ćelije (`tr.a`, `tr.e`).
- `isj[0][::10, ::10]` uzima svaki deseti red i kolonu, što ubrzava crtanje.
- `plt.subplots(2, 3)` i `osi.flat` za više karata na jednoj slici.

**Za provjeriti prije pisanja u rad**
- Žbunje je 0,0% u sedam sjevernih opština: može biti stvarno ili osobina klasifikacije.
- Močvara u Ulcinju (7,0%): nije provjereno (osim vodnog objekta, vidi iznad).

**Za rad**
- Ograničenje za PDF: poligoni opština režu Skadarsko jezero granicom, pa je uračunat samo dio unutar granica.
- Korak 7: tačka centra Podgorice i buffer u metrima (EPSG:32634).

---

## 20.11. (prva sesija)

**Centar za nivo 2**
- Centar Podgorice je Trg nezavisnosti: 42,4412 N, 19,2631 E (42°26′28,5″ N, 19°15′47,1″ E). Izvor: [upisati stvarni izvor]. Provjereno na OpenStreetMap-u: pada kod Skupštine Crne Gore.
- Izbor centra je proizvoljan i utiče na udjele po prstenovima, naročito na unutrašnji prsten od 1 km.

**Korak 7a: centar u metrima**
- Tačka Trga nezavisnosti (19,2631 E, 42,4412 N) prebačena iz EPSG:4326 u EPSG:32634: `POINT (357150.01 4700225.44)`.
- x = 357 150 m: u UTM zoni 34 x se mjeri od lažnog početka 500 000 m na središnjem meridijanu (21° E), pa tačka leži oko 143 km zapadno od njega; y = 4 700 225 m je udaljenost od ekvatora ka sjeveru.
- Isti ispis dobijen i nezavisnom provjerom (pyproj), pa je prevod potvrđen.

**Naučeno**
- U Shapelyju je `Point(dužina, širina)`, a izvori često daju širinu pa dužinu, pa se redoslijed mora zamijeniti.
- `GeoSeries([Point(...)], crs="EPSG:4326")`: `crs` je samo oznaka u čemu su brojevi, ne preračunava ništa.
- `to_crs` vraća novi GeoSeries, original ostaje u stepenima. Koordinate su isto mjesto, drugi zapis.
- `.iloc[0]` uzima element po poziciji; bez toga `print` ispisuje cijeli GeoSeries.

**Korak 7b: krugovi oko centra**
- `buffer` pravljen na tački u metrima (EPSG:32634), poluprečnici 1000, 3000, 5000 i 10000 m.
- Površine krugova: 3,14 / 28,23 / 78,41 / 313,65 km². Poklapa se sa računom (π·r² daje 3,14 / 28,27 / 78,54 / 314,16 km²), uz manju razliku jer je krug aproksimiran mnogouglom.
- Provjera: ako bi površine bile reda veličine 0,000003 ili 3 140 000, koordinate ne bi bile u metrima.

**Naučeno**
- `buffer(r)` pravi poligon od svih tačaka na udaljenosti do `r` od geometrije; `r` je u jedinicama CRS-a, pa u stepenima ne bi dao pravi krug.
- `poligon.area` vraća površinu u jedinicama CRS-a na kvadrat (ovdje m²).
- `for r in lista:` ponavlja blok za svaki element liste.

**Korak 7c: krugovi nazad u stepene**
- Krugovi iz EPSG:32634 prevedeni u CRS rastera (`src.crs` = EPSG:4326).
- Granice kruga od 10 km: minx 19,142, miny 42,351, maxx 19,385, maxy 42,531; svi krugovi su unutar okvira rastera.
- U stepenima je krug širi nego viši (0,243° prema 0,180°, odnos oko 1,35) jer je stepen dužine kraći od stepena širine na ovoj geografskoj širini.
- Zašto se vektor prevodi u CRS rastera, a ne obrnuto: raster ima oko 560 miliona ćelija, prevođenje bi ga iznova računalo i mijenjalo ćelije (preuzorkovanje), a vektor od četiri kruga se prevodi trenutno i bez gubitka.

**Naučeno**
- Pravilo: mjeri se u metrima (buffer u EPSG:32634), siječe se u CRS-u rastera (mask u EPSG:4326).
- `GeoSeries(lista, index=..., crs=...)` daje redovima nazive; `.bounds` vraća minx, miny, maxx, maxy za svaku geometriju.
- Konverzije CRS-a su dvije, i svaka ima razlog: u metre zato da `buffer` pravi prave krugove, nazad u stepene zato da se vektor poklopi sa rasterom. Bez povratka `mask` ne bi našao preklapanje. (Ideja upisana i u `teorija.md`, dio 1.2.)
- Napomena za ograničenja: ćelija u stepenima nije svuda iste površine; na opsegu od 20 km razlika je mala (procjena oko 0,3%), pa se udjeli računaju brojanjem ćelija.

---

## 22.11.

**Korak 8a: zašto prstenovi, ne puni krugovi**
- Krug od 3 km sadrži u sebi sve ćelije kruga od 1 km (svaka tačka bliža od 1 km centru je automatski bliža i od 3 km).
- Da su udjeli računati po punim krugovima, ćelije blizu centra bi ulazile u račun više puta (jednom za svaki veći krug), i svaki sljedeći krug bi se samo "razblažio" prethodnim.
- Prsten (razlika dva kruga, `difference`) izoluje samo pojas između dvije udaljenosti, pa se pravo poredi: centar protiv bliže periferije protiv dalje periferije.

**Korak 8a: prstenovi (rezultat)**
- Prstenovi napravljeni razlikom krugova (`difference`), u metrima (EPSG:32634), pa prevedeni u CRS rastera.
- Površine: 0–1 km 3,14 km²; 1–3 km 25,09 km²; 3–5 km 50,18 km²; 5–10 km 235,24 km² (zbir 313,65, poklapa se sa krugom od 10 km).

**Korak 8b: udio izgrađenog po prstenu**
- Tabela 4 × 8 (prstenovi × klase), udio izgrađenog: 0–1 km 55,9%, 1–3 km 49,1%, 3–5 km 13,4%, 5–10 km 4,5%.
- Potvrđena pretpostavka: udio izgrađenog opada sa udaljenošću od centra, i to naglo između 1–3 km i 3–5 km.
- Šuma i travnjak rastu sa udaljenošću (šuma 38,1%→31,3%, relativno stabilno; travnjak 1,5%→27,8%, jasno raste).
- Poređenje sa nivoom 1: prosjek cijele opštine Podgorica bio je 2,5% izgrađenog — prsten 0–1 km pokazuje da je centar u stvarnosti preko 55%, prosjek opštine to sakriva jer je opština ogromna.
- Provjera: `tabela_prstenova.sum(axis=1)` daje 100,0 u sva četiri reda — tabela je ispravna.

**Korak 9: grafikon**
- Stubičasti grafikon udjela izgrađenog po prstenovima, sačuvan u `slike/graf_izgradjeno_prstenovi.png`.
- Grafikon potvrđuje tabelu: nagli pad sa 55,9% (0–1 km) na 4,5% (5–10 km).
- Ovim je primjer završen: nivo 1 (opštine) i nivo 2 (prstenovi oko Podgorice).

**Dopuna uz korak 9: karta prstenova**
- Nacrtana karta: ćelije izgrađenog (šifra 50) preko cijelog okvira 10 km, sa granicama prstenova. Sačuvana u `slike/prstenovi_i_izgradjeno.png`.
- Vizuelna potvrda tabele: gusto izgrađeno jezgro unutar 1–3 km, naglo rjeđe dalje; vidljiva i linearna infrastruktura (put/pruga) izvan jezgra.

**Naučeno (dodatna teorija uz prstenove)**
- `difference` poredi dvije geometrije direktno, broj po broj, bez automatskog prevođenja CRS-a — obje moraju već biti u istom sistemu. `buffer` prima samo jednu geometriju i jedan broj, pa pitanje "poklapanja CRS-a" tu ne postoji.
- Zašto je 1° dužine kraći od 1° širine: meridijani se sustižu ka polovima (kao kriške narandže), pa je paralela sve manji krug što se ide ka polu. Formula: 1° dužine ≈ 111 km × cos(geografska širina); na 42,44° N to je oko 82 km.
- Ovo je potvrđeno iz izvora (Wikipedia, Latitude/Longitude), upisano u izvori.md.

**Za rad**
- Ograničenje za PDF: izbor centra Podgorice je proizvoljan (Trg nezavisnosti), utiče naročito na unutrašnji prsten.
- Sljedeće: sistematizacija `biblioteke/*.md` i dovršavanje `teorija.md` (1.3), pa pisanje PDF-a.
