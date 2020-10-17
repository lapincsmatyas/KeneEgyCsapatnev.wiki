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
A webáruházat felhasználók és adminisztrátorok használják. A rendszer a felhasználók adatait és a feltöltött CAFF képfájlokat kezeli. A felhasználók és adminisztrátorok viselkedése nem kontrollált, a velük történő interakció bizalmi kérdéseket vet fel.

![](https://github.com/lapincsmatyas/KeneEgyCsapanev/blob/documentation/doc/img/environment.png)

A webáruház biztonsági követelményei a CIA+AAA kategóriákra bontva:

* Bizalmasság (confidentiality)
  * A felhasználók személyes adatait csak ők maguk, valamint az adiminsztrátorok láthatják. Utóbbiak számára azért kell hozzáférhetőnek lennie a személyes adatoknak, mivel hibakezelés során ezek módosítására szükség lehet.
  * A felhasználók korábbi leadott rendeléseit csak ők maguk, illetve az adminisztrátorok láthatják. Az adminisztrátorok számára hibakezelési okok miatt kell ennek megismerhetőnek lennie.
  * Az adminisztrátorok minden felhasználó személyes adatait, rendelési előzményeit, illetve minden képet és a hozzá tartozó adatokat megismerhetnek.

* Integritás (integrity)
  * A felhasználók csak a személyes adataikat módosíthatják.
  * A felhasználók csak saját maguk számára tehetnek be egy képet a kosárba.
  * A felhasználók tölthetnek fel új képeket.
  * A felhasználók megjegyzéseket fűzhetnek hozzá bármely képhez.
  * A felhasználók bármely képet letölthetik.
  * A felhasználók az összes kép között kereshetnek.
  * Az adminisztrátorok módosíthatnak és törölhetnek képeket.
  * Az adminisztrátorok módosíthatják a felhasználók személyes adatait.

* Elérhetőség (availability)
  * A felhasználók bármikor tölthetnek fel, tölthetnek le, kereshetnek képeket, illetve fűzhetnek megjegyzést képekhez.
  * Az adminisztrátorok bármikor módosíthatnak és törölhetnek képeket.
  * Az adminisztrátorok bármikor módosíthatnak felhasználói személyes adatokat.

* Autentikáció (authentication)
  * A webáruház funkcióit a felhasználók és az adminisztrátorok bejelentkezés után használhatják.
  * A felhasználók regisztrálhatnak a rendszerbe.

* Autorizáció (authorization)
  * A képek törlése és módosítása, valamint a felhasználói személyes adatok módosítása szerepkörhöz kötött tevékenység.

* Auditálás (auditing)
  * A felhasználók tevékenységét naplózni kell.
  * Az adminisztrátorok tevékenységét naplózni kell.

# Threat Assessment
## Assetek megállapítása

Háromféle asset fajtát különböztetünk meg:
* fizikai (pl. hardver elemek)
* emberi (pl. felhasználók)
* logikai (pl. adatok tárolása és műveleteik)

### Fizikai assetek
A rendszer üzemeltetéséhez elengedhetetlen eszközök tartoznak ide. Ezek a fizikai gépek, amelyeken a szoftvereket futtatjuk, valamint a szerverek és a hálózati elérést biztosító eszközök, amelyeken keresztül elérhetik a felhasználók a rendszert.

### Emberi assetek
Esetünkben a felhasználók, valamint az adminisztrátorok alkotják ezt a csoportot, hiszen ők azok a személyek, akik majd használni fogják a kész terméket.

### Logikai assetek
A felhasználók az alkalmazásunkat böngésző segítségével fogják tudni használni. Mivel a funkciók elérése regisztrációhoz és bejelentkezéshez kötött, ezért szükségünk lesz egy autentikációt megvalósító komponensre, amely a regisztrált felhasználók adatait tudva képes eldönteni, hogy ki használhatja az alkalmazást. Ehhez el kell érnie a komponensnek az adatbázist, amelyben a felhasználói adatokat tároljuk. 
Mivel bizonyos funkciókat csak az adminisztrátor érhet el, ezért szükségünk lesz egy hozzáférés-védelmet megvalósító komponensre, aki tisztában van vele, hogy melyik bejelentkezett személynek milyen jogosultságai vannak. Ennek a komponensnek szüksége van az aktuális időre a kérések engedélyezéséhez vagy tiltásához. 
A feltöltött CAFF-okat és a menedzselésüket két külön komponens fogja kezelni (webszerver és CAFF-kezelő), melyek feladatai, hogy menedzselje a lehetséges műveleteket, pl létrehozás/törlés/módosítás.
 
![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/img/thread%20diag.jpg)

## Támadó modell és a szükséges biztonsági funkcionalitások

A STRIDE alapján az alábbi fontosabb támadási lehetőségek léphetnek fel. Az egyes lehetőségek mellett a hozzájuk kapcsolódó biztonsági funkcionalitás is megtalálható.

* Megszemélyesítés (Spoofing)
  * Egy felhasználó adminisztrátornak tetteti magát, így módosíthatja és megtekintheti más felhasználók személyes adatait
  * Bizt. funk.: az adott tevékenységeket csak a megfelelő szerepkörbe tartozó felhasználók hajthatják végre. Ehhez szerep alapú autorizációs megoldás kell.
* Hamisítás (Tampering)
  * A támadó módosíthatja a komponensek közötti kéréseket, a komponensek viselkedését, a szerepköröket, az adatbázisban lévő fájlokat, de a hálózaton érkező fájlokat is.
  * Bizt. funk.: A tárolt adatok és a mozgásban lévő adatok védelmére a használt technológiának megfelelő védelmi mechanizmusok használata.
* Tevékenységek letagadása (Repudiation)
  * A felhasználók letagadhatják, hogy ők letöltöttek egy képet, vagy az adminisztrátor letagadhatja, hogy ő módosított egy személyes adatot.
  * Bizt. funk.: Az adminok és felhasználók tevékenységének monitorozása, logolása.
* Információszivárgás:
  * A támadó célja lehet a rendszerben tárolt személyes adatok, vagy egyéb információk (jelszavak, képek) szivárogtatása.
  * Bizt. funk.: Az érzékeny adatokat titkosítanunk kell.
* Szolgáltatás-megtagadás
  * A támadó célja lehet, hogy megadott idősávban a szolgáltatás ne legyen elérhető.
  * Bizt. funk.: A rendszert fel kell készíteni arra, hogy az ilyen jellegű támadásokat észrevegye.
* Jogosultsági szint emelése
  * A támadó célja lehet, hogy egyes felhasználók jogosultsági szintjét az adminisztrátori szintre emelje
  * Bizt. funk.: Megfelelő autorizációs folyamatra van szükség.

# Architektúra tervek
## A rendszer struktúrája
A rendszer komponensdiagramja itt látható:

![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/component.png)

A rendszer 7 interfészt nyújt:
* Fiók létrehozása
  * a felhasználó ezen az interfészen keresztül regisztrálhat a webáruházba
* Bejelentkezés
  * a felhasználó ezen az interfészen keresztül jelentkezhet be a webáruházba
* Adatmódosítás
  * a felhasználó ezen az interfészen keresztül módosíthatja az adatait (sima felhasználók csak a sajátjukat, adminok mindenkiét)
* Adatlekérdezés
  * a felhasználó ezen az interfészen keresztül kérheti le a felhasználókhoz kapcsolódó adatokat
* CAFF feltöltés
  * a felhasználó ezen az interfészen keresztül tölthet fel CAFF fájlokat
* CAFF letöltés
  * a felhasználó ezen az interfészen keresztül tölthet le CAFF fájlokat
* CAFF listázás
  * a felhasználó ezen az interfészen keresztül kérheti le a rendszerben található CAFF fájlok adatait

A rendszer szempontjából a két adatbázis (Felhasználói és CAFF) kritikus. A jelszó titkosítandó és a szerepkörökhöz hasonlóan csak a megfelelő egyének változtathatják meg. Ugyanez igaz a CAFF fájlok tartalmára is. A személyes adatok pedig magas érzékenységű adatok. Ezek a szabályok az adatokhoz kapcsolódó interfészekre is vonatkoznak.

## A rendszer viselkedése
A rendszer viselkedését bemutató szekvenciadiagrammok a következők:
### Kép letöltése:
![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/seq_image_download.png)

### Kép feltöltése:
![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/seq_image_upload.png)

### Képek böngészése:
![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/seq_browse.png)

### Megjegyzés hozzáadása:
![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/seq_add_comment.png)

### Bejelentkezés:
![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/seq_login.png)

### Regisztráció:
![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/seq_reg.png)

### Adatok módosítása:

Adminisztrátor:

![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/seq_change_admin_data.png)

Felhasználó:

![](https://github.com/lapincsmatyas/KeneEgyCsapatnev/blob/documentation/doc/img/seq_change_user_data.png)

# Tesztelési terv
A funkcionális követelményeknek való megfelelést unit tesztekkel (Java: JUnit, Typescript: Jasmine), a biztonsági követelményeknek való megfelelést pedig az alábbiak szerint tervezzük ellenőrizni:
* natív komponens: afl és Valgrind alkalmazásával
* szerver oldal (Java Spring): SpotBugs és Spring Security használatával
* kliens oldal (Angular - Typescript): Angular fejlesztői által publikált best practice-ek alkalmazásával, statikus kódelemzéshez ESLint használatával.

Mind a szerver, mind pedig a kliens oldalt IntelliJ IDEA környezetben fejlesztjük, ennek a beépített biztonsági funkcióit felhasználva (pl.: SpotBugs plugin).