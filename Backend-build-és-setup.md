A backend Eclipse fejlesztőkörnyezetben lévő futtatásához szükséges telepíteni először a Spring Tools plugint, melyet az Eclipse Marketplace-en keresztül érünk el. IntelliJ használatával pedig az alábbi kóddal tudjuk majd futtatni: mvn spring-boot:run.

[Plugin telepítése](https://www.eclipse.org/community/eclipse_newsletter/2018/february/springboot.php)

Ezután amikor megnyitjuk és betöltjük a backend mappáját már fogja tudni kezelni a Maven projektet, viszont a futtatáshoz először elő kell készíteni a MySql adatbázist.

[Adatbázis beállítása](https://github.com/lapincsmatyas/KeneEgyCsapatnev/wiki/Adatb%C3%A1zis-be%C3%A1ll%C3%ADt%C3%A1sa)

Ha kész az adatbázis, akkor már tudjuk futtatni a kódot Spring boot vagy Java application-ként.