C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on ns. oliokieli, jossa ohjelmointi tapahtuu luomalla ja hyödyntämällä erilaisia luokkia. Olio-ohjelmoinnin idea perustuu ajatukseen uudelleen käytettävästä koodista _periytymisen_ kautta. Perehdymme tähän termiin tarkemmin myöhemmässä vaiheessa.

## LUOKAT JA OLIOT
Luokka ja olio ovat keskeisiä käsitteitä C#-ohjelmointikielessä. Ne luovat perustan koko koodille. 

**Luokat** ovat myöhemmin muodostettavien olioiden malleja, joissa määritellään tulevien olioiden rakenne. 
Niissä kerrotaan mitä ominaisuuksia ja metodeja kyseisen luokan olioilla on.

**Olio** on tietyn luokan instanssi (konkreettinen ilmentymä). 
Kun luot olion luokasta, se varastoi luokan ominaisuudet ja toiminnot, jotka on määritelty kyseisessä luokassa.
Olion luominen on prosessi, jossa varataan tila muistista luokan määritelmän mukaisesti. Olioilla voi olla keskenään erilaiset ominaisuudet ja metodit, mutta ne perivät perusominaisuudet ja -toiminnot luokaltaan. Tämä mahdollistaa koodin uudelleenkäytön, kun samanlaista toiminnallisuutta tarvitaan eri konteksteissa. Oliot voivat myös kommunikoida keskenään ja vaihtaa tietoa, mikä edistää ohjelman modulaarisuutta ja joustavuutta.

## MUUTTUJAT JA TIETOTYYPIT