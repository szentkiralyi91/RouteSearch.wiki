Welcome to the RouteSearch wiki!

Before everything we make a transit table, that holds the important nodes and the best routes among them. This table is stored in the application.

Then we can calculate desired routes based on the transit table: 1, With a heuristic algorithm we move the start- and end nodes to the closest nodes from the transit table. 2, Then we can use the routes, that were stored previously as the best routes in the transit table.

The application has an option to use the heuristic algorithm for the entire route calculation. Then you can compare these two options, and decide which you want to take.

Tranzit tábla alapú útvonaltervezés: A feladat egy olyan alkalmazás megvalósítása, amely alkalmas legrövidebb autós út keresésére két tetszőleges térképi pont között. Az alkalmazásnak ehhez előzetesen elő kell állítania egy tranzit útvonal táblát, amely tartalmazza a fontos csomópontok közötti egzakt legjobb útvonalakat. Ezt követően minden útvonaltervhez felhasználja a tranzit táblát oly módon, hogy a heurisztikus algoritmussal a megadott kezdő és végpontokat a tranzit tábla legközelebbi pontjához navigálja, majd onnantól az előzetesen eltárolt útvonalat adja vissza. Az alkalmazás ezen felül lehetőséget ad a teljes útvonal heurisztikus keresésére is, és a két eredmény összevetésére.
