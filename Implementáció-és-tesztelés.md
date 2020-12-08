[Fejlesztői dokumentáció](https://github.com/lapincsmatyas/KeneEgyCsapatnev/wiki/Fejleszt%C5%91i-dokument%C3%A1ci%C3%B3)
# Feladatkiírás
A harmadik fázis a végleges projektleadás. Ekkorra a rendszer egészének működőképesnek kell lennie (gitben), és az ehhez tartozó dokumentumoknak is el kell készülniük (wikiben). A projektet a félév végén be kell mutatni működés közben. A leadás előtt várunk egy felosztást (százalékban), hogy melyik csapattag mennyit dolgozott a projekten, ami alapján a végső pontszámból részesülni fog.

# Implementáció
Ebben a fázisban a feladat a webshop megvalósítása volt, melyhez egyrészt a szükségses backend, illetve frontend felületet kellett lefejleszteni, valamint a már korábban megírt parsert integrálni ebbe a rendszerbe.
## Backend
A backendet Java Spring használatával valósítottuk meg, felhasználva a Spring Security adta lehetőségeket a bizonsági célok eléréséhez.

Mivel a tervezési fázis alatt különböző felhasználói role-okanak eltérő use-case-eket adtunk meg, így token alapú authentikáció mellett döntöttünk a felhasználók bejelentezési állapotának nyilvántartásához.

Ezt követően a különböző use-case-ekhez tartozó hozzáférési end-pointok meghatározása következett, mely egy swagger fájlban lett definiálva. Négy, funkcionálisan jól elkülöníthető end-point lett meghatározva, ezek alá kerültek be az adott kategóriákhoz tartozó esetek:
  * auth
  * user
  * admin
  * caff

Az authorizáció során a tokenből kinyert role alapján kerül eldöntésre, hogy az adott felhasználónak van-e hatásköre a kért funkcióhoz.

A rendszer működéséhez szükséges adatok egy MySQL adatbázisban tárolódnak, ide biztonsági okokból az érzékeny adatok kódolva kerülnek.

A backend futtatásához szükséges részletes útmutató [itt](https://github.com/lapincsmatyas/KeneEgyCsapatnev/wiki/Backend-build-%C3%A9s-setup) található.
## Frontend
A frontend webes felületen, Angular felhasználásával került megvalósításra. A legfontosabb cél itt egy intuitív felület létrehozása volt, mely könnyen navigálható és a felhasználók számára az összes szükséges információt megjeleníti.

Mivel a backend és a frontend fejlesztése párhuzamosan történt, ezért kezdetben egy mockolt backend segítségével alakítottuk a frontendet, hogy aztán fokokzatosan térjünk át a tényleges backend használatára, ahogyan a funkciók sorban implementálásra kerültek.

A frontendhez szükséges Angular keretrendszer felállításához tartozó részletes útmutató [itt](https://github.com/lapincsmatyas/KeneEgyCsapatnev/wiki/Frontend-build-%C3%A9s-setup) található.
# Tesztelés
A tervezési fázisban leírtak szerint a funkcionális követelmányeknek való megfelelést unit-tesztekkel ellenőriztük. A backendhez tartozó JUnit tesztek a [caff-backend/src/test](https://github.com/lapincsmatyas/KeneEgyCsapatnev/tree/main/caff-backend/src/test/java/com/example/caffbackend) mappa alatt találhatók.