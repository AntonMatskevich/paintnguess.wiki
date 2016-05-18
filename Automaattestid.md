Testimiseks kasutasin Selenium IDE for Firefox

Testitud:

* Sisselogimine (kasutajatunnus=parool=test12345)
* Navigeerimine
* chati kirjutamine
* painteri ruumi kasutamine
* Väljalogimine
* Vale parooli/kasutajatunnusega sisselogimine
* Olemasoleva kasutajatunnusega sisselogimine

Peamine testide suit on nimega mainTestSuit. Seda võib käivitada korduvalt.
Need testid, mis nõuavad sisselogitud olekud annavad "fail" kui on välja logitud.
Näiteks: Kui läbiti mainTestSuit ning proovitakse eraldi chati kirjutamist testida, 
siis annab tulemuseks "fail."