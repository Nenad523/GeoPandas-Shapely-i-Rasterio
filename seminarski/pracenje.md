# Praćenje do odbrane

Kvačica: zamijeni [ ] sa [x]. Datumi su pretpostavka (odbrana oko 2. do 4. decembra), prilagodi ih.
Rok: profesoru se javljam najkasnije sedmicu prije odbrane.

## Faza 1: priprema (16.11. - 17.11.)
- [x] Struktura foldera i fajlova na mjestu
- [x] Instalirano: VS Code, Python, Jupyter, biblioteke
- [x] Uvozi rade u analiza.ipynb
- [x] Preuzete granice opština (geoBoundaries ADM1, 2017), izvor upisan
- [x] Provjera granica: 23 poligona umjesto 25 (bez Tuzi i Zete), zapisati kao ograničenje
- [x] Preuzet WorldCover (pločica N42E018), izvor upisan
- [x] Provjera pokrivenosti rastera: jug granica (41,85°) je ispod ivice rastera (42,0°), izmjeriti i odlučiti o drugoj pločici
- [x] Prvo učitavanje podataka (broj opština, CRS, rezolucija)
- [x] Preuzeti i spojiti pločicu N39E018
- [x] Teorija 1.1 i 1.2 u teorija.md
- [ ] biblioteke/shapely.md (poslije primjera)
- [ ] biblioteke/geopandas.md (poslije primjera)
- [ ] biblioteke/rasterio.md (poslije primjera)

## Faza 2: primjer (od 19.11.)

### Nivo 1: država → opštine
- [x] Rječnik `NAZIVI` (šifre klasa → nazivi)
- [x] 5a: isjecanje jedne opštine (Tivat), provjera površine poligona
- [x] 5b: funkcija `udjeli()` (procenti klasa bez NoData)
- [x] 5c: petlja kroz svih 23 opštine, tabela 23 × 10, zbir 100 u svakoj
- [x] 6: tabela sa nazivima klasa i karta udjela izgrađenog (`slike/karta_izgradjeno_opstine.png`)
- [x] Tabela sačuvana u `podaci/obradjeno/udjeli_po_opstinama.csv`
- [x] Šest karata klasa (`slike/karte_klase_opstine.png`)
- [x] Provjera: voda (Bar, Podgorica, Ulcinj), žbunje na sjeveru, močvara (Ulcinj)

### Nivo 2: od opštine do grada (po potrebi se smanjuje prvo)
- [x] Provjera centra Podgorice (19.26, 42.44) na karti
- [ ] 7: tačka, prebacivanje u EPSG:32634, buffer 1/3/5/10 km, povratak u stepene
- [x] 8a: prstenovi (razlika krugova)
- [x] 8b: udio izgrađenog po prstenu
- [x] 9: grafikon udjela po udaljenosti
- [x] Primjer završen (nivo 1 i nivo 2)
- [x] Provjereno iz izvora: 1° širine ≈ 111 km, 1° dužine ≈ 111 km × cos(širina) (82 km na 42,44° N); izvori upisani u izvori.md
- [x] Karta prstenova preko stvarnog rastera

### Dokumentacija
- [ ] izvori.md: stranica legende klasa WorldCover
- [ ] Ograničenja za PDF: granice 2017, 23 opštine, samo kopno, ćelija nije 10 × 10 m