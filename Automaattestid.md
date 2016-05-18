Testimiseks kasutasin Selenium IDE for Firefox. NB! Parim tulemus tuleb kiirusega "Slow."

Testitud:

* Sisselogimine (kasutajatunnus=parool=test12345)
* Navigeerimine
* chati kirjutamine
* painteri ruumi kasutamine
* Väljalogimine
* Vale parooli/kasutajatunnusega sisselogimine
* Olemasoleva kasutajatunnusega registreerimine

Peamine testide suit on nimega [mainTestSuit](https://github.com/AntonMatskevich/paintnguess/blob/master/test/automatonTests/mainTestSuit), duh.

[Kõik automaattestid](https://github.com/AntonMatskevich/paintnguess/tree/master/test/automatonTests)

[Report](https://github.com/AntonMatskevich/paintnguess/blob/master/test/automatonTests/mainTestSuitReport) genereeritud samuti Firefoxi pluginniga.

mainTestSuit võib käivitada korduvalt.
Need testid, mis nõuavad sisselogitud olekud annavad "fail" kui on välja logitud.
Näiteks: Kui läbiti mainTestSuit ning proovitakse eraldi chati kirjutamist testida, 
siis annab tulemuseks "fail."