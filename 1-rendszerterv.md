# 1. RENDSZERTERV — AKASZTÓFA JÁTÉK (HANGINGTREE)

**HangingTree Webalkalmazás Architecture & System Design Specification**

---

## 1. A Rendszer Általános Felépítése

A **HangingTree** egy modern, egyoldalas webalkalmazás (SPA), amely a **SvelteKit** keretrendszerre és **TypeScript** alapokra épül. A rendszer architektúrája teljesen reakcióképes és komponens-alapú. A frissítések során a projektkód jelentős refaktoráláson ment keresztül: az egyetlen nagy fájlba zsúfolt logikát moduláris Svelte komponensekre, független állapotkezelő függvényekre, szigorú TypeScript szintaxis-szabályokra (pontosvesszők pótlása, import útvonal hivatkozások javítása) és egyedi értesítési rendszerre bontottuk.

---

## 2. Fő Komponensek és Moduláris Architektúra

A kódstruktúra átlátható, célorientált modulokból tevődik össze:

| Modul / Komponens | Rendszertechnikai Szerep és Feladat |
| :--- | :--- |
| **Szóválasztó és Állapotkezelő Modul** | A kiválasztott szó kezeléséért felelős modul. Ebben fut a véletlenszerű szóválasztás, a szótippelés ellenőrzése, a konzolos hibakeresés, valamint a javított útvonal-hivatkozásokkal rendelkező szókezelési logika. |
| **Eltalált Betűk Megjelenítője** | Az eltalált betűk és a szó helyőrzőinek vizuális megjelenítéséért felelős komponens. Kezeli a sikeres próbálkozások dinamikus frissítését. |
| **Hibás Betűk Megjelenítője** | A hibásan megtippelt karakterek gyűjtéséért és kirajzolásáért felelős elem. Eltávolítottuk belőle a felesleges elválasztó karaktereket a még letisztultabb megjelenés érdekében. |
| **Akasztófa Állapotkép Kezelő** | Az akasztófa vizuális állapotképeinek dinamikus váltásáért felelős komponens. Ennek hátterét teljesen fehérre frissítettük (`background: rgb(255, 255, 255)`), és javítottuk a komponens-elnevezési gépelési hibákat. |
| **Egyedi Értesítési Komponens** | Saját fejlesztésű visszajelző rendszer, amely a győzelmi, vesztési és hibás szótippelési üzeneteket jeleníti meg a felületen. Az üzenetek szövege egységesítésre került (`not matching` -> `game over`). |
| **Fő Játékoldal** | A komponenseket összefogó nézet, amely összeköti a beviteli mezőket a háttérlogikával és kezeli a játék végét jelző eseményeket. |
| **Egyedi Hibaoldal** | A rendszerhibák és ismeretlen útvonalak esztétikus kezelésére szolgáló komponens, amely letisztult stílust kapott. |

---

## 3. Alkalmazott Technológiák és Eszközök

* **Frontend Keretrendszer:** SvelteKit (Svelte 5 reakcióképes funkciókkal)
* **Programozási Nyelv:** Szigorúan típusos TypeScript (hiányzó pontosvesszők és szintaktikai hibák javításával)
* **Formázás és Stílusok:** HTML5, CSS3 egyedi stíluslapokkal és hófehér kép-háttérrel
* **Verziókövetés és CI/CD:** GitHub repository és GitHub Actions automatizált deploy folyamat

---

## 4. Adatbázis és Rendszerarchitektúra

A webalkalmazás szerveroldali adatbázist nem igényel; statikus kliensoldali alkalmazásként fut. A szókészlet és az állapottagok közvetlenül a TypeScript memóriában és reakcióképes állapotváltozókban tárolódnak. Ez garantálja a villámgyors futást és a minimális erőforrás-igényt.