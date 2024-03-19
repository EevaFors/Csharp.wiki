C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on ns. oliokieli, jossa ohjelmointi tapahtuu luomalla ja hyödyntämällä erilaisia luokkia. Olio-ohjelmoinnin idea perustuu ajatukseen uudelleen käytettävästä koodista _periytymisen_ kautta. Perehdymme tähän termiin tarkemmin myöhemmässä vaiheessa.

## **Luokat ja oliot**
 
Luokka ja olio ovat keskeisiä käsitteitä C#-ohjelmointikielessä. Ne luovat perustan koko koodille.

Luokat ovat myöhemmin muodostettavien olioiden malleja, joissa määritellään tulevien olioiden rakenne. Niissä kerrotaan mitä ominaisuuksia ja metodeja kyseisen luokan olioilla on.

Olio on tietyn luokan instanssi (konkreettinen ilmentymä). Kun luot olion luokasta, se varastoi luokan ominaisuudet ja toiminnot, jotka on määritelty kyseisessä luokassa. Olion luominen on prosessi, jossa varataan tila muistista luokan määritelmän mukaisesti. Olioilla voi olla keskenään erilaiset ominaisuudet ja metodit, mutta ne perivät perusominaisuudet ja -toiminnot luokaltaan. Tämä mahdollistaa koodin uudelleenkäytön, kun samanlaista toiminnallisuutta tarvitaan eri konteksteissa. Oliot voivat myös kommunikoida keskenään ja vaihtaa tietoa, mikä edistää ohjelman modulaarisuutta ja joustavuutta.

## **Periytyminen**
Luokka voi periä toiselta luokalta kenttiä, ominaisuuksia ja metodeja. Luokkaa, jonka ominaisuuksia peritään, kutsutaan yliluokaksi ja perivää luokkaa aliluokaksi. Perimisen keskeinen idea on se, että yliluokassa määriteltyjä ominaisuuksia, kenttiä ja metodeja ei tarvitse enää määritellä aliluokassa, vaan riittää että kerrotaan niiden periytyvän yliluokasta.

Yliluokalla ja aliluokalla voi olla saman nimisiä metodeja, jotka toimivat eri tavalla. Tätä kutsutaan metodien ylikirjoittamiseksi. Aliluokan metodi voi syrjäyttää yliluokan metodin silloin, kun yliluokan metodi on määritetty virtuaaliseksi (virtual) ja aliluokassa metodi on määritelty syrjäytettäväksi (override).

Periytytyminen määritellään **:**-operaattorilla. Määritys tehdään muodossa **class Aliluokka : Yliluokka**. Jos on tarpeen määritellä konstruktorimetodien periytyminen se tehdään **base**-määreen avulla.

## **Muuttujat ja tietotyypit**

**Muuttujat** ovat kuin säilytyslaatikoita, joihin voit tallettaa erilaisia tietoja, kuten numeroita, kirjaimia tai muita arvoja. Voit kuvitella muuttujan tavallaan nimettynä laatikkona, jossa voit säilyttää tietoa ja käyttää sitä myöhemmin ohjelmassasi.

Muuttujat voivat pitää sisällään monenlaisia tietoja, kuten kokonaislukuja (esim. 5, -10, 100), liukulukuja (esim. 3.14, 2.718), merkkijonoja (esim. "Hei maailma!") ja paljon muuta. Jokaisella muuttujalla on nimi, jonka avulla voit viitata siihen ja käyttää sen arvoa ohjelmassasi.

Kääntäjää käyttävissä kielissä kuten C#:ssa, muuttujan tietotyyppi on erikseen määriteltävä eikä muuttujalle välttämättä heti anneta arvoa. C#-kielessä muuttuja voidaan ensin esitellä (declare variable) ja antaa sille arvo (assign value) vasta myöhemmin.

Muuttujaa voidaan käyttää sen näkyvyysalueella (scope). Näkyvyyttä säädellään pääasiassa ohjelman lohkorakenteen perusteella (variable scope) sekä erilaisten saantimääreiden (access modifier) avulla. Lisäksi käytettävissä ovat nimiavaruudet (namespace) joiden avulla muuttujia voidaan suojata tahattomalta ylikirjoittamiselta.

Usein halutaan erikseen vaikuttaa muuttujien näkyvyyteen saantimääreiden (access modifier) avulla. Niitä voidaan käyttää sekä muuttujien että metodien kanssa. Seuraavassa taulukossa ovat tärkeimmät saantimääreet:

|Määre|Muuttujan käyttöalue|
|---|---|
public|Muuttujaa voidaan käyttää kaikkialla|
private|Muuttujaa voidaan käyttää vain saman luokan sisällä|
protected|Muuttuja on käytettävissä vain luokan tai luokan perillisen sisällä|
internal|Muuttuja on käytettävissä saman assemblyn (.exe) sisällä|


***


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
    - Tapa yhdistää useita erilaisia arvoja yhdeksi tietotyypiksi. Structit voivat sisältää erilaisia kenttiä, joita kutsutaan myös jäseniksi tai ominaisuuksiksi. Nämä kentät voivat olla mitä tahansa C# -ohjelmointikielessä sallittuja tietotyyppejä, kuten kokonaislukuja, liukulukuja, merkkijonoja, muita structeja, jne. Kentät määritellään structin sisällä ja ne kuvaavat sitä, mitä tietoa struct voi sisältää.

    - Structit ovat arvotyyppejä. Tämä tarkoittaa sitä, että structit tallennetaan suoraan muistissa ja niiden arvot kopioidaan, kun niitä siirretään muuttujasta toiseen. Arvotyypit sisältävät itse arvon, eivät viittausta siihen. Tämä eroaa viittaustyypeistä, kuten luokista, jotka tallennetaan muistiin viittauksina ja käsitellään viitteinä.


* **Tuple (Monikko):** 
    - Mahdollistaa useiden erilaisten arvojen yhdistämisen yhteen kokonaisuuteen. Tuple voi sisältää eri tietotyyppejä ja sitä käytetään yleisesti väliaikaisissa tietorakenteissa.

   - Tupleja käytetään yleisesti tilapäisten tietorakenteiden luomiseen, kun tarvitaan yksinkertainen tapa tallentaa ja siirtää useita arvoja yhdessä. Esimerkkejä käyttökohteista ovat esimerkiksi funktiot, jotka palauttavat useita arvoja samanaikaisesti tai tapahtumakäsittelijät, jotka siirtävät useita tietoja kerralla. Tupleja ei yleensä käytetä pysyvien tietorakenteiden tallentamiseen.

* **Array (Taulukko/Vektori):** 
   - Mahdollistaa samantyyppisten arvojen tallentamisen yhdeksi kokonaisuudeksi. Esimerkiksi voit tallentaa useita kokonaislukuja, liukulukuja tai merkkijonoja yhteen taulukkoon. Huomaa, että taulukoiden indeksit alkavat aina 0:sta. Ensimmäinen rivi on siis rivi 0.

    - Taulukot ovat perustavanlaatuisia tietorakenteita, joita käytetään laajasti ohjelmoinnissa datan järjestämiseen ja käsittelyyn. Ne tarjoavat tehokkaan tavan käsitellä suuria määriä samantyyppisiä tietoja yhtenä kokonaisuutena. 

    - Taulukot voivat olla joko yksiulotteisia tai moniulotteisia. Yksiulotteiset taulukot ovat yksinkertaisia listoja, joissa arvot tallennetaan yhteen riviin tai sarakkeeseen. Moniulotteiset taulukot ovat taulukoita, jotka koostuvat useammasta rivistä ja sarakkeesta.

* **Enum (Enumerointi):** 
    - Enumin avulla on mahdollista määrittää joukko nimettyjä arvoja. Näille arvoille annetaan ymmärrettävät nimet, jotka kuvaavat niiden tarkoitusta ohjelmassa. Esimerkiksi voit määrittää enumin, joka kuvaa viikonpäiviä ja antaa jokaiselle viikonpäivälle oman nimen (Maanantai, tiistai jne.)

    - Enumeja käytetään tilanteissa, joissa tarvitsee määrittää kokoelma vaihtoehtoisia arvoja, joista jokaisella on oma merkityksensä. Ne tekevät koodista helpommin luettavaa ja ymmärrettävää, koska ohjelmoija voi käyttää selkeitä nimiä arvojen sijaan. Esimerkiksi sen sijaan, että käyttäisit numeroita merkitsemään viikonpäiviä, voit käyttää enumia, jossa on selkeät nimet, kuten "Maanantai", "Tiistai", jne.

* **Class (Luokka):** 
    - Luokka mahdollistaa useiden erilaisten tietojen yhdistämisen yhteen kokonaisuuteen. Luokat ovat viittaustyyppejä ja voivat sisältää kenttiä, ominaisuuksia, metodeja ja tapahtumia. Luokkia käytetään yleisesti monenlaisissa tilanteissa ohjelmoinnissa, erityisesti silloin, kun tarvitaan monimutkaisten tietojen tai toimintojen järjestämistä yhtenä kokonaisuutena.

* **Record (Tietue):** 
    - Record on uusi C# 9 -version myötä esitelty rakenne, joka tarjoaa helpon tavan määritellä tietorakenteita, jotka pääasiassa sisältävät vain tietoja (dataa) eikä toiminnallisuutta. 

    - Recordit tarjoavat yksinkertaisen syntaksin tietorakenteiden määrittämiseen. Voit määrittää recordin käyttämällä "record" -avainsanaa, ja sitten luetella sen kentät.

    - Recordit ovat oletusarvoisesti muuttumattomia. Tämä tarkoittaa sitä, että kun luot recordin, sen kenttien arvot eivät voi muuttua sen luomisen jälkeen. Tämä auttaa välttämään vahinkoja ja tekee koodista helpommin ennustettavaa.

* **Interface (Rajapinta):** 
    - Rajapinta määrittelee joukon ominaisuuksia ja metodeja, jotka luokat voivat toteuttaa. Ne ovat tärkeitä abstraktien tyyppien ja polymorfismin toteuttamisessa.

* **Delegate (Delegaatti):** 
    - Delegaatti on tyyppiturvallinen osoitin metodiin. Se mahdollistaa metodin siirtämisen toiselle metodille, mikä on hyödyllistä tapahtumien käsittelyssä, callback-toiminnoissa ja muissa tilanteissa, joissa tarvitaan dynaamista metodeiden suoritusta.

* **Pointer (Osoitin):** 
   - C# sisältää myös mahdollisuuden käsitellä osoittimia, vaikka se on pääasiassa korkean tason kieli. Pointerit mahdollistavat suoran muistin manipuloinnin ja ovat käytössä lähinnä alhaisen tason ohjelmoinnissa tai pinnallisesti ulkoisissa funktioissa.

* **Stack (Pino):**
    - Pino on abstrakti tietorakenne, joka noudattaa LIFO (Last In, First Out) -periaatetta, mikä tarkoittaa, että viimeiseksi lisätty alkio poistetaan ensimmäisenä. 

    - Pinossa on kaksi perusoperaatiota: "push", joka lisää alkion pinoon ja "pop", joka poistaa viimeisimmän alkion. Pinossa voi olla muitakin operaatioita, kuten "peek", joka palauttaa viimeisimmän alkion mutta ei poista sitä. 

    - Pinoa käytetään tilanteissa, joissa tarvitaan viimeisimmän tietyn datan säilyttämistä ja käyttämistä, kuten rekursiivisissa funktioissa tai toiminnossa, joka tarvitsee viimeisimmät tiedot käsiteltäväksi. 

* **Queue (Jono):**
    - Jono on bstrakti tietorakenne, joka noudattaa FIFO (First In, First Out) -periaatetta, mikä tarkoittaa, että ensimmäisenä lisätty alkio poistetaan ensimmäisenä. 

    - Jonoon voi lisätä alkioita "enqueue"-operaatiolla ja poistaa alkioita "dequeue"-operaatiolla. Jonossa on myös muita operaatioita, kuten "peek", joka palauttaa ensimmäisen alkion mutta ei poista sitä, ja "count", joka palauttaa jonon kokonaismäärän. 

   - Jonoa käytetään tilanteissa, joissa tiedonkäsittelyssä on tärkeää säilyttää järjestys, kuten tehtäväjonoissa tai resurssien hallinnassa.

* **Dictionary (Sanakirja):**
    - Sanakirja on tietorakenne, joka koostuu avain-arvo-pareista, eli jokaisella arvolla on siihen liittyvä avain. Tämä mahdollistaa nopean avainperusteisen haun ja arvon saannin. 

    - Sanakirjoja käytetään tilanteissa, joissa tarvitaan tehokasta tietojen tallennusta ja hakuja avaimen perusteella. Esimerkkejä ovat sanakirjatietokannat, tietueet ja asetukset. C#-ohjelmointikielessä Dictionary-luokka tarjoaa toteutuksen tälle tietorakenteelle.

* **Hashtable (Hajautustaulu):**

    - Hashtable on tietorakenne, joka tallentaa avain-arvo-pareja ja mahdollistaa tehokkaan tiedon tallennuksen ja haun avaimen perusteella. Se perustuu hajautusfunktioon, joka muuntaa avaimen indeksiksi taulukossa. Tämä mahdollistaa nopean haun ja lisäyksen, sillä avainta vastaava arvo voidaan hakea suoraan sen hajautetusta indeksistä.

    - Hajautustauluja käytetään laajasti ohjelmoinnissa tietokantojen indeksoinnista, sanakirjarakenteisiin ja useisiin muihin sovelluksiin, joissa tarvitaan tehokasta avain-arvo-tallennusta ja hakua.

    - **Hajautustaulun toimintaperiaate on seuraava:**

        - **Avain-arvo-parit:** Hajautustaulu koostuu avain-arvo-pareista, joissa jokaisella arvolla on siihen liittyvä avain. Tätä tietorakennetta käytetään usein tilanteissa, joissa on tarpeen tallentaa ja hakea tietoja avaimen perusteella.

        - **Hajautusfunktio:** Avain muunnetaan hajautusfunktion avulla taulukon indeksiksi. Tämä mahdollistaa tehokkaan haun ja lisäyksen, koska avainta vastaava arvo voidaan tallentaa ja hakea suoraan sen hajautetusta indeksistä.

        - **Tehokas haku:** Koska hajautustaulu käyttää hajautusfunktiota avaimen muuttamiseen taulukon indeksiksi, hakuoperaatio on usein hyvin nopea ja tehokas, varsinkin jos hajautusfunktio on hyvin suunniteltu ja taulukon koko on riittävän suuri.

        - **Muuttuvuus:** Monissa toteutuksissa hajautustaulut ovat dynaamisia ja skaalautuvia, mikä tarkoittaa, että niiden koko voi muuttua dynaamisesti tarpeen mukaan. Tämä tekee hajautustauluista joustavia ja soveltuvia monenlaisiin käyttötarkoituksiin.

    