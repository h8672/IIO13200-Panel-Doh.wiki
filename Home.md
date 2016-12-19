#Ohjelman loppu raportti

##1. Asennus

* mitä asioita tehtävä ja huomioitava asennuksessa
* käytetyt=tarvittavat .NET Frameworkin ulkopuoliset kirjastot tai kilkkeet
  * Mysql library installed in NuGet
* konfiguroitavat asiat

##2. Tietoa ohjelmasta (mitä tekee, miksi etc)

* Ohjelma antaa käyttäjälleen tavan yhdistää omaan MySQL serveriinsä käyttäen nettisivua turvallisesti.
* Kysyy käyttäjältä:
  * mysql serverin osoitteen, jotta osaa yhdistää oikeaan osoitteeseen
  * mysql serveriä valittaessa sen käyttäjä tunnuksen ja salasanan, jotta näitä tietoja ei tallennettaisi minnekkään
  * mysql serverin databasen, tablen ja log:n, joita käyttäjä pystyy seuraamaan.
* Ohjelmalla käyttäjä voi muokata valitun databasen tablen muuttujia tai lisätä listaan uusia tavaroita.


###Toteutetut toiminnalliset vaatimukset

* Kirjautuminen sisään
* Rekisteröityminen
* Xml-dokumentin luku, muokkaus ja teko

###Toteuttamatta jääneet toiminnalliset vaatimukset

* MySQL serveriin yhdistämisen toiminnallisuus näkymään

###Toiminnallisuus joka toteutettiin ohi/yli alkuperäisten vaatimusten

* Xml-dokumentin käyttö on yhden tiedoston varassa. Jos sivustoon yhdistää useampi käyttäjä samaan aikaan niin lukija voi mennä tukkoon.
  * Dokumenttiin voi lisätä uusia käyttäjiä rekisteröimällä.
  * Dokumentista luetaan vanhat käyttäjät
  * Dokumentti sisältää lisätyt mysql serverit
  * Tarkoituksena oli laittaa nämä omien käyttäjän kansioiden alle.

###Ei-toiminnalliset vaatimukset, sekä mahdolliset rajoitukset

* Käyttäjä tiedot ovat omissa kansioissaan
* Käyttäjät löytyvät yhden xml tiedoston alta
* -----------------------

* listaa toteutetut toiminnalliset vaatimukset
* listaa toteuttamatta jääneet toiminnalliset vaatimukset
* listaa toiminnallisuus joka toteuttiin ohi/yli alkuperäisten vaatimusten
* listaa ei-toiminnalliset vaatimukset sekä mahdolliset reunaehdot/rajoitukset

##3. Kuvaruutukaappaukset tärkeimmistä käyttöliittymistä + lyhyet käyttöohjeet jollei "ilmiselvää"

##4. Ohjelman tarvitsemat /mukana tulevat tiedostot/tietokannat

* Ei tarvitse omaa tietokantaa pyöriäkseen.

* kuvaukset tietokannoista ml. tietokanta-kaavio
* laita tarvittaessa mukaan tietokannan luontiskriptit ja testidatan lisäysskriptit
* Huomioitavaa käytössä
  * Ohjelma on keskeneräinen.

##5. Tiedossa olevat ongelmat ja bugit sekä jatkokehitysideat

* Käyttäjä voi mennä seuraaviin sivustoihin ilman kirjautumista, koska ne ovat **kommentoitu** testaamista varten. mutta niitä ei voi käyttää ilman kirjautumista, koska ei voida hakea tietoja ilman kirjautumista.
  * Settings.aspx
  * SQLview.aspx

Jatkokehitykseen:
* Käyttäjä tiedot omiin kansioihin, jolla vältetään yksittäisen xml-tiedoston sotkuinen käyttötapa, joka saattaa lopulta johtaa korruptioon usean samanaikasen käyttäjän takia.
* Uudet käyttäjät väliaikaisesti omaan xml-tiedostoon ja ne liitetään erikseen sopivalla ajankohdalla vanhan xml-tiedoston jatkoksi.
* MySQL tietokantojen yhdistäminen näkymän toiminnallisuuteen.
  * MySQL tietokannan sivun lisäys
  * MySQL tietokannasta haetaan:
    * Databaset
    * Tablet(*)
    * Tablen Attribuutit(*)
    * Tablen Itemit(*)
    * MySQL logi
    * (*) Muokattava, lisättävä ja poistettava.

##6. Mitä opittu, mitkä olivat suurimmat haasteet, mitä kannattaisi tutkia/opiskella lisää jne

Suurin haaste oli aikatauluttaa harjoitustyö muiden kurssien kanssa. Liian paljon painetta, kun oli monta projektia joissa kaikki oli suunnilleen eri henkilöiden kanssa ja 3 yksin. Pääosin tein tätä työtä 4h viikossa, ja 3 viikonloppuna 10h, 2 keskiviikkona 3h. 7 viikkoa. 20 tuntia muiden tuntien lomassa tutkimista.

Alussa ui tuli nopeaan näkyviin, rentouduin ja seurasin tiiviisti tuntia luokassa. Sitten kun olin saanu sen toimimaan niin huomasin, että eihän tää nyt näin helppoa ollukkaan, puolet UI:sta toimii, mutta loppu osa tarvii tuntemattomia palikoita ja en tiedä miten ne toimii vielä. Joten joiduin googlaamaan asp.netin objekteja vähän aikaan ja valihtemaan sopivan ja jonka sain toimimaan.

Eli lopulta projekti oli liian suuri yksin tehtäväksi.

##7. Tekijät, vastuiden ja työmäärän jakautuminen sekä tekijöiden perusteltu ehdotus arvosanaksi

* Kokkonen Juha-Matti, kaikki 84h, ehdotan arvosanaa 1

