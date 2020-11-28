A projekt adatainak tárolásához MySQL adatbázist használunk, melynek használatához telepíteni kell a MySQL Workbench-et és kibontani MySQL Community Server zip fájlt, melyek letöltése az alábbi linken lehetséges:

[MySQL letöltések](https://dev.mysql.com/downloads/)

A Workbench telepítése után be kell állítani a Servert, amihez az alábbi tutorial nyújt segítséget, viszont a felhasználónév és a jelszó a kódban megadottak alapján szerepeljen. A szükséges paramétereket az src/java/resources mappán belül található application.properties fájlban találjuk, amely alapján:
* felhasználónév: root
* jelszó: 123

[MySQL Server telepítése](https://www.youtube.com/watch?v=zyW83fDBt5A&t)

Ha sikeresen fut a szerver a gépünkön és tudott rá csatalkozni a MySQL, akkor ezután be kell állítani még hostname-et és a port számát a megfelelő értékekre.
* hostname: localhost
* port: 3306

Majd a felületet megnyitva létre kell hozni a caff_backend adatbázist:
* CREATE DATABASE caff_backend;

És hozzáadni a user és az admin felhasználótípust:
* INSERT INTO roles(role) VALUES('ROLE_USER');
* INSERT INTO roles(role) VALUES('ROLE_ADMIN');

Ezután már használható az adatbázis és ezen beállításokkal már megfelelő összeköttetés lesz a kóddal.




