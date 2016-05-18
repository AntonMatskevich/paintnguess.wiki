Testisin Apache JMeteriga.

20 virtuaalset kasutajat, 10s päringute vahel, tsüklis 10 korda. 

Testitud lehed:

* homepage
* login page
* room page
* aboutUs page 

Tabel ja graafik illustratsiooniks.

![](https://github.com/AntonMatskevich/paintnguess/blob/master/test/stressTests/table.png)

![](https://github.com/AntonMatskevich/paintnguess/blob/master/test/stressTests/graph.png)

On näha, et Room lehekülje laadimisega läheb kõige kauem, kuna sinna minnes teostatakse
autentimise kontroll. Ning juhul, kui see puudub suunatakse login leheküljele.

Samuti võib märkida, et homepage ja logini leheküljede maksimum ooteajad on kõige suuremad,
kuna nendel lehtedel laetakse rohkem elemente.

[Testimistulemused](https://github.com/AntonMatskevich/paintnguess/tree/master/test/stressTests)
