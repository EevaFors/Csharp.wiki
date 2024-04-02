# **Rakenteellinen ohjelmointi**

Sovelluksissa käytetään toistorakenteita toimintojen toistamiseen ja valintarakenteita, joiden avulla ohjelmaan saadaan erilaisia toiminnallisia haaroja. Seuraavissa esimerkeissä on tärkeimmät rakenteet.

## **Toistorakenteet**

Ohjelmissa on usein tarvetta toistaa asioita joko tietty määrä tai kunnes jokin ehto täyttyy. Useimmat konsolisovellukset perustuvat ikuiseen silmukkaan, jossa ohjelman toimintoja toistetaan, kunnes käyttäjä päättää sulkea ohjelman ennalta määritellyllä tavalla.

## **Silmukat**

Toistorakenteita kutsutaan yleisesti silmukoiksi (loop). Silmukat voivat olla joko ikuisia tai kertamääreisiä. Yleensä silmukoista poistutaan, kun jokin tietty ehto täyttyy.

### **While-silmukka**

Silmukan sisällä olevaa ohjelmakoodia toistetaan, kunnes ehto täyttyy. Ehdon täyttyminen tutkitaan ennen silmukan sisällä olevan koodin suorittamista. Koodia ei siis välttämättä suoriteta lainkaan. Tämä on ns. alkuehtoinen silmukka.

### **For-silmukka**

For-silmukat (for ja foreach) on tarkoitettu toistamaan toimintoja määrätty kertamäärä tai käymään jonkin tietorakenteen kaikki osat läpi.

## **Valintarakenteet**

Usein on tarve haarauttaa ohjelmaa valintarakenteiden avulla. Yleisimmät valintarakenteet ovat **if- ja swich-rakenteet**.
**If-rakenne** on tarkoitettu tilanteisiin jossa on tyypillisesti vain 2 vaihtoehtoa, mutta tarvittaessa vaihtoehtoja voidaan myös lisätä.
**Switch-rakennetta** käytetään jos vaihtoehtoja on enemmän kuin 3.

# **Virheenkäsittely**

Virheiden käsittelyssä on oma rakenteensa, jolla ohjelman toimintaa voidaan haarauttaa sen perusteella tapahtuiko virhe vai ei. Seuraavassa esimerkissä on tyypillinen try-catch-finally-rakenne. finally voidaan tarvittaessa jättää pois, jollei ole tarpeen tehdä mitään toimintoa, joka tarvittaisiin sekä virhetilanteessa että normaalissa tilanteessa. Virheenkäsittelyn tarkoituksena on estää koko sovelluksen kaatuminen johonkin käyttäjästä johtuvaan virheeseen. Seuraavaa esimerkkiä voi testata esimerkiksi syöttämällä painoksi jotain tekstiä.

```
Console.Write("Henkilön paino täysinä kiloina: ");
string weightStr = Console.ReadLine();
            
try
{
    int weight = int.Parse(weightStr);
    Console.WriteLine("Muunnettiin onnistuneesti numeroksi");
}

catch (Exception ex)
{
    Console.WriteLine("Nyt sössit, tuli virheilmoitus: " + ex.Message);
}
finally
{
    Console.WriteLine("Tää oli täsä ny");
}```