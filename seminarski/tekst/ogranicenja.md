# Ograničenja rada
 
Spisak za PDF dio 4.2 (Zaključak). Svako ograničenje je otkriveno tokom rada i zapisano u dnevniku.
 
## 1. Granice opština iz 2017. godine
- Skup podataka (geoBoundaries ADM1) sadrži 23 opštine. Danas ih ima 25 — Tuzi i Zeta su se izdvojile iz Podgorice, ali u ovim podacima još pripadaju njoj.
- Posljedica: Podgorica u analizi ima veću površinu nego današnja opština, pa su udjeli klasa (npr. izgrađeno 2,5%) uprosječeni na većem području.
 
## 2. Samo kopnena površina
- Poligoni opština obuhvataju samo kopno, ne i more.
- Posljedica: priobalne opštine (Tivat, Bar, Budva, Herceg Novi, Kotor, Ulcinj) nemaju morsku površinu u proračunu. Udjeli klasa su računati od kopnene površine opštine.
 
## 3. Ćelija rastera nije tačno 10 × 10 m
- WorldCover raster je u stepenima (EPSG:4326), rezolucija 8,33e-05°. Na 42°N to je oko 6,8 m (istok–zapad) × 9,3 m (sjever–jug), ne 10 × 10 m.
- Posljedica: površine računate brojanjem ćelija su približne, ali greška je mala i konzistentna unutar područja rada.
 
## 4. Proizvoljan izbor centra Podgorice
- Centar za buffer analizu (nivo 2) je Trg nezavisnosti (42,4412°N, 19,2631°E). To je proizvoljan izbor — drugi centar bi dao druge udjele po prstenovima.
- Najveći uticaj je na prsten 0–1 km (najmanji, 3,14 km²), gdje pomjeranje centra za par stotina metara značajno mijenja koje ćelije ulaze u proračun.
 
## 5. Ćelije u stepenima nisu svuda iste površine
- Ćelija na sjeveru područja je nešto uža (istok–zapad) nego na jugu, jer se stepen dužine skraćuje prema polu.
- Na opsegu od 20 km (prstenovi u primjeru) razlika je oko 0,3% — zanemarljivo za ovaj rad, pa su udjeli računati prostim brojanjem ćelija.
 