> Pravila: pišem svojim riječima, u kratkim tačkama. Pišem dok radim, ne unaprijed.
> Ispod svake bilješke stavim link izvora i prepišem ga u izvori.md.
> Isječak koda ide samo ako sam ga sam pokrenuo. Prazno mjesto dopunim iz dokumentacije prije PDF-a.

# GeoPandas

## 1. Čemu služi i koje probleme rješava
(Podsjetnik: šta dodaje običnoj tabeli i zašto je to korisno)

## 2. Glavne karakteristike
(Podsjetnik: osnovne strukture podataka, kolona sa geometrijama, rad sa koordinatnim sistemima)

## 3. Najvažnije mogućnosti (4 do 5, uz kratak isječak)
(Podsjetnik: učitavanje fajlova, promjena koordinatnog sistema, prostorni upiti i spajanja, crtanje karata)

## 4. Formati i tipovi podataka
(Podsjetnik: koje vektorske formate čita i piše)

## 5. Prednosti i ograničenja
(Podsjetnik: šta je jednostavno, šta je sa velikim skupovima podataka. Dopuni iz dnevnika.)

## 6. Odnos prema drugim bibliotekama
(Podsjetnik: na kojim bibliotekama je izgrađena i koje koristi za učitavanje i crtanje)

## Izvori
-

____________________________________________________________________________________________________

## 2. Glavne karakteristike
- GeoDataFrame je tabela sa kolonom `geometry` u kojoj su oblici; GeoSeries je samo ta kolona, uz koordinatni sistem.

## 3. Najvažnije mogućnosti
- `read_file`: učitavanje granica u tabelu (23 reda, kolona `shapeName`).
- `.crs`, `.total_bounds`: koordinatni sistem i okvir svih oblika zajedno.
- `.to_crs`: prebacivanje u drugi sistem (stepeni u metre).
- `.intersection` i `.area`: presjek svih oblika odjednom i površina.
- `GeoDataFrame.plot(column=...)` boji poligone prema koloni (koropletna karta); parametri `cmap`, `legend`, `legend_kwds`, `ax`.
- `GeoDataFrame.boundary` vraća samo granice poligona (linije), koje se mogu nacrtati preko rastera.
- `series.map(drugi_series)` povezuje tabelu sa geometrijom po nazivu opštine.
- `GeoSeries(lista_geometrija, crs=...)` pravi niz geometrija sa koordinatnim sistemom. Sama Shapelyjeva geometrija ne pamti CRS, pa za `to_crs` treba GeoSeries ili GeoDataFrame.
- `to_crs(...)` preračunava koordinate u drugi sistem i vraća novi objekat.
- `.iloc[0]` vraća element po poziciji (npr. samu geometriju iz GeoSeries-a).
- `GeoSeries.bounds` vraća tabelu sa kolonama `minx`, `miny`, `maxx`, `maxy`: okvir svake geometrije.
- `GeoSeries(lista, index=lista_naziva, crs=...)` omogućava imenovanje redova (npr. po poluprečniku).

## 4. Formati i tipovi podataka
- Učitao sam GeoJSON; oblici su Polygon i MultiPolygon.

## 5. Prednosti i ograničenja
- Površinu ne računati u stepenima, nego u metarskom sistemu (EPSG:32634).

## 6. Odnos prema drugim bibliotekama
- Oblike u tabeli čuva kao Shapely oblike; sa `box` iz Shapely-ja može da se presiječe cijela tabela odjednom.

____________________________________________________________________________________________________