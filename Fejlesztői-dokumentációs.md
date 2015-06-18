# Fejlesztői dokumentáció

## Architektúra

A projektben funkcionalitás szerint az osztályok az alábbi package-ekben helyezkednek el: 

##### 1) geotools 

A fő műveletek a [Geotools API](http://www.geotools.org/) segítségével vannak megvalósítva. Az általa nyújtott osztályok testreszabásával készült saját egységek itt helyezkednek el.

##### 2) utilities

A Geotools által biztosított lehetőségeken kívül szükség van még matematikai / geometriai számításokra, összehasonlításokra. Ezen funkciók megvalósítása a utilities package feladata.

##### 3) main
Itt található a fő osztály. Az innen történik a shape fájlok beolvasása és a többi package-en keresztüli függvényhívásokkal a program futtatása.


## Az algoritmus
Többféle algoritmust megvizsgálva és kipróbálva a mostani megvalósítás mellett döntöttünk. Előnye a vizsgáltakkal szemben, hogy gyorsabb futási időt produkál (bár így is lényegesen lassú a shape fájlban szereplő több tízezer, olykor több százezer út helyzete miatt), viszont adott részeknél néha pontatlanabb.

Az algoritmus működése a következő:
Megjegyzés: A megvalósításban az futási idő lényeges csökkentése érdekében "útként" csak a főutakat vizsgáljuk (így is 11000+ db útról beszélünk az egész ország területén)


A kiinduló településből veszünk minden lehetséges kivezető utat. Majd meghatározzuk az összes kivezető úthoz az összes kapcsolódó utat, és ezeknek a távolságát (légvonalban) a céltelepüléstől. A kapcsolódó utak közül azon haladunk tovább, amelyiknek a legkisebb ez a légvonalban mért távolsága. Ezt a lépést ismételve egyszer így biztosan eljutunk a célcsúcshoz.

## Nehézségek
A fejlesztésben a nehézséget a shape fájlok (részben) rendezetlen és nem megfelelően kitöltött adatai adták. Az utakat nem lehetett egyértelműen beazonosítani, csak a hozzájuk tartozó alakzat (szakaszsorozat - WKT MULTILINESTRING) alapján. Az adatszerkezetben a többi adat (referencia, kommentek) valahol ki volt töltve, valahol nem...
Ezen kívül hiányzott adatstruktúra szinten a shape állományban egyértelmű megfeleltetés a települések és az utak között. 

## Tesztelés
A feladatban kikötött tesztelés (unit teszt) végrehajtása JUnit segítségével történt. Amit itt értelme egységteszt alá vetni, azok a számítást végző függvények. A hozzájuk írt JUnit tesztek segítségével megbizonyosodhatunk, hogy az shape fájlokból WKT formátumban beolvasott geometriai alakzatok összehasonlítása megfelelően történik az utilities package által biztosított függvényekkel. 
