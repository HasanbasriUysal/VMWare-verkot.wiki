# VBWare kehitysympäristönä
Mahdollistaa ns. puhtaan tietokoneen luom> > isen projektia varten. VMWare Pro -versiossa on myös mahdollisuus tallentaa virtuaalikoneen (Virtual Machine, VM) tila, jolloin on käytettävissä koko tietokonetta koskeva historiatieto (snapshot), joka vasta ohjelmakoodin versiohallintaa.

## VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (fuest) se liitetään johonkin kolmesta VMWare vakioverkosta. Oletuksena uusi kone luodaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan intranet-osoite. Koulussa se on vakioitu siten, että NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikoneet toimivat suoraan kotikoneessa ilman verkkoasetusmuutoksia. Oikea tietokone eli VMWare host käyttää silloin IP-osoitetta `192.168.196.1` ja virtuaalikone eli VMWare guest saa osoitteensa NAT-verkon DHCP-palvelimelta (Dynamic Host Configuration Protocol). Jos se on ensimmäinen VM, se saa osoitteeksen `192.168.196.128`. Kun VM liikennöi internettiin, VMWaren NAT-palvelin vaihtaa sen IP-osoitteen oikean tietokoneen todelliseksi IP-osoitteeksi. NAT-palvelin löytyy osoitteesta `192.168.196.2`. Se toimii samalla reitittimenä todelliseen lähiverkkoon.

