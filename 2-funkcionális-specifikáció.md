# 2. FUNKCIONÁLIS SPECIFIKÁCIÓ — AKASZTÓFA JÁTÉK (HANGINGTREE)

**HangingTree Webalkalmazás Detailed Functional Requirements & Use Cases**

---

## 1. Rendszerfunkciók Részletes Leírása

A **HangingTree** alkalmazás célja, hogy interaktív, szórakoztató és hiba-toleráns játékélményt nyújtson. A legújabb fejlesztési ciklusban bevezetett újításokkal és kódnyelvi javításokkal a funkciók köre és megbízhatósága jelentősen bővült:

* **Egyedi Betűtippelés:** A játékos a *Character Input* mezőbe beírhat egyetlen betűt. A `'Submit your try'` gombra kattintva a rendszer ellenőrzi a betűt. Jó találat esetén kiírja a helyére, rossz találat esetén pedig frissíti az akasztófa képét.
* **Teljes Szótippelés:** A játékos a *Guess Input* mező segítségével a teljes szót is megtippelheti egyben. A `'Submit your guess'` gomb megnyomásakor a rendszer ellenőrzi a teljes szót. Helyes tipp esetén azonnali győzelem a jutalom.
* **Hibás Szótippelési Logika és Game Over Kezelés:** Ha a játékos hibás szót ad meg a *Guess* mezőben, a rendszer azonnal meghívja a *Game Over* logikát, így a vesztés állapota azonnal lefut.
* **Egységesített Értesítési Üzenetek (Game Over Szövegezés):** Az értesítési rendszer visszajelzései pontossá és egyértelművé váltak: a korábbi `'not matching'` kifejezés helyett a szabványos `'game over'` értesítés jelenik meg a felületen.
* **Gépelési Hibák és Útvonal-hivatkozások Javítása (Typo Fixes):** A kódbázisban és a felületi elemekben előforduló elgépelések (`'wolrd'` -> `'word'`, `'menage'` -> `'manage'`) átfogóan javításra kerültek, beleértve a `manageSelectedWord` komponens pontos import útvonalát is.
* **TypeScript Szintaktikai Szigorítás:** Minden TypeScript fájlban pótlásra kerültek a hiányzó pontosvesszők, megszüntetve a szintaktikai figyelmeztetéseket.
* **Hófehér Állapotkép Háttér (White Image Background):** Az akasztófa állapotképének stílusa frissült: tiszta fehér hátteret kapott a jobb kontrasztért.
* **Konzolos Hibakereső Kijelzés:** A fejlesztést és ellenőrzést segítve a rendszer a kiválasztott szót kiírja a böngésző konzoljára.

---

## 2. Felhasználói Szerepkörök

* **Játékos:** A böngészőben megnyitja a játékot, tippel a betűkre vagy a teljes szóra, és élvezi a vizuális `'game over'` és `'victory'` értesítéseket.
* **Fejlesztő / Tesztelő:** A konzolüzeneteket és az egyedi értesítéseket használva ellenőrzi a játék logikai menetét és teszteli az alkalmazást.

---

## 3. Felületi Elemeink és Gombok Használata

| Felületi Elem / Gomb | Részletes Feladat és Működési Leírás |
| :--- | :--- |
| **HangingTree (Főcím)** | A képernyő legtetején található vastag felirat. Arra szolgál, hogy azonosítsa a weboldalt és jelezze a játék nevét. |
| **Akasztófa állapotkép** | A főcím alatt elhelyezkedő rajzolt kép. Kezdetben egy üres állványt ábrázol, de minden hibás tipp után frissül a következő fázisra. Háttérszíne hófehérre frissült a maximális kontrasztért. |
| **Egyedi Értesítés Box (Notification)** | A játékos tévedései vagy győzelme esetén felbukkanó saját értesítő komponens, amely most már pontos `'game over'` üzenetet jelenít meg vesztéskor. |
| **Rejtett szó vonalkái** | Középen található vízszintes vonalak sorozata. Ahány vonalka van kirakva, pontosan annyi betűből áll a kitalálandó szó. Jó találat esetén kiíródik a betű. |
| **Kitalált és hibás betűk kijelzője** | A vonalkák alatt megjelenő rész. A hibás betűk pontosvesszők nélkül, tisztán jelennek meg. |
| **Character? (Betű beviteli címke)** | A felső beviteli doboz feletti dőlt felirat. Jelzi, hogy ez a mező egyetlen betű kipróbálására való. |
| **Betű beviteli mező (Character Input Box)** | Egy kis méretű szövegdoboz. Arra szolgál, hogy a játékos begépelje a tippelni kívánt egyetlen betűt. |
| **Submit your try (Betű beküldő gomb)** | Lila színű gomb. Arra szolgál, hogy a beírt betűt elküldje a gépnek ellenőrzésre. |
| **Szürke elválasztó vonal** | Szürke vízszintes vonal a képernyő közepén. Elválasztja a betűtippelést a teljes szó tippelésétől. |
| **Guess? (Szó beviteli címke)** | Az alsó beviteli doboz feletti dőlt felirat. Jelzi, hogy ide a teljes szót be lehet írni egyszerre. |
| **Szó beviteli mező (Guess Input Box)** | Szélesebb szövegdoboz. Arra szolgál, hogy a játékos begépelje a teljes szót egyben. |
| **Submit your guess (Szó beküldő gomb)** | Lila színű gomb. Arra szolgál, hogy a beírt teljes szót elküldje a gépnek ellenőrzésre. Hibás szótipp esetén azonnal `'game over'` állapotot vált ki. |