# Praćenje do odbrane

Kvačica: zamijeni [ ] sa [x].
Rok profesoru: najkasnije sedmicu prije odbrane.

---

## Faza 1: priprema (16.11. – 17.11.) ✅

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

## Faza 2: primjer (19.11. – 22.11.) ✅

### Nivo 1: država → opštine
- [x] Rječnik `NAZIVI` (šifre klasa → nazivi)
- [x] 5a: isjecanje jedne opštine (Tivat), provjera površine poligona
- [x] 5b: funkcija `udjeli()` (procenti klasa bez NoData)
- [x] 5c: petlja kroz svih 23 opštine, tabela 23 × 10, zbir 100 u svakoj
- [x] 6: tabela sa nazivima klasa i karta udjela izgrađenog
- [x] Tabela sačuvana u CSV
- [x] Šest karata klasa
- [x] Provjera vode (Bar, Podgorica, Ulcinj) — potvrđeno: Skadarsko jezero
- [ ] Provjera žbunja na sjeveru (zašto je 0,0% u sedam opština) — *opciono, ne blokira pisanje*
- [ ] Provjera močvare u Ulcinju — *opciono, ne blokira pisanje*

### Nivo 2: od opštine do grada
- [x] 7a–7c: centar, buffer, povratak u stepene
- [x] 8a–8b: prstenovi i udjeli
- [x] 9: grafikon i karta prstenova
- [x] Primjer završen (oba nivoa)

---

## Faza 3: dopuna bilješki (TRENUTNA FAZA)

Cilj: dopuniti .md fajlove tako da su dovoljni kao izvor za pisanje PDF-a.
Pravilo: teorija objašnjava pojam i princip, primjer samo kaže "primijenio sam to" — bez ponavljanja.

### 3A. Biblioteke — sekcija 1 "Čemu služi" (prazno u sve tri)
- [ ] shapely.md — sekcija 1: čemu služi, koji problem rješava, šta bi bilo bez nje
- [ ] geopandas.md — sekcija 1: čemu služi, šta dodaje Shapelyju
- [ ] rasterio.md — sekcija 1: čemu služi, sa kojim podacima radi

### 3B. Biblioteke — sekcija 5 "Prednosti i ograničenja" (dopuniti iz dnevnika)
- [ ] shapely.md — sekcija 5: dodati: ne zna CRS, ne zna atribute, ravan račun
- [ ] geopandas.md — sekcija 5: dodati: površina u stepenima nema smisla, radi u memoriji
- [ ] rasterio.md — sekcija 5: već ima 3 tačke, provjeriti da li treba još

### 3C. Biblioteke — sekcija 2 "Glavne karakteristike" (obogatiti gdje je tanko)
- [ ] shapely.md — sekcija 2: sada 2 tačke, dodati bar jednu (npr. ravan račun, tipovi geometrija)
- [ ] geopandas.md — sekcija 2: 3 tačke, ok — samo provjera
- [ ] rasterio.md — sekcija 2: 2 tačke, ok — samo provjera

### 3D. Biblioteke — izvori
- [ ] shapely.md — dodati link na zvaničnu dokumentaciju (shapely.readthedocs.io)
- [ ] geopandas.md — dodati link na zvaničnu dokumentaciju (geopandas.org)
- [ ] rasterio.md — dodati link na zvaničnu dokumentaciju (rasterio.readthedocs.io)

### 3E. Teorija
- [ ] teorija.md, sekcija 1.3 "Python u GIS-u": zašto Python, šta rade tri biblioteke ukratko (1–2 rečenice svaka), kako kernel/okruženje rade, prelaz na dio 2

---

## Faza 4: dokumentacija

- [ ] izvori.md: dodati stranicu legende klasa WorldCover (ESA PUM dokument ili web stranica)
- [ ] izvori.md, red #6: upisati tačan izvor koordinata centra Podgorice (Wikipedia članak ili OSM)
- [ ] izvori.md: dodati redove za zvaničnu dokumentaciju tri biblioteke (Shapely, GeoPandas, Rasterio)
- [ ] Ograničenja — skupiti na jedno mjesto (za PDF dio 4):
  - granice iz 2017 (23 opštine, bez Tuzi i Zete)
  - udjeli računati samo za kopno (poligoni ne obuhvataju more)
  - ćelija nije tačno 10×10 m (raster u stepenima, na 42° N oko 6,8 × 9,3 m)
  - izbor centra Podgorice proizvoljan (utiče na prsten 0–1 km)
  - ćelija u stepenima nije svuda iste površine (na 20 km opsegu razlika ~0,3%)

---

## Faza 5: pisanje PDF-a

Tok: Claude napiše nacrt → korisnik pregleda i ispravi → finalna verzija.
Redoslijed: dio 2 prvi (teorija je prioritet), pa 1, pa 3, pa 4, pa Uvod i Literatura.
Pravilo: ne ponavljati u primjeru ono što je već rečeno u teoriji.

### Dio 2: Biblioteke (~9 min, ~3 min svaka)
- [ ] 2.1 Shapely — nacrt
- [ ] 2.1 Shapely — pregled i ispravke
- [ ] 2.2 GeoPandas — nacrt
- [ ] 2.2 GeoPandas — pregled i ispravke
- [ ] 2.3 Rasterio — nacrt
- [ ] 2.3 Rasterio — pregled i ispravke

### Dio 1: Teorijska osnova (~3 min)
- [ ] 1.1 Geoprostorni podaci — nacrt
- [ ] 1.2 Koordinatni sistemi — nacrt
- [ ] 1.3 Python u GIS-u — nacrt
- [ ] Dio 1 — pregled i ispravke

### Dio 3: Primjer (~4,5 min)
- [ ] 3.1 Problem i podaci — nacrt
- [ ] 3.2 Tok rada — nacrt
- [ ] 3.3 Koraci po bibliotekama — nacrt
- [ ] Dio 3 — pregled i ispravke

### Dio 4: Rezultati i zaključci (~2,5 min)
- [ ] 4.1 Rezultati — nacrt (tabele, karte, ključni nalaz)
- [ ] 4.2 Zaključak — nacrt (ograničenja, šta bi se moglo dalje)
- [ ] Dio 4 — pregled i ispravke

### Uvod i Literatura
- [ ] Uvod — nacrt (~1 min, piše se zadnji jer referencira cijeli rad)
- [ ] Literatura — formatirani spisak izvora iz izvori.md

### Sklapanje
- [ ] Svi dijelovi spojeni u jedan PDF
- [ ] Provjera dužine (cilj: 4–9+ stranica proširenog govornog teksta)
- [ ] Provjera da se teorija ne ponavlja u primjeru

---

## Faza 6: prezentacija i odbrana

- [ ] 16 slajdova iz PDF-a (po tabeli_povezivanja.md)
- [ ] tabela_povezivanja.md ažurirana sa stvarnim sadržajem
- [ ] Prva timed proba (cilj: 18–19 min)
- [ ] Ispravke poslije prve probe
- [ ] Druga timed proba
- [ ] Javiti profesoru datum odbrane

---

## Rezime: šta je sljedeće

**Sada radimo:** Faza 3 — dopuna bilješki u biblioteke/*.md i teorija.md
**Poslije toga:** Faza 4 (dokumentacija) → Faza 5 (PDF) → Faza 6 (slajdovi i proba)