# Praćenje do odbrane

Kvačica: zamijeni [ ] sa [x]. Datumi su pretpostavka (odbrana oko 2. do 4. decembra), prilagodi ih.
Rok: profesoru se javljam najkasnije sedmicu prije odbrane.

## Faza 1: priprema (16.11. – 17.11.)
- [x] Struktura foldera i fajlova na mjestu
- [x] Instalirano: VS Code, Python, Jupyter, biblioteke
- [x] Uvozi rade u analiza.ipynb
- [x] Preuzete granice opština (geoBoundaries ADM1, 2017), izvor upisan
- [x] Provjera granica: 23 poligona umjesto 25 (bez Tuzi i Zete), zapisati kao ograničenje
- [x] Preuzet WorldCover (pločica N42E018), izvor upisan
- [x] Provjera pokrivenosti rastera: jug granica (41,85°) je ispod ivice rastera (42,0°), izmjereno i odlučeno o drugoj pločici
- [x] Prvo učitavanje podataka (broj opština, CRS, rezolucija)
- [x] Preuzeta i spojena pločica N39E018
- [x] Teorija 1.1 i 1.2 u teorija.md

## Faza 2: primjer (19.11. – 22.11.)

### Nivo 1: država → opštine
- [x] Rječnik `NAZIVI` (šifre klasa → nazivi)
- [x] 5a: isjecanje jedne opštine (Tivat), provjera površine poligona
- [x] 5b: funkcija `udjeli()` (procenti klasa bez NoData)
- [x] 5c: petlja kroz svih 23 opštine, tabela 23 × 10, zbir 100 u svakoj
- [x] 6: tabela sa nazivima klasa i karta udjela izgrađenog (`slike/karta_izgradjeno_opstine.png`)
- [x] Tabela sačuvana u `podaci/obradjeno/udjeli_po_opstinama.csv`
- [x] Šest karata klasa (`slike/karte_klase_opstine.png`)
- [x] Provjera vode (Bar, Podgorica, Ulcinj) — potvrđeno: Skadarsko jezero
- [ ] Provjera žbunja na sjeveru (zašto je 0,0% u sedam opština)
- [ ] Provjera močvare u Ulcinju

### Nivo 2: od opštine do grada
- [x] Provjera centra Podgorice (Trg nezavisnosti, 42,4412 N / 19,2631 E) na mapi
- [x] 7a: tačka, prebacivanje u EPSG:32634
- [x] 7b: buffer 1/3/5/10 km, provjera površina
- [x] 7c: povratak krugova u stepene (CRS rastera)
- [x] 8a: prstenovi (razlika krugova)
- [x] 8b: udio izgrađenog po prstenu
- [x] 9: grafikon udjela po udaljenosti
- [x] Karta prstenova preko stvarnog rastera
- [x] Primjer završen (nivo 1 i nivo 2)
- [x] Provjereno iz izvora: 1° širine ≈ 111 km, 1° dužine ≈ 111 km × cos(širina) (82 km na 42,44° N); izvori upisani u izvori.md

## Faza 3: sistematizacija (poslije primjera)
- [ ] biblioteke/shapely.md — sastaviti iz bilješki (mapping, buffer, difference, Point, box, is_valid)
- [ ] biblioteke/geopandas.md — sastaviti iz bilješki (GeoDataFrame, GeoSeries, to_crs, plot, map, bounds)
- [ ] biblioteke/rasterio.md — sastaviti iz bilješki (open, merge, mask, profile, transform)
- [ ] teorija.md, dio 1.3: Python u GIS-u (nije početo)

## Dokumentacija
- [ ] izvori.md: stranica legende klasa WorldCover (nije upisana)
- [ ] izvori.md, red #6: provjeriti i upisati tačan izvor koordinata centra Podgorice
- [ ] Ograničenja za PDF — skupiti na jedno mjesto: granice 2017 (23 opštine, bez Tuzi/Zete), udjeli računati samo za kopno, ćelija nije 10×10 m, izbor centra Podgorice proizvoljan, ćelija u stepenima nije svuda iste površine

## Pisanje
- [ ] PDF, dio 2 (Biblioteke) — prvi na redu, teorija je prioritet
- [ ] PDF, dio 1 (Teorijska osnova)
- [ ] PDF, dio 3 (Primjer)
- [ ] PDF, dio 4 (Rezultati i zaključci)
- [ ] Slajdovi iz PDF-a
- [ ] Dvije timed probe (cilj 18–19 min)

## Rokovi
- [ ] Javiti profesoru datum odbrane (najkasnije sedmicu prije; cilj: prije ~24.11, ranije bolje)
