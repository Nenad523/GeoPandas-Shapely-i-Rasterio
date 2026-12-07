> Pravila: pišem svojim riječima, u kratkim tačkama. Pišem dok radim, ne unaprijed.
> Ispod svake bilješke stavim link izvora i prepišem ga u izvori.md.
> Isječak koda ide samo ako sam ga sam pokrenuo. Prazno mjesto dopunim iz dokumentacije prije PDF-a.

# Rasterio

## 1. Čemu služi i koje probleme rješava
- Biblioteka za čitanje, obradu i pisanje rasterskih podataka (mreža ćelija sa vrijednostima) u Pythonu.
- Rasterski fajlovi (npr. GeoTIFF) su složeni: sadrže ne samo vrijednosti ćelija nego i koordinatni sistem, okvir, rezoluciju, broj traka i oznaku za prazne ćelije (NoData). Bez Rasterija bi pristup tim podacima zahtijevao ručno parsiranje formata.
- Ključna mogućnost: isjecanje rastera oblikom poligona (`mask`) — izvlači samo dio rastera koji pripada nekom području (opštini, krugu), što omogućava analizu po zonama.
- Ne učitava cijeli raster u memoriju pri otvaranju — čita samo dijelove koji trebaju, što je bitno za velike fajlove (WorldCover pločica ima preko 1,2 milijarde ćelija za 36000×36000).
- Oslanja se na GDAL (niži sloj koji razumije formate), a Rasterio ga obavija u Python interfejs koji je čitljiviji od direktnog rada sa GDAL-om.

## 2. Glavne karakteristike
- Raster zna svoj koordinatni sistem i okvir (`src.crs`, `src.bounds`), pa se zna gdje leži na Zemlji.
- Otvaranje (`rasterio.open`) ne učitava sve ćelije u memoriju, nego daje objekat preko kojeg se kasnije čitaju dijelovi.

## 3. Najvažnije mogućnosti (4 do 5, uz kratak isječak)

**Otvaranje i svojstva rastera**
- Otvaranje rastera i čitanje svojstava: `crs`, `res`, `bounds`, `width`, `height`, `nodata`.

**mask(): isjecanje rastera poligonom**
- Poziv: `isjecak, tr = mask(src, [mapping(geometrija)], crop=True)`
- Poligon djeluje kao šablon: ćelije unutar poligona ostaju, ćelijama izvan upisuje se NoData (kod WorldCover-a 0).
- Ćelija se računa kao unutra ako joj je središte unutar poligona (podrazumijevano, `all_touched=False`).
- `crop=True` skraćuje izlaz na najmanji pravougaonik koji obuhvata poligon. Bez toga izlaz je velik kao cio raster.
- Vraća dvije stvari:
  - `isjecak`: NumPy niz oblika `(slojevi, redovi, kolone)`, šifre klasa ćelija
  - `tr`: novi `transform`, koordinate gornjeg lijevog ugla isječka i veličina ćelije
- `tr` je potreban jer se isječak ne poklapa sa početkom cijelog rastera. Stari `transform` bi isječak smjestio na pogrešno mjesto. Koristim ga za crtanje sa pravim koordinatama: `tr.c`, `tr.f` su gornji lijevi ugao isječka, `tr.a` i `tr.e` veličina ćelije (`tr.e` je negativno).
- Poligon se prosljeđuje kao lista GeoJSON rječnika, zato je potreban `shapely.geometry.mapping()` (vidi shapely.md).
- `mask` može primiti listu od više oblika odjednom: `mask(src, [mapping(g) for g in geometrije], crop=True)`. Isječak je tada najmanji pravougaonik koji obuhvata sve oblike, a ćelije izvan svih oblika dobijaju NoData.
- Ograničenje: rezultat zavisi od mreže ćelija, granica se ne siječe po ćeliji nego se ćelija uzima cijela ili nijedna.
- `mask` prima oblike bez oznake koordinatnog sistema i pretpostavlja da su u CRS-u rastera. Ako se ne preklapaju, javlja `ValueError: Input shapes do not overlap raster`; ako se brojevi slučajno preklope, a CRS se razlikuje, isječe pogrešno mjesto bez upozorenja. Zato se prije `mask` mora provjeriti da su vektor i raster u istom CRS-u.

**merge(): spajanje više pločica**
- Spaja više otvorenih rastera u jedan, uz zadati okvir (`bounds=...`), da se ne učitava više nego treba.
- Vraća niz ćelija i `transform` novog, spojenog rastera.

## 4. Formati i tipovi podataka
- Otvorio sam GeoTIFF (WorldCover pločica, 36 000 × 36 000 ćelija, 92 152 214 bajtova).

## 5. Prednosti i ograničenja
**Prednosti:**
- Ne učitava sve ćelije pri otvaranju — efikasan rad sa velikim rasterima.
- `mask` isječe i vrati rezultat jednim pozivom, uključujući novi `transform` za tačno pozicioniranje isječka.
- `merge` spaja više pločica u jednu, uz zadati okvir da se ne učitava nepotreban dio.
 
**Ograničenja:**
- Rezolucija je data u stepenima (8,33e-05), pa ćelija nije 10 × 10 m. Na ovoj širini je oko 6,8 × 9,3 m. *(moj račun)*
- Jedna pločica ne pokriva cijelu zemlju (Ulcinj 22,9%, Bar 94,5%), pa pokrivenost treba provjeriti prije računanja.
- `mask` ne provjerava CRS — pretpostavlja da su oblici u istom sistemu kao raster. Ako nisu, ili javlja grešku ili tiho isječe pogrešno mjesto.
- Instalacija zavisi od GDAL-a, pa je conda sigurniji izbor od pip-a.

## 6. Odnos prema drugim bibliotekama
- Oblike za isjecanje prima iz Shapelyja, preko `mapping()` (GeoJSON rječnik) — Rasterio ne zna ništa o Shapely objektima direktno.
- Sa GeoPandasom nema direktnu vezu u kodu, ali se u praksi koriste zajedno: GeoPandas drži i priprema geometrije (CRS, provjera valjanosti), a Rasterio ih koristi za isjecanje.

## Izvori
- Rasterio dokumentacija: https://rasterio.readthedocs.io/en/stable/