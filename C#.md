# C#
C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on ns. oliokieli, jossa ohjelmointi tapahtuu luomalla ja hyödyntämällä erilaisia luokkia. Olio-ohjelmoinnin idea perustuu ajatukseen uudelleen käytettävästä koodista _periytymisen_ kautta. Perehdymme tähän tarkemmin myöhemmässä vaiheessa.

## Luokat ja oliot
Luokka ja olio ovat keskeisiä käsitteitä C#-ohjelmointikielessä. Ne luovat perustan koko koodille. 

_**Luokka**_ toimii olion mallina, jossa määritellään luokasta muodostettavien olioiden rakenne: se kertoo, mitä ominaisuuksia ja metodeja kyseisen luokan olioilla on.

_**Olio**_ on tietyn luokan instanssi (konkreettinen ilmentymä). 
Kun luot olion luokasta, se varastoi luokan ominaisuudet ja toiminnot, jotka on määritelty kyseisessä luokassa.
Olion luominen on prosessi, jossa varataan tila muistista luokan määritelmän mukaisesti.
Yksi luokan instanssi voi olla useita olioita, joilla kaikilla on sama luokkarakenne, mutta erilaiset ominaisuudet ja tilat.