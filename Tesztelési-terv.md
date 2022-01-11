<h1 align="center">Tesztelési terv</h1>
<div>
A modell funkcionalitása egységtesztek segítségével lett ellenőrizve a LoginControllerTest és a UserSessionTest osztályban.
A program 2 lényeges részből épül fel, a UI és az Adatbázisból és ezek lettek tesztelve az alábbi módszerekkel: 
</div>
<h3>LoginControllerTest:</h3>
<div>
   <ul>
     <li>Létre jön-e adatbázis kapcsolat</li>
     <li>Előre meghatározott értékekkel megvizsgáljuk, hogy ezek megtalálhatóak-e a adatbázisban</li>
   </ul>
</div>
<h3>UserSessionTest:</h3>
<div>
   <ul>
     <li>Megvizsgáljuk, mielőtt létrehozzuk a UserSessiont, hogy a konstruktor hívása előtt léteznek-e</li>
     <li>Megvizsgáljuk, miután létrehozzuk a UserSessiont, hogy a konstruktor hívása után léteznek-e</li>
     <li>Megvizsgáljuk, hogy a UserSession-ből kinyert employe nevek megeggyeznek-e az előre megírt teszt értékekkel</li>
     <li>Megvizsgáljuk a UserSession elkezdése előtt/közben/után, hogy a GetLoggedIn függvény megfelelő értékeket ad-e be</li>
   </ul>
</div>