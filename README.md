# Amerikából jöttem

Az „Amerikából jöttem, mesterségem címere…” gyerekjáték böngészőben. Az alkalmazás választ egy foglalkozást, kiírja az első és az utolsó betűjét (például „sz….cs”), egy pálcikaember pedig elmutogatja, mit csinál. A játékosnak ki kell találnia a foglalkozást.

## Indítás

Nyisd meg az `amerikabol-jottem.html` fájlt egy böngészőben. Telepíteni nem kell semmit, és internetkapcsolat sem szükséges hozzá.

## Játék

- 109 foglalkozás, mindegyik saját, többfázisú jelenettel. Egyik sem ismétlődik, amíg mind sorra nem került.
- Három fokozat: **Nehéz** (csak mutogatás), **Közepes** (kézben tartott eszközökkel), **Könnyű** (díszlettel is). Minden feladvány nehéz fokozaton indul.
- A tippnél a kis- és nagybetű, az ékezet, a szóköz és a kötőjel nem számít.

## Új foglalkozás hozzáadása

A jelenetek a HTML fájl szkriptjében vannak. Új jelenetet az `F(név, x, jelenet, háttér, kellék, opciók)` függvénnyel lehet felvenni. A jelenet kulcspózok sorozata, a köztes mozgást a program számolja ki. A kétjegyű betűket (sz, cs, gy stb.) a játék magától kezeli.
