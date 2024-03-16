C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on ns. oliokieli, jossa ohjelmointi tapahtuu luomalla ja hyödyntämällä erilaisia luokkia. Olio-ohjelmoinnin idea perustuu ajatukseen uudelleen käytettävästä koodista _periytymisen_ kautta. Perehdymme tähän termiin tarkemmin myöhemmässä vaiheessa.

## **Luokat ja oliot**
 
Eeva Forsström edited this page 1 minute ago · [3 revisions](https://github.com/EevaFors/Csharp/wiki/Luokat-ja-oliot/_history)
Luokka ja olio ovat keskeisiä käsitteitä C#-ohjelmointikielessä. Ne luovat perustan koko koodille.

Luokat ovat myöhemmin muodostettavien olioiden malleja, joissa määritellään tulevien olioiden rakenne. Niissä kerrotaan mitä ominaisuuksia ja metodeja kyseisen luokan olioilla on.

Olio on tietyn luokan instanssi (konkreettinen ilmentymä). Kun luot olion luokasta, se varastoi luokan ominaisuudet ja toiminnot, jotka on määritelty kyseisessä luokassa. Olion luominen on prosessi, jossa varataan tila muistista luokan määritelmän mukaisesti. Olioilla voi olla keskenään erilaiset ominaisuudet ja metodit, mutta ne perivät perusominaisuudet ja -toiminnot luokaltaan. Tämä mahdollistaa koodin uudelleenkäytön, kun samanlaista toiminnallisuutta tarvitaan eri konteksteissa. Oliot voivat myös kommunikoida keskenään ja vaihtaa tietoa, mikä edistää ohjelman modulaarisuutta ja joustavuutta.

**Muuttujat** ovat kuin säilytyslaatikoita, joihin voit tallettaa erilaisia tietoja, kuten numeroita, kirjaimia tai muita arvoja. Voit kuvitella muuttujan tavallaan nimettynä laatikkona, jossa voit säilyttää tietoa ja käyttää sitä myöhemmin ohjelmassasi.

Muuttujat voivat pitää sisällään monenlaisia tietoja, kuten kokonaislukuja (esim. 5, -10, 100), liukulukuja (esim. 3.14, 2.718), merkkijonoja (esim. "Hei maailma!") ja paljon muuta. Jokaisella muuttujalla on nimi, jonka avulla voit viitata siihen ja käyttää sen arvoa ohjelmassasi.

**Tietotyypit** määrittelevät millaista tietoa muuttujaan voi tallentaa. Esimerkiksi kokonaislukuja, liukulukuja, merkkijonoja jne.
Tietotyyppejä on kahdenlaisia, yksinkertaisia ja rakenteellisia. 

### **Yksinkertaiset tietotyypit** 
Silloin, kun muuttujaan voidaan sijoittaa kerrallaan vain yksi arvo, puhutaan yksinkertaisista tietotyypeistä. 
C#-ohjelmointikielen tärkeimmät yksinkertaiset tietotyypit ilmenevät seuraavasta taulukosta:

Englanti|Suomi|Käyttötarkoitus
|---|---|---|
**int**|Kokonaisluku 32-bittiä|Numerot ilman desimaali osaa, esim. 5, -1000, +5240
**long**|Kokonaisluku 64-bittiä|Numerot ilman desimaali osaa, esim. 987548965236521456982
**char**|Merkki|Yksittäinen merkki, esim. "k" tai "!"
**string**|Merkkijono|Useammasta merkistä koostuva teksti, esim. "Eevan oma repositorio"
**bool**|Totuusarvo|Boolean algebran totuusarvot. True (tosi) ja false (epätosi)
**decimal**|Desimaaliluku, max 29 numeroa|Esim. 22.563254785266352145658752659
**float**|Liukuluku 32-bittiä|Tarkkuus max. 9 numeroa, esim. 326.58
**double**|Liukuluku 64-bittiä|Tarkkuus max.17 numeroa

### **Rakenteelliset tietotyypit**
Rakenteellisia tietotyyppejä tarvitaan silloin, kun muuttujaan halutaan tallettaa useampi kuin yksi arvo kerrallaan.
C#-ohjelmointikielen rakenteelliset tietotyypit on lueteltu alla:

* **Struct (Rakenne):** 
    - **Mahdollistaa useiden erilaisten arvojen yhdistämisen yhteen kokonaisuuteen:** Struct on tapa yhdistää useita erilaisia arvoja yhdeksi tietotyypiksi. Tämä tarkoittaa sitä, että voit luoda structin, joka sisältää useita erilaisia tietoja tai arvoja, kuten kokonaislukuja, liukulukuja, merkkijonoja jne. Näin voit koota nämä arvot yhteen "kokonaisuuteen" ja käsitellä niitä yhtenä yksikkönä.

    - **Structit ovat arvotyyppejä:** Tämä tarkoittaa sitä, että structit tallennetaan suoraan muistissa ja niiden arvot kopioidaan, kun niitä siirretään muuttujasta toiseen. Arvotyypit sisältävät itse arvon, eivät viittausta siihen. Tämä eroaa viittaustyypeistä, kuten luokista, jotka tallennetaan muistiin viittauksina ja käsitellään viitteinä.

    - **Voivat sisältää erilaisia kenttiä:** Structit voivat sisältää erilaisia kenttiä, joita kutsutaan myös jäseniksi tai ominaisuuksiksi. Nämä kentät voivat olla mitä tahansa C# -ohjelmointikielessä sallittuja tietotyyppejä, kuten kokonaislukuja, liukulukuja, merkkijonoja, muita structeja, jne. Kentät määritellään structin sisällä ja ne kuvaavat sitä, mitä tietoa struct voi sisältää.

* **Tuple (Monikko):** 
    - Mahdollistaa useiden erilaisten arvojen yhdistämisen yhteen kokonaisuuteen. Tuple voi sisältää eri tietotyyppejä ja sitä käytetään yleisesti väliaikaisissa tietorakenteissa.

Array (Taulukko): Taulukko mahdollistaa useiden saman tietotyypin arvojen tallentamisen yhteen kokonaisuuteen. Taulukot voivat olla yksiulotteisia tai moniulotteisia.

Enum (Enumerointi): Enum mahdollistaa nimettyjen vakioarvojen määrittämisen. Sitä käytetään, kun tarvitaan joukkoa nimettyjä arvoja.

Class (Luokka): Luokka mahdollistaa useiden erilaisten tietojen yhdistämisen yhteen kokonaisuuteen. Luokat ovat viittaustyyppejä ja voivat sisältää kenttiä, ominaisuuksia, metodeja ja tapahtumia.

Record (Tietue): Record on uusi C# 9 -version myötä esitelty rakenne, joka tarjoaa helpon tavan määritellä tietorakenteita, jotka pääasiassa sisältävät vain tietoja (dataa) eikä toiminnallisuutta.

Interface (Rajapinta): Rajapinta määrittelee joukon ominaisuuksia ja metodeja, jotka luokat voivat toteuttaa. Ne ovat tärkeitä abstraktien tyyppien ja polymorfismin toteuttamisessa.

Delegate (Delegaatti): Delegaatti on tyyppiturvallinen osoitin metodiin. Se mahdollistaa metodin siirtämisen toiselle metodille, mikä on hyödyllistä tapahtumien käsittelyssä, callback-toiminnoissa ja muissa tilanteissa, joissa tarvitaan dynaamista metodeiden suoritusta.

Pointer (Osoitin): C# sisältää myös mahdollisuuden käsitellä osoittimia, vaikka se on pääasiassa korkean tason kieli. Pointerit mahdollistavat suoran muistin manipuloinnin ja ovat käytössä lähinnä alhaisen tason ohjelmoinnissa tai pinnallisesti ulkoisissa funktioissa.