A backend mockolásához a [JSON Server](https://github.com/typicode/json-server)-t használjuk.

Telepítése: `npm install -g json-server`

Az src/mock/mock_objects.json fáljban találhatóak az objektumok, amiket a szerver visszaküld a kérésekkor.

Pl.:
```
{
  "caff": {
      "id": 1,
      "name": "Beautiful Scenery",
      "preview": "https://picsum.photos/300/200",
      "comments": [
        {
          "id": 1,
          "username": "test.user",
          "comment": "Nagyon szép ez a kép"
        }
    }
}
```

A mock server a `json-server --watch <mock_object.json fájl> --router <routes.json file>` paranccsal indítható. Alapértelmezetten a 3000-es porton. 

A http://localhost:3000/caff végpont hívására a szerver az alábbi objektummal tér vissza, ha mock_object.json tartalma a fenti példa:
```
{
  "id": 1,
  "name": "Beautiful Scenery",
  "preview": "https://picsum.photos/300/200",
  "comments": [
  {
    "id": 1,
    "username": "test.user",
    "comment": "Nagyon szép ez a kép"
  }
}
```

A mockolt BE a Lorem Picsum API-t használja ([https://picsum.photos/](https://picsum.photos/), ami random képpel tér vissza a megadott méretben. A böngés cachelése miatt oldalmegjelenítésenként az összes caff preview azonos.