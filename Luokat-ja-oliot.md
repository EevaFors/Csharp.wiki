## **Luokat ja oliot**

Luokka ja olio ovat keskeisiä käsitteitä C#-ohjelmointikielessä. Ne luovat perustan koko koodille.

Luokat ovat myöhemmin muodostettavien olioiden malleja, joissa määritellään tulevien olioiden rakenne. Niissä kerrotaan mitä ominaisuuksia ja metodeja kyseisen luokan olioilla on.

Olio on tietyn luokan instanssi (konkreettinen ilmentymä). Kun luot olion luokasta, se varastoi luokan ominaisuudet ja toiminnot, jotka on määritelty kyseisessä luokassa. Olion luominen on prosessi, jossa varataan tila muistista luokan määritelmän mukaisesti. Olioilla voi olla keskenään erilaiset ominaisuudet ja metodit, mutta ne perivät perusominaisuudet ja -toiminnot luokaltaan. Tämä mahdollistaa koodin uudelleenkäytön, kun samanlaista toiminnallisuutta tarvitaan eri konteksteissa. Oliot voivat myös kommunikoida keskenään ja vaihtaa tietoa, mikä edistää ohjelman modulaarisuutta ja joustavuutta.

## **Periytyminen**

Luokka voi periä toiselta luokalta kenttiä, ominaisuuksia ja metodeja. Luokkaa, jonka ominaisuuksia peritään, kutsutaan yliluokaksi ja perivää luokkaa aliluokaksi. Perimisen keskeinen idea on se, että yliluokassa määriteltyjä ominaisuuksia, kenttiä ja metodeja ei tarvitse enää määritellä aliluokassa, vaan riittää että kerrotaan niiden periytyvän yliluokasta.

Yliluokalla ja aliluokalla voi olla saman nimisiä metodeja, jotka toimivat eri tavalla. Tätä kutsutaan metodien ylikirjoittamiseksi. Aliluokan metodi voi syrjäyttää yliluokan metodin silloin, kun yliluokan metodi on määritetty virtuaaliseksi (virtual) ja aliluokassa metodi on määritelty syrjäytettäväksi (override).

Periytytyminen määritellään :-operaattorilla. Määritys tehdään muodossa class Aliluokka : Yliluokka. Jos on tarpeen määritellä konstruktorimetodien periytyminen se tehdään base-määreen avulla.