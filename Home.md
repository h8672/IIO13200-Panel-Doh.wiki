#Ohjelman loppu raportti

##1. Asennus

Mitä asioita tehtävä ja huomioitava asennuksessa
* D-aseman käyttö, Siellä pitää olla H8672 kansio, jonne ilmestyy sivua käynnistäessä users.xml tiedosto. Ei osaa luoda kyseistä kansiota itse vielä.
Käytetyt=tarvittavat .NET Frameworkin ulkopuoliset kirjastot
* Mysql kirjasto asennettuna NuGetissa.
Konfiguroitavat asiat
* Ei pitäisi olla mitään säädettävää, kun ohjelma käynnistetään.

##2. Tietoa ohjelmasta (mitä tekee, miksi etc)

* Ohjelma antaa käyttäjälleen tavan yhdistää omaan MySQL serveriinsä käyttäen nettisivua turvallisesti.
* Kysyy käyttäjältä:
  * mysql serverin osoitteen, jotta osaa yhdistää oikeaan osoitteeseen
  * mysql serveriä valittaessa sen käyttäjä tunnuksen ja salasanan, jotta näitä tietoja ei tallennettaisi minnekkään
  * mysql serverin databasen, tablen ja log:n, joita käyttäjä pystyy seuraamaan.
* Ohjelmalla käyttäjä voi muokata valitun databasen tablen muuttujia tai lisätä listaan uusia tavaroita.


###2.1. Toteutetut toiminnalliset vaatimukset

* Kirjautuminen sisään
* Rekisteröityminen
* UI
  * MySQL serverin kysely käyttäjänimeä ja salasanaa varten puuttuu vielä

###2.2. Toteuttamatta jääneet toiminnalliset vaatimukset

* Käyttäjien salasanojen hashaus
* MySQL serverin yhdistäminen toiminnallisuus näkymään
* MySQL näkymän toiminnot 
  * MySQL Database ja table valinta
    * Database valitaan ensiksi, sitten table. Ei koskaan toisin päin valittavissa.
  * MySQL tablen sisältö ja attribuutit omassa taulukossa, jossa niitä voi muokata
    * Varoitukset jos koettaa lisätä taulukkoon sisältöä ja se ei ole sallittu tällä hetkellä
  * MySQL serverin logi nähtävissä
* Käyttäjän asetusnäkymän toiminnot
  * MySQL serverin lisääminen käyttäjälle
  * MySQL serverin valinta taulukosta
    * Valittaessa kysyy serverin käyttäjän tunnusta ja salasanaa.
  * Sähköpostin vaihto
  * Salasanan vaihto

###2.3. Toiminnallisuus joka toteutettiin ohi/yli alkuperäisten vaatimusten

* Xml-dokumentin käyttö on yhden tiedoston varassa. Jos sivustoon yhdistää useampi käyttäjä samaan aikaan niin lukija voi mennä tukkoon.
  * Dokumenttiin voi lisätä uusia käyttäjiä rekisteröimällä.
  * Dokumentista luetaan vanhat käyttäjät
  * Dokumentti sisältää lisätyt mysql serverit
  * Tarkoituksena oli laittaa nämä omien käyttäjän kansioiden alle.

###2.4. Ei-toiminnalliset vaatimukset, sekä mahdolliset rajoitukset

* Käyttäjä tiedot ovat omissa kansioissaan
* Käyttäjät löytyvät yhden xml tiedoston alta
* Yhteys on jollain tapaa suojattu
* Xml-dokumentin luku, muokkaus ja teko


##3. Kuvaruutukaappaukset tärkeimmistä käyttöliittymistä + lyhyet käyttöohjeet jollei "ilmiselvää"

![](https://github.com/h8672/IIO13200-Panel-Doh/blob/master/Pictures/1.JPG)
![](https://github.com/h8672/IIO13200-Panel-Doh/blob/master/Pictures/2.JPG)
![](https://github.com/h8672/IIO13200-Panel-Doh/blob/master/Pictures/3.JPG)
![](https://github.com/h8672/IIO13200-Panel-Doh/blob/master/Pictures/4.JPG)
![](https://github.com/h8672/IIO13200-Panel-Doh/blob/master/Pictures/5.JPG)
![](https://github.com/h8672/IIO13200-Panel-Doh/blob/master/Pictures/6.JPG)
![](https://github.com/h8672/IIO13200-Panel-Doh/blob/master/Pictures/7.JPG)

##4. Ohjelman tarvitsemat /mukana tulevat tiedostot/tietokannat

* Ei tarvitse erillistä tiedostoa.
* Ei tarvitse omaa tietokantaa pyöriäkseen.
* Huomioitavaa käytössä
  * Ohjelma on keskeneräinen.

##5. Tiedossa olevat ongelmat ja bugit sekä jatkokehitysideat

Ongelmia:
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
* UI lähemmäksi MockUp näkymää. Se on niin hieno ja simppeli!

##6. Mitä opittu, mitkä olivat suurimmat haasteet, mitä kannattaisi tutkia/opiskella lisää jne

Suurin haaste oli aikatauluttaa harjoitustyö muiden kurssien kanssa. Liian paljon painetta, kun oli monta projektia joissa kaikki oli suunnilleen eri henkilöiden kanssa ja 3 yksin.

Alussa tuli ui nopeaan näkyviin ohjelmaan, rentouduin ja seurasin tiiviisti tuntia luokassa. Sitten kun olin saanu sen osittaisen ui:n toimimaan niin huomasin, että eihän tää nyt näin helppoa ollukkaan, puolet UI:sta toimii, mutta loppu osa tarvii tuntemattomia palikoita, en tiedä miten ne toimii vielä ja aika alkaa loppua. Joten joiduin googlaamaan asp.netin objekteja vähän aikaan ja valihtemaan sopivan ja jonka sain toimimaan.

Eli lopulta projekti oli liian suuri yksin tehtäväksi.

##7. Tekijät, vastuiden ja työmäärän jakautuminen sekä tekijöiden perusteltu ehdotus arvosanaksi

* Kokkonen Juha-Matti, kaikki 84h, ehdotan arvosanaa 1, sillä tavoite ei ole korkeampi.