![Perus_WMVare](https://github.com/HasanbasriUysal/VMWare-verkot/assets/122529625/b598d905-a41e-494d-92bf-080ccd0f816c)

### DHCP-palvelin
DHCP (Dynamic Host Configuration Protocol) on palvelu ja protokolla määritys siitä, miten tietokone saa automaattisesti toimivat IP-asetukset. VMWaren DHCP jakaa virtuaalikoneille osoitteita väliltä 192.168.196.128 - 192.168.196.250 Verkkopeitteenä (net mask) on oletuksena `255.255.255.0`. Sen avulla koneet saavat tiedon siitä, mikä osa IP-osoitteesta kuuluu verkko-osaan ja mikä koneosaan. `255`, joka on binäärimuodossa `11111111` kertoo, että vastaavat osoitteen 8 bittiä (octet) kuuluvat verkko-osaan. `0`, joka on binäärimuodossa `00000000` puolestaan kertoo, että oktetti kuulu koneosaan. Esimerkin tapauksessa koneen `192.168.196.128` IP-osoitteesta `192.168.196` kuuluu verkko-osaan eli verkon osoite on `192.168.196.0`. Koneosa osoitteesta on viimeinen oktetti `128` Tietoliikenteessä puhutaan okteteista, kun kyseessä on 8 bitin kokonaisuus. Tämä siksi, että eri aikoina tavun (byte) pituus on vaihdellut viidestä kahdeksaan bittiin. Koneelle ei voi koskaan antaa osoitetta, jonka koneosa on `0` tai `255` IP-osoitetta, jossa kaikki koneosan bitit olisivat `1`-bittejä ei voi myöskään antaa koneelle. NAT-verkossa osoite `192.168.196.255` on varattu sanomien lähettämiseen verkon kaikille koneille. Osoitetta kutsutaan suunnatuksi levitysosoitteeksi (directed broadcast address). IP-osoite `255.255.255.255` on puolestaan yleislevitysosoite (broadcast address) jolla paketin voi lähettää kaikkien verkkojen kaikille koneille. Jokaisen reitittimen ja palomuurin tehtävä on suodattaa nämä yleislevitysosoitteella varustetut paketit.

Nykyisin ei ole tarvetta jakaa verkko- ja koneosaa pisteen kohdalta (8 bitin välein), vaan jakaminen voidaan tehdä vapaasti välillä 2 - 30 bittiä. Tällöin phutaan ns. CIDR-merkinnästä (Classless Inter Domain Routing) tai luokattomista IP-osoitteista. Maski määritellään verkko-osaan kuuluvien bittien määrän perusteella, vertuaalikoneemme tapaukssa se olisi `192.168.196.128/24`

DHCP-palvelin antaa koneille, joilla ei ole kiinteästi määriteltyjä IP-asetuksia, tarvittavat tiedot lähiverkko- ja internetliikennettä varten. Perustiedot ovat:

IP-osoite
siihen liittyvä verkkopeite
lähimmän reitittimen (default gateway, oletusyhdyskäytävä), jonka kautta pääsee omasta lähiverkosta ulos, IP-osoite
nimipalvelimen (DNS), josta saadaan tieto kohdekoneen nimeä vastaavasta IP-osoitteesta, IP-osoite
muita tietoja, kuten toimialueen (domain) nimen ja asetusten maksimikäyttöajan
DHCP-palvelin antaa asetukset aina määräajaksi käyttöön. Kun puolet määräajasta on kulunut, DHCP-asiakas pyytää jatkoaikaa. Jos palvelimen asetuksia ei ole muutettu, se myöntää lisää käyttöaikaa. Jos muutoksia on tehty, asiakas joutuu pyytämään itselleen uudet asetukset.

### IP-osoittet ja verkkopeitteet

Esimerkkejä verkkopeitteistä

| IP-osoite | Perinteinen maski | CIDR-maski | Verkko-osa (net) | Kone-osa (host) | Max konemäärä/verkko
|---|---|---|---|---|---|
192.168.196.128 | 255.255.255.0 | 24 | 192.168.196 | 128 | 254
172.16.184.250 | 255.255.0.0 | 16 |172.16 | 184.250 |65534
10.54.27.144 | 255.0.0.0 | 8 | 10 | 54.27.144 | 16 miljoonaa

### Luokalliset ja luokattomat osoitteet

Alunperin verkkopeittä ei tarvittu, vaan IP-osoitteen ensimmäisestä oktetista voitiin päätellä verkko- ja koneosien välinen raja. Kyseessä ovat ns. luokalliset osoitteet. 

* A-luokka 1 - 127 16 miljoonaa konetta / verkko, järjetön määrä yhteen verkkoon
* B-luokka 128 -191, 65 tuhatta konetta / verkko, edelleen liian suuri määrä koneita yhteen verkkoon
* C-luokka 192 - 223, 254 konetta / verkko, useimille suuryrityksille liian pieni
* D-luokka 224 - 239, ryhmälähetysosoitteet (multicast group)
* E-luokka 240 - 255, kokeilut ja kehitysprojektit (experimental)

> 😄 Ja ymmärsivät aikoinaan varata oman koneen sisäiseen liikenteeseen viimeisen A-luokan.Windows-koneiden reititystaulussa ohjataan kaikki 127-alkuisiin osoitteisiin liikenteen yhteen **loopback**-osoitteeseen `127.0.0.1` eli vedettiin 16 miljoonaa osoitetaa kankkulankaivoon.

Jos verkko- ja kone osan raja on muodostettu muuten kuin 8 bitin välein, kyseessä on luokaton osoite. Esimerkiksi voimme yhdistää kaksi peräkkäistä C-luokan osoitesarjaa yhdeksi n.500 koneen verkoksi muuttamalla maskia:

Alkuperäiset C-luokat 192.168.2.0/24 ja 192.168.3.0/24 voidaan yhdistää verkoksi 192.168.2.0/23  Desimaalimaskiksi tulisi tässä tapauksessa 255.255.254.0 Verkon osoite olisi nyt 192.168.2.0 ja levitysosoite 192.168.3.255 Joissakin ohjelmistoissa ei kuitenkaan voi käyttää osoitteita 192.168.2.255 tai 192.168.3.0 vaikka ne ovat standardin mukaisesti toimivia osoitteita.

Toinen tyypillinen tilanne on minimikokoisen verkon luominen kodin ja operattoriverkon välille. Siinä on 4 osoitetta: verkon osoite, verkon levitysosoite sekä osoite ADSL-reitittimelle ja sen vastinparille operaattorin päätekeskuksessa. CIDR-maski on `/30` ja desimaalimaski `255.255.255.252` Todellisuudessa sekä osoite että maski ovat 32-bittisiä binäärilukuja. Maskissa oleva 1-bitti kertoo, että vastaava bitti osoitteesta kuulu osoitteen verkko-osaan, 0-bitti taas kertoo sen kuuluvan koneosaan.

Esim. `/30` tai `255.255.255.252` maski on dotellisuusessa `11111111111111111111111111111100` Maskissa ei voi koskaan olla nollia ykkösten välissä, eikä viimeinen bitti voi olla 1.

### Yksityiset ja julkiset osoitteet
Yksityisiä (private, intranet) osoitteita ei omista kukaan, vaan kaikki halukkaat voivat käyttää niitä omien sisäisten verkkojensa laitteissa. Tästä syystä niillä ei voi suoraan käydä internet-liikennettä, vaan ne on vaihdettava NAT-palvelussa julkisiksi IP-osoitteiksi (public, internet). Julkiset IP-osoitteet on ostettava ja rekisteröitävä niitä käyttävälle organisaatiolle. Myös yksityishenkilö voi ostaa itselleen osoitteen. Käytännössä yksityishenkilö käyttää oman operaattorinsa julkista IP-osoitetta. Se voi olla muuttumaton (kiinteä, static) tai muuttuva (dynaaminen), jolloin se saadaan operaattorin DHCP-palvelimelta.

Yksityiset osoitteet:
* A-luokka 10.0.0.0/8 (1 kpl à 16 miljoonaa konetta)
* B-luokat 172.16.0.0/16 - 172.31.0.0/16 (16 kpl à 65 000 konetta) 
* C-luokat 192.168.0.0/24 - 192.168.255.0/24 (256 kpl à 250 konetta)

### DNS-palvelin
Domain Name Services on koko internetin kattava hajautettu tietokanta, josta löytyvät verkkojen ja koneiden nimet ja niitä vastaavat IP-osoitteet. Jokaisella internetiin näkyällä verkolla pitää olla DNS-palvelin, joka tuntee tämän verkon koneiden nimet ja IP-osoitteet. DNS-palvelimen ei tarvitse olla fyysiesti samassa verkossa, vaan sen voi ostaa palveluna omalta operaattorilta. Yleensä organisaatiot asentavat DNS-palvelimen myös sisäisiin verkkoihinsa, joiden ei haluta näkyvän internettiin. Tähän tarkoitukseen luodaan verkkotyyppi, joka ei sisälly internetin hierarkiaan, esim. `.intra` tai `.local`

#### Domain-nimet
Internetissä käytetään ns. hierarkkisia nimiä, jotka nimeävät yleensä koneen, omistavan organisaation ja verkon tyypin. Esim. `www.raseko.fi` DNS nimessä www on koneen nimi, raseko on organisaation nimi, ja verkon tyyppi on kansallinen (Suomalainen) verkko. Nimi voidaan muodostaa myös pidemmäksi esim. `www.europe.bigcompany.com`, jossa on mukana organisaatioyksikkö (OU) europe tai lyhyemmäksi esim. `www.fi`, jossa on vain organisaatio (www) ja verkon tyyppi. Koneet rekisteröidään omaan DNS-palvelimen osoitetietueina (A-record IPv4:ssä AAAA-record IPv6:ssä) A-tietue näyttää seuraavalta `postgres1 IN A 192.168.196.10` tietue sijaitsee tietokannassa vyöhykkeessä (zone) `tivi20oa.intra` Tällä rakenteellä voidaan selvittää koneen `postgres.tivi20oa.intra` IP-osoite

### NAT-palvelin
NAT-palvelin muuttaa lähiverkon sisällä käytettävät yksityiset IP-osoitteet julkisiksi IP-osoitteiksi silloin, kun lähiverkosta liikennöidään internetiin. Monissa organisaatioissa palvelua käytetään myös omien sisäisten lähiverkkojen välillä liikennöitäessä. Palvelua käytetään IPv4 osoitteiden kanssa, koska niitä ei riitä enää kaikille maailman internettiin liitetyille koneille. IPv6, jossa osoitteessa on 128 bittiä, ei käytä NAT-palvelua.

![Kotiverkko](https://github.com/HasanbasriUysal/VMWare-verkot/assets/122529625/d5f3d8c1-d19e-49ea-b4ce-919a68087183)

Edellisessä kuvassa on tyypillisen kodin tai pienyrityksen verkko. Tietokoneissa käytetään intranet-osoitteita. ADSL-reitittimessä on operaattorilta saatu julkinen IP-osoite. Kun työasema lähettää dataa internettiin lähettäjän IP-osoitteen tilalle pannaan reitittimen julkinen IP-osoite. Laitteiden NAT-palvelu on oikeasti NAPT-(Network Address and Port Translation) tai PAT-prosessi (Port Address Translation) 

Lisää NAT:n toiminnasta löytyy [https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/wiki](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/wiki)

# Verkkoasetusten muuttaminen VMWaressa
VMWare Workstation -ohjelman Edit-valikosta löytyvällä **Network Editor**-työkalulla kannatta muuttaa oman kotikoneen verkot samoiksi kuin koulussa. Silloin kopioidut virtuaalikoneet toimivat suoraan ilman asetusmuutoksia. Koulun verkot ilmenvät seuraavasta kuvasta:

![MicrosoftTeams-image](https://github.com/HasanbasriUysal/VMWare-verkot/assets/122529625/cb5af655-3c38-4aca-9ac3-4e515c2806b8)

Asetusten muuttaminen vaatii pääkäyttöikeudet paikalliseen koneeseen.

![MicrosoftTeams-image (1)](https://github.com/HasanbasriUysal/VMWare-verkot/assets/122529625/7afaf395-ebb9-46a7-9c78-7e4c27bc4b2a)

Ikkunasta näkyvät käytössä olevat verkot:

*VMNet0 Bridged: virtuaalikone liittyy suoraan oikeaan lähiverkkoon. Jos siinä on DHCP-palvelin virtuaalikone saa siltä asetukset.
*VMNet1 HostOnly: virtuaalikoneet voivat liikennöidä keskenään sekä todellisen tietokoneen kanssa, ei internet-yhteyttä
*VMNet8 NAT: Kuten edellinen, mutta internet-yhteys NAT-palvelimen kautta, mahdollista myös määritella staattisia asetuksia (port forwarding)

![MicrosoftTeams-image (2)](https://github.com/HasanbasriUysal/VMWare-verkot/assets/122529625/59d38ac9-17aa-47eb-90c1-4cab61728f38)

1. Avaa NAT asetukset
2. Lisää staattinen NAT (port forwarding)
3. Määrittele oikean koneen portti (host) ja virtuaalikoneen IP ja portti
