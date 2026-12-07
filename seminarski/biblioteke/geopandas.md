> Pravila: pišem svojim riječima, u kratkim tačkama. Pišem dok radim, ne unaprijed.
> Ispod svake bilješke stavim link izvora i prepišem ga u izvori.md.
> Isječak koda ide samo ako sam ga sam pokrenuo. Prazno mjesto dopunim iz dokumentacije prije PDF-a.

# GeoPandas

## 1. Čemu služi i koje probleme rješava
- Spaja tabelu (redovi, kolone, atributi) sa geometrijom (oblici iz Shapelyja) u jednu strukturu — GeoDataFrame.
- Bez nje bi geometrije i podaci o njima (ime opštine, šifra, površina) bili odvojeni, pa bi svako spajanje i filtriranje zahtijevalo ručno praćenje koji oblik pripada kojem redu.
- Dodaje ono što Shapely nema: koordinatni sistem (`crs`) i mogućnost prebacivanja između sistema (`to_crs`), jer pojedinačna Shapely geometrija ne zna u kojem je sistemu.
- Omogućava rad sa cijelom kolekcijom oblika odjednom (presjek svih 23 opština sa okvirom rastera u jednom pozivu), umjesto petlje oblik po oblik.
- Crta karte direktno iz tabele (`plot`), bez ručnog podešavanja — boja poligona zavisi od vrijednosti u koloni.

## 2. Glavne karakteristike
- GeoDataFrame je tabela sa kolonom `geometry` u kojoj su oblici; GeoSeries je samo ta kolona, uz koordinatni sistem.
- `GeoSeries(lista_geometrija, crs=...)` pravi niz geometrija sa koordinatnim sistemom. Sama Shapelyjeva geometrija ne pamti CRS, pa za `to_crs` treba GeoSeries ili GeoDataFrame.
- `GeoSeries(lista, index=lista_naziva, crs=...)` omogućava imenovanje redova (npr. po poluprečniku).

## 3. Najvažnije mogućnosti (4 do 5, uz kratak isječak)
 
**Učitavanje i osnovni podaci**
- `read_file`: učitavanje granica u tabelu (23 reda, kolona `shapeName`).
- `.crs`, `.total_bounds`: koordinatni sistem i okvir svih oblika zajedno.
- `.iloc[0]` vraća element po poziciji (npr. samu geometriju iz GeoSeries-a).
- `GeoSeries.bounds` vraća tabelu sa kolonama `minx`, `miny`, `maxx`, `maxy`: okvir svake geometrije.
 
**Promjena koordinatnog sistema**
- `.to_crs(...)` preračunava koordinate u drugi sistem i vraća novi objekat (original ostaje nepromijenjen).
 
**Prostorni upiti i spajanja**
- `.intersection` i `.area`: presjek svih oblika odjednom i površina.
- `series.map(drugi_series)` povezuje tabelu sa geometrijom po nazivu (npr. po nazivu opštine) — praktično join po imenu.
 
**Crtanje karata**
- `GeoDataFrame.plot(column=...)` boji poligone prema koloni (koropletna karta); parametri `cmap`, `legend`, `legend_kwds`, `ax`.
- `GeoDataFrame.boundary` vraća samo granice poligona (linije), koje se mogu nacrtati preko rastera.

## 4. Formati i tipovi podataka
- Učitao sam GeoJSON; oblici su Polygon i MultiPolygon.
 
## 5. Prednosti i ograničenja
**Prednosti:**
- Učitavanje geoprostornih fajlova u jednom pozivu (`read_file`) — ne treba ručno parsirati format.
- Prebacivanje CRS-a (`to_crs`) jednom naredbom na cijeloj tabeli; original ostaje nepromijenjen.
- Karte direktno iz podataka (`plot(column=...)`) bez dodatne biblioteke za vizualizaciju.
 
**Ograničenja:**
- Površina i dužina u stepenima nemaju smisla — uvijek prebaciti u metarski sistem prije računanja.
- Učitava sve podatke u memoriju — za vrlo velike skupove podataka može biti problem (u mom radu nije bio, jer su 23 poligona).
- Ne radi direktno sa rasterima — za isjecanje rastera treba Rasterio, a GeoPandas samo priprema geometrije.
 

## 6. Odnos prema drugim bibliotekama
- Oblike u tabeli čuva kao Shapely oblike; sa `box` iz Shapely-ja može da se presiječe cijela tabela odjednom.
- Za isjecanje rastera (Rasterio) geometrije se izvlače iz GeoDataFrame-a/GeoSeries-a i prevode preko `mapping()` (vidi shapely.md i rasterio.md).
 
## Izvori
- GeoPandas dokumentacija: https://geopandas.org/en/stable/