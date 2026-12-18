# 4. BUGREPORT ÉS HIBAJEGYZÉK — AKASZTÓFA JÁTÉK (HANGINGTREE)

**HangingTree Webalkalmazás Defect Tracking & Bug Report Documentation**

---

## 1. Bevezetés

Ez a dokumentum a **HangingTree** projekt fejlesztése és tesztelése során azonosított hibákat, azok reprodukálásának lépéseit, valamint a megoldásuk állapotát tartalmazza időrendi sorrendben.

---

## 2. Részletes Hibajegyzék

* **BUG-01: Elnevezési és szerkezeti hiba a leírásban**

  * **Reprodukálás lépései:**
    1. Nyisd meg a repository-t.
    2. Vizsgáld meg a fájllistát.
    3. A README fájl neve hibás volt és felesleges másolat létezett.
  * **Alkalmazott javítás:** A hibás másolatot töröltük, a fő README-t átneveztük.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-02: Összeomlási kockázat a hibaoldalon (Null-Safety)**

  * **Reprodukálás lépései:**
    1. Navigálj egy nem létező útvonalra paraméterek nélkül.
    2. A hibaoldal nem kezelte a hiányzó értékeket és összeomlott.
  * **Alkalmazott javítás:** Null-safety ellenőrzéseket építettünk be az error handlerbe.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-03: Gépelési hiba a beküldő függvényben**

  * **Reprodukálás lépései:**
    1. Kattints a beküldő gombra.
    2. A konzol függvényelgépelés miatt hibát dobott.
  * **Alkalmazott javítás:** Kijavítottuk a függvényneveket és hivatkozásokat.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-04: Akasztófa állapotképek betöltési hibája**

  * **Reprodukálás lépései:**
    1. Tippelj hibás betűt.
    2. A kép nem töltődött be a hibás könyvtárútvonal miatt.
  * **Alkalmazott javítás:** Pontosítottuk a képek mappa-útvonalát az assets modulban.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-05: Többszörös életszám-levonás üres bevitelnél**

  * **Reprodukálás lépései:**
    1. Hagyjad üresen a beviteli mezőt.
    2. Kattints többször a Submit gombra.
    3. A rendszer indokolatlanul életeket vont le.
  * **Alkalmazott javítás:** Bemeneti érvényesítést és ellenőrzést adtunk a tippelési blokkhoz.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-06: Stíluslap útvonal és CSS Import fordítási hiba**

  * **Reprodukálás lépései:**
    1. Indítsd el a build folyamatot.
    2. A külső CSS import fordítási hibát okozott.
  * **Alkalmazott javítás:** A stílusokat közvetlenül a Svelte komponensbe integráltuk (SFC).
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-07: Keskeny beviteli mező és hiányzó hibás tippek**

  * **Reprodukálás lépései:**
    1. Írj be egy hosszabb szót a Guess mezőbe.
    2. A mező túl keskeny volt és nem látszódtak a hibák.
  * **Alkalmazott javítás:** Megnöveltük a mező szélességét és javítottuk a kijelzést.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-08: Gépelési hiba a 'Word' szóban és hiányzó konzol log**

  * **Reprodukálás lépései:**
    1. Indítsd el a játékot.
    2. A felületen elgépelés volt a `'Word'` feliratban, és nem volt fejlesztői log.
  * **Alkalmazott javítás:** Kijavítottuk a gépelést és hozzáadtuk a `console.log(selectedWord)` funkciót.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-09: Hiányzó hibaoldal stílus és sötét képháttér**

  * **Reprodukálás lépései:**
    1. Nyisd meg a hibaoldalt és vizsgáld meg az akasztófa képeket.
    2. A hibaoldal stílustalan volt, a képek háttere sötét.
  * **Alkalmazott javítás:** Egyedi CSS-t adtunk a hibaoldalnak, a képek hátterét világosítottuk.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-10: Hibás szótippelési logika hiánya és felesleges pontosvesszők**

  * **Reprodukálás lépései:**
    1. Tippelj rossz szót a Guess mezőben -> nem vonódott le élet.
    2. Nézd meg a hibás betűket -> felesleges pontosvesszők látszódtak.
  * **Alkalmazott javítás:** Megírtuk a wrong guessing logikát (életlevonás) és töröltük a pontosvesszőket a komponensekből.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-11: Gépelési hibák és hibás útvonal-hivatkozások a kódkönyvtárban**

  * **Reprodukálás lépései:**
    1. Ellenőrizd az import útvonalakat és a fájlneveket.
    2. A kódkönyvtárban elgépelések fordultak elő és hiányoztak a TypeScript pontosvesszők.
  * **Alkalmazott javítás:** Kijavítottuk az elgépeléseket, pontosítottuk a `manageSelectedWord` útvonal-hivatkozását, és pótoltuk a hiányzó pontosvesszőket.
  * **Státusz:** `[MEGOLDOVA]`

* **BUG-12: Félrevezető 'Not Matching' értesítési üzenet vesztéskor**

  * **Reprodukálás lépései:**
    1. Tippelj hibás szót a Guess mezőben.
    2. A felületen a `'Not Matching!!'` felirat jelent meg a pontos `'Game Over'` státusz helyett.
  * **Alkalmazott javítás:** A `+page.svelte` fájlban az értesítés szövegét átírtuk `'game over'` értékre.
  * **Státusz:** `[MEGOLDOVA]`