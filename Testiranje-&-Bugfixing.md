Znači ukratko smo se upoznali sa Issues-ima zadnjih par dana.<br/>
Koristit ćemo ih prilikom testiranja za evidenciju aktualnih bugova na aplikaciji.

<img src="http://mitosystems.com/wp-content/uploads/2014/11/bigstock-Code-bug-13044284-300x225.jpg">

###Što je bug?
Bug je sve što ne odgovara skici aplikacije koje se držimo. To može biti krivi naziv labele ili krivi naziv tipke, ali isto tako to može biti i neki problem u funkcionalnosti. Primjerice dohvat prvog zapisa na mjestu gdje bi prema skici trebao biti dinamički dohvaćen zadnji zapis prema skici, pogrešno ažuriranje grafa ili neke druge vrijednosti nakon unosa iste.

###Kako ćemo evidentirati bug?
Kod testiranja, za svaku pronađenu grešku napravit ćemo novi Issue i navesti "bug" pod Labels sa desne strane. Pod naslov pišemo <u>naziv screena</u> na kojem je uočen bug i <u>jedinstveni broj</u>, a pod <u>komentar</u> navodimo što je neispravno. 

###Primjer
Zasad imamo četiri glavna screena (Prikaz, Povijest, Unos, Dijagnoza) pa bi to izgledalo ovako:

* _Prikaz-1_<br/>
Pogrešan naziv tipke.<br/>
Dodati button "Unos" u LinearLayout ispod labele "Naslov"

* _Povijest-3_<br/>
Podaci nisu smješteni u ListFragment

* _Dijagnoza-69_<br/>
Graf ide van granica screena.<br/>
Dodati nazive varijabli u legendu.

###Bugfixing

Nakon što se napravi popis bugova, team leader pregleda popis zajedno sa testerom i nakon toga dodijeli bug programeru preko Issues - Assignee. Kad programer riješi bug, napiše to u komentar, i zatim tester (ili team leader) pregledaju dali je to stvarno riješeno u posljednjoj verziji programa nakon čega se slučaj zatvara preko Issues - Close Issue