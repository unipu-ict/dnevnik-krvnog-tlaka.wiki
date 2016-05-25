Znači ukratko smo se upoznali sa Issues-ima zadnjih par dana.
Koristit ćemo ih prilikom testiranja za evidenciju aktualnih bugova na aplikaciji.

###Što je bug?
Bug je sve što ne odgovara skici aplikacije koje se držimo. To može biti krivi naziv labele ili krivi naziv tipke, ali isto tako to može biti i neki problem u funkcionalnosti. Primjerice dohvat prvog zapisa na mjestu gdje bi prema skici trebao biti dinamički dohvaćen zadnji zapis prema skici, pogrešno ažuriranje grafa ili neke druge vrijednosti nakon unosa iste.

###Kako ćemo evidentirati bug?
Kod testiranja, za svaku pronađenu grešku napravit ćemo novi Issue i navesti "bug" pod Labels sa desne strane. Pod naslov pišemo naziv screena na kojem je uočen bug i jedinstveni broj, a pod komentar navodimo što je neispravno. 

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