# 3. TESZTELÉSI JEGYZŐKÖNYV — AKASZTÓFA JÁTÉK (HANGINGTREE)

**HangingTree Webalkalmazás Chronological Test Execution Log**

---

## 1. Bevezetés és Tesztelési Környezet

A tesztelés során a **HangingTree** alkalmazás funkcionális működését, az állapotváltozásokat és a felületi megjelenést ellenőriztük szigorú időrendi sorrendben (**2026. szeptember 16. és október 9. között**).

---

## 2. Időrendi Tesztesetek Jegyzőkönyve

| ID | Dátum | Funkció / Modul | Elvárt működés | Tényleges eredmény | Státusz |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | 2026.09.16 | README & Alapok | README elnevezés javítása. | Megfelelően megjelent. | **SIKERES** |
| **TC-02** | 2026.09.16 | Hibaoldal Komponens | Hibaoldal váz felépítése. | Szerkezet létrejött. | **SIKERES** |
| **TC-03** | 2026.09.17 | Hibaoldal Biztonság | Null-safety ellenőrzés. | Az oldal nem omlik össze. | **SIKERES** |
| **TC-04** | 2026.09.18 | Discord Integráció | Commit szabályzat tesztje. | Beállítások sikeresek. | **SIKERES** |
| **TC-05** | 2026.09.18 | Akasztófa Képek | Állapotképek beillesztése. | Képek rendelkezésre állnak. | **SIKERES** |
| **TC-06** | 2026.09.19 | Szóválasztó Logika | Véletlenszerű sorsolás. | Sorsolt szó megjelent. | **SIKERES** |
| **TC-07** | 2026.09.20 | Gombkezelés | Gombkezelő lefutása. | Hibátlan lefutás. | **SIKERES** |
| **TC-08** | 2026.09.23 | Képek & Betűk | Eltalált betűk kijelzése. | Jó betűk bekerülnek. | **JAVÍTVA** |
| **TC-09** | 2026.09.24 | GitHub Auto Deploy | Automatikus közzététel. | Élő oldal frissül. | **SIKERES** |
| **TC-10** | 2026.09.25 | Falsy Input Szűrés | Üres bemenet szűrése. | Nem von le életet. | **JAVÍTVA** |
| **TC-11** | 2026.09.26 | SFC & Szótipp Logika | Teljes szótippelés. | Azonnali győzelem működik. | **JAVÍTVA** |
| **TC-12** | 2026.09.27 | Elrendezés Finomítás | Szótipp mező szélessége. | Felület kényelmes. | **JAVÍTVA** |
| **TC-13** | 2026.09.28 | Takarítás & Színek | Végleges vizuális állapot. | Felület letisztult. | **SIKERES** |
| **TC-14** | 2026.10.03 | Konzol Log & Hibaoldal CSS | `console.log(selectedWord)` és Hibaoldal stílus tesztje. | A szó megjelenik a konzolon, hibaoldal esztétikus. | **SIKERES** |
| **TC-15** | 2026.10.04 | Hibás Szótipp & Pontosvessző Mentesítés | Rossz szótipp életszám-levonása, excluded chars pontosvesszők nélkül. | Élet levonódik, hibás betűk tisztán látszanak. | **SIKERES** |
| **TC-16** | 2026.10.06 | Képháttér Fehérítés | Akasztófa kép háttérszínének állítása `rgb(255, 255, 255)`-re. | A kép háttere hófehér és kontrasztos lett. | **SIKERES** |
| **TC-17** | 2026.10.07 | Gépelési Hibák és TypeScript Javítás | Gépelések (`wolrd`, `menage`) és hiányzó pontosvesszők javítása. | A kód tiszta, az importok és fordítás hibátlanok. | **JAVÍTVA** |
| **TC-18** | 2026.10.08 | Saját Értesítési Rendszer | Self-made notification komponens beillesztése és tesztje. | Az értesítés vizuálisan megjelenik a felületen. | **SIKERES** |
| **TC-19** | 2026.10.09 | Game Over Szövegezés Javítás | Értesítési szöveg cseréje `'not matching'`-ről `'game over'`-re. | A felületen a pontos `'game over'` felirat jelenik meg. | **JAVÍTVA** |