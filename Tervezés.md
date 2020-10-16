# Feladatkiírás:
Az első fázis során a tervezésen van a hangsúly. Ebben a részben a rendszer architektúraterveit kell elkészíteni. A beadáskor az SDL folyamat requirements és design fázisaihoz tartozó dokumentumokat, valamint egy tesztelési tervet kell leadni. Ezeket az anyagokat a projekt wiki oldalán kell elkészíteni. (A beadás a wiki git commit.)
**Határidő**
**2020.10.18.**
# Követelmények
## Funkcionális követelmények
A "megrendelővel" és a csapaton belüli egyeztetés után a feladat egy olyan webáruház elészítése, ahol egyedi formátumú (CAFF) animált képfájlok vásárolhatók (ezeket a továbbiakban kép-nek hívjuk). A HTTP(S)-sen keresztül elérhető BE és a FE alkalmazás elkészítése is feladat. A webáruházban nincs szükség fizetőeszközre, a képek ingyenesen letölthetők. A felhasználónak lehetősége van a feltöltött képek böngészésére, azokból egy előképet lát.

A rendszer alapvető felhasználási szcenáriói az alábbi ábrán láthatók.
* A felhasználó listázhatja a képeket, azokról előképet lát
* A felhasználó tölthet fel képeket
* A felhasználó tölthet le képeket
* A felhasználó fűzhet megjegyzéseket a képekhez
* Az adminisztrátor módosíthat és törölhet adatokat

![Szcenáriók](https://github.com/lapincsmatyas/KeneEgyCsapanev/blob/documentation/img/scenarios.png)


Az alábbi ábrán látható a felhasználóhoz és az adminisztrátorhoz köthető use-case-ek diagramja:

![](https://github.com/lapincsmatyas/KeneEgyCsapanev/blob/documentation/doc/img/use-case.png)

## Biztonsági követelmények és célok
A tanulmányi rendszert felhasználók és adminisztrátorok használják. A rendszer a felhasználók adatait és a feltöltött CAFF képfájlokat kezeli. A felhasználók és adminisztrátorok viselkedése nem kontrolált, a velük történő interakció bizalmi kérdéseket vet fel.

![](https://github.com/lapincsmatyas/KeneEgyCsapanev/blob/documentation/doc/img/environment.png)

A webáruház biztonsági követelményei a CIA+AAA kategóriákra bontva:

**!!TODO!! - Linda**

# Threat Assessment
## Assetek megállapítása
**!!TODO!! - Viki**
## Támadó modell kidolgozása
# Szükséges biztonsági funkcionalitások
# Architektúra tervek
## A rendszer struktúrája
## A rendszer viselkedése
# Tesztelési terv
