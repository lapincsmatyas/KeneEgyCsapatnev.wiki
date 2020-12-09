# Feladatkiírás
A harmadik fázis a végleges projektleadás. Ekkorra a rendszer egészének működőképesnek kell lennie (gitben), és az ehhez tartozó dokumentumoknak is el kell készülniük (wikiben). A projektet a félév végén be kell mutatni működés közben. A leadás előtt várunk egy felosztást (százalékban), hogy melyik csapattag mennyit dolgozott a projekten, ami alapján a végső pontszámból részesülni fog.

# Implementáció
Ebben a fázisban a feladat a webshop megvalósítása volt, melyhez egyrészt a szükségses backend, illetve frontend felületet kellett lefejleszteni, valamint a már korábban megírt parsert integrálni ebbe a rendszerbe.
## Backend
A backendet Java Spring használatával valósítottuk meg, felhasználva a Spring Security adta lehetőségeket a bizonsági célok eléréséhez.

Mivel a tervezési fázis alatt különböző felhasználói role-okanak eltérő use-case-eket adtunk meg, így token alapú authentikáció mellett döntöttünk a felhasználók bejelentezési állapotának nyilvántartásához. A megvalóstásához JWT token mellett döntöttünk, melyet helyes bejelentkezési adatok esetén generálunk és küldünk vissza, belerakva a felhasználó ID-jét, felhasználónevét, e-mailjét és a felhasználóhoz tartozó role-okat.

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

Biztonsági szempontból lényeges elem volt az authorizáció helyes megvalósítása, melynek értelmében a felhasználó által elérni kívánt oldalak hozzáférhetősége a JWT tokenből kapott felhasználói role ellenőrzéséhez lett kötve. A tisztább felület érdekében, amennyiben a felhasználónak nincs joga elérni egy oldalt, úgy az adott oldalhoz tartozó navigációs link nem is kerül megjelenítésre a felületen, amennyiben pedig url alapján mégis megpróbálná elérni azt, úgy az oldal átirányításra kerül a nyitóoldalra.

A frontendhez szükséges Angular keretrendszer felállításához tartozó részletes útmutató [itt](https://github.com/lapincsmatyas/KeneEgyCsapatnev/wiki/Frontend-build-%C3%A9s-setup) található.
# Tesztelés
A tervezési fázisban leírtak szerint a funkcionális követelmányeknek való megfelelést unit-tesztekkel ellenőriztük. A backendhez tartozó JUnit tesztek a [caff-backend/src/test](https://github.com/lapincsmatyas/KeneEgyCsapatnev/tree/main/caff-backend/src/test/java/com/example/caffbackend) mappa alatt találhatók.
# Tanulság
Habár a feladat első fázisában úgy éreztük, hogy kellőképpen átlátjuk, mivel fog járni a teljes megvalósítás, a valóságban több, különböző problémával is szembesülnünk kellett. 

Bár tervezésnél igyekeztünk a lényeges, biztonsági szempontból kiemelten fontos elemeket is részletesen taglalni, ahhoz, hogy egyáltalán eljussunk ezekhez, fel kellett építeni a teljes vázat, amit ezek az elemek használnak. Ez a vártnál több időt igényelt, mert ugyan tisztában voltunk vele, hogy azokkal a technológiákkal kell dolgoznunk, amelyeket előre meghatároztunk, későn jöttünk rá, hogy a kellő gyakorlat hiánya miatt az alapvető funkciók megvalósítása a vártnál több időt fog igénybe venni.

További nehézséget okozott, hogy a rendszer bizonyos részei egymásra épültek, ezáltal sokszor megnehezítve a csapattagok párhuzamos munkáját. Igyekeztünk ezt kellő kommunikációval megoldani, de az időtervet így is felborította az egymás munkájára várás illetve a szükséges mockok felállítása.

Összességében hasznos tapasztalatot szereztünk arról, hogy milyen gyakorlati nehézségek merülnek fel egy ilyen jellegű projektnél, továbbá, hogy hiába tudtuk, hogy mire kellene fektetni a hangsúlyt, a rossz időbeosztásunk miatt erre kevesebb lehetőségünk jutott, mint szerettük volna.