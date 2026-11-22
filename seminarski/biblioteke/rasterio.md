> Pravila: pišem svojim riječima, u kratkim tačkama. Pišem dok radim, ne unaprijed.
> Ispod svake bilješke stavim link izvora i prepišem ga u izvori.md.
> Isječak koda ide samo ako sam ga sam pokrenuo. Prazno mjesto dopunim iz dokumentacije prije PDF-a.


# Rasterio

## 1. Čemu služi i koje probleme rješava
(Podsjetnik: sa kojim podacima radi i šta olakšava)

## 2. Glavne karakteristike
(Podsjetnik: kako predstavlja raster, georeferenciranje, veza sa NumPy-jem)

## 3. Najvažnije mogućnosti (4 do 5, uz kratak isječak)
(Podsjetnik: otvaranje i čitanje, svojstva rastera, isjecanje oblikom, promjena projekcije, spajanje pločica)

## 4. Formati i tipovi podataka
(Podsjetnik: koje rasterske formate čita i piše)

## 5. Prednosti i ograničenja
(Podsjetnik: instalacija, rad sa vektorima, NoData. Dopuni iz dnevnika.)

## 6. Odnos prema drugim bibliotekama
(Podsjetnik: na čemu se oslanja, kako prima oblike iz Shapely-ja, ima li direktnu vezu sa GeoPandas-om)

## Izvori
-

_________________________________________________________________________________________________

## 2. Glavne karakteristike
- Raster zna svoj koordinatni sistem i okvir (`src.crs`, `src.bounds`), pa se zna gdje leži na Zemlji.
- Otvaranje (`rasterio.open`) ne učitava sve ćelije u memoriju, nego daje objekat preko kojeg se kasnije čitaju dijelovi.

## 3. Najvažnije mogućnosti
- Otvaranje rastera i čitanje svojstava: `crs`, `res`, `bounds`, `width`, `height`, `nodata`.

## 4. Formati i tipovi podataka
- Otvorio sam GeoTIFF (WorldCover pločica, 36000 x 36000 ćelija, 92152214 bajtova).

## 5. Prednosti i ograničenja
- Rezolucija je data u stepenima (8,33e-05), pa ćelija nije 10 x 10 m. Na ovoj širini je oko 6,8 x 9,3 m (moj račun).
- Jedna pločica ne pokriva cijelu zemlju (Ulcinj 22,9%, Bar 94,5%), pa pokrivenost treba provjeriti prije računanja.
- Instalacija zavisi od GDAL-a, pa je conda sigurniji izbor.

_________________________________________________________________________________________________

## mask(): isjecanje rastera poligonom

- Poziv: `isjecak, tr = mask(src, [mapping(geometrija)], crop=True)`
- Poligon djeluje kao šablon: ćelije unutar poligona ostaju, ćelijama izvan upisuje se NoData (kod WorldCover-a 0).
- Ćelija se računa kao unutra ako joj je središte unutar poligona (podrazumijevano, `all_touched=False`).
- `crop=True` skraćuje izlaz na najmanji pravougaonik koji obuhvata poligon. Bez toga izlaz je velik kao cio raster.
- Vraća dvije stvari:
  - `isjecak`: NumPy niz oblika `(slojevi, redovi, kolone)`, šifre klasa ćelija
  - `tr`: novi `transform`, koordinate gornjeg lijevog ugla isječka i veličina ćelije
- `tr` je potreban jer se isječak ne poklapa sa početkom cijelog rastera. Stari `transform` bi isječak smjestio na pogrešno mjesto.
- Poligon se prosljeđuje kao lista GeoJSON rječnika, zato je potreban `shapely.geometry.mapping()` (vidi shapely.md).
- Vektor i raster moraju biti u istom CRS-u, inače `ValueError: Input shapes do not overlap raster`.
- Ograničenje: rezultat zavisi od mreže ćelija, granica se ne siječe po ćeliji nego se ćelija uzima cijela ili nijedna.
- `mask` može primiti listu od više oblika: `mask(src, [mapping(g) for g in geometrije], crop=True)`. Isječak je tada najmanji pravougaonik koji obuhvata sve oblike, a ćelije izvan svih oblika dobijaju NoData.
- `transform` iz `mask` koristim za crtanje sa koordinatama: `tr.c`, `tr.f` su gornji lijevi ugao isječka, `tr.a` i `tr.e` veličina ćelije (`tr.e` je negativno).
- `mask` prima oblike bez oznake koordinatnog sistema i pretpostavlja da su u CRS-u rastera. Ako se ne preklapaju, javlja `ValueError: Input shapes do not overlap raster`; ako se brojevi slučajno preklope, a CRS se razlikuje, isječe pogrešno mjesto bez upozorenja. Zato se prije `mask` mora provjeriti da su vektor i raster u istom CRS-u.