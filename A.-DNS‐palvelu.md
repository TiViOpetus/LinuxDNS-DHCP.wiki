# BIND DNS-palvelin
Palvelu on luotu ja konfiguroitu Webmin-liittymästä.

## Vyöhykkeiden luominen
Verkon nimipalvelua ylläpidetään tietokoneella, jossa sijaitsee ensisijainen vyöhyke. Tästä käytetään termiä `Master Zone`. Toinen nimipalvelin voi käyttää tästä tehtyä kopiota, jota kutsutaan termillä `Slave Zone`.

<img alt="image" src="https://github.com/user-attachments/assets/1c48f3bf-4659-4c4f-a073-6fd891feb0ac" />

Vyöhykkeen luomisen jälkeen voidaan lisätä IPv4-osoitetietueita (A record) valitsemalla vyöhyke ja painamalla `Add Record to Selected`.

![Tietueen lisääminen](https://github.com/TiViOpetus/LinuxDNS-DHCP/blob/main/A-record.png)

Osoitetietueesta annettavat tiedot:

<img src="https://github.com/user-attachments/assets/c451177a-0a33-4791-87f9-704fa34a66bf" />

Jos tarvitaan käänteishakutiedot on luotava käänteihakuvyöhyke (reverse lookup zone).

<img alt="image" src="https://github.com/user-attachments/assets/873fdfd4-ee40-45e4-9262-39e2a9525ef3" />

Vyöhykkeen luomisen jälkeen siihen voidaan alkaa syöttää tietoja. Käytännössä käänteihakuja tarvitaan postipalvelimien  yhteydessä. Postia vastaanottava palvelin haluaa selvittää IP-osoitteen perusteella, minkä niminen palvelin sähköpostia lähettää. Tarkoitus on vaikeuttaa roskapostittamista.

<img alt="image" src="https://github.com/user-attachments/assets/1ce6bcc2-0f70-4eab-a8b9-2b7d0a687a6e" />

> :warning: Kun tiedot on syötetty, palvelimen tietokanta pitää päivittää päivityspainikkeella ikkunan oikeasta yläkulmasta.

Palvelimen toiminnan voi tarkistaa oikean koneen (VMWare Host) kautta Windows:n `nslookup`-komennolla

<img alt="image" src="https://github.com/user-attachments/assets/2690c979-659e-4803-ac9b-50419d2822d8" />

Vyöhyketidot voi tarkistaa seuraavasti
```shell
mikav@debian-dns-dhcp:/var/lib/bind$ cat net2.intra.hosts 
$ttl 1H
net2.intra.	IN	SOA	debian-dns-dhcp. support.net2.intra. (
			2025102802
			1H
			10M
			5D
			1H )
net2.intra.	IN	NS	debian-dns-dhcp.
virtualcampus	IN	A	192.168.231.102
ope	IN	A	192.168.231.1

```
Vastaavasti käänteishakuvyöhyke näyttää seuraavalta:

```shell
mikav@debian-dns-dhcp:/var/lib/bind$ cat 192.168.231.rev 
$ttl 3600
231.168.192.in-addr.arpa.	IN	SOA	debian-dns-dhcp. hostmaster.net2.intra. (
			2025102801
			3600
			600
			1209600
			3600 )
231.168.192.in-addr.arpa.	IN	NS	debian-dns-dhcp.
1.231.168.192.in-addr.arpa.	IN	PTR	opettaja.net2.intra.

```
## Muita verkkoja koskevien kyselyiden välittäminen

DNS-palvelin vastaa vain siitä verkosta, jonka Master-palvelimena se toimii. Muita verkkoja koskevat kyselyt ohjataan eteenpäin. Tämä tehdään määrittelemälle **Forwarder**-palvelimia. Rasekon labraverkoista kyselyt ohjataan edelleen Rasekon sisäisille DNS-palvelimille, jotka löytyvät osoitteista `10.66.0.2` ja `10.66.0.3`. Lisäksi voidaan käyttää oman operaattorin tai esim. Googlen nimipalvelimia, kuten osoitteesta `8.8.8.8` löytyvää DNS-palvelinta. Asetukset tehdään `Forwarding And Transfers`-painikkeella. Se avaa seuraavan ikkunan:

<img alt="image" src="https://github.com/user-attachments/assets/73710350-babf-46f3-b135-d6379cc2adde" />

# Windows Server DNS
Kun luodaan Windows-pohjainen verkko, ensimmäisenä rakennetaan hakemistopalvelu **Active Directory (AD)**. Hakemistopalvelin-roolin yhteydessä asennetaan myös DNS-palvelin. Ensimmäinen AD-palvelin toimii ns. **Global Catalog Server (GC)**-hakemistona ja sen asennuksen yhteydessä luodaan ns. hakemistopuiden metsä (forest). Seuraavat AD-palvelimet lisätään tähän metsään. Kun Widows-toimialueeseen tehdään konetilejä, laitteiden tiedot tulevat DNS-palveluun automaattisesti. Ei-Windows-koneille tehdään yleensä DNS-tietueet käsin.

<img alt="image" src="https://github.com/user-attachments/assets/beef5072-bbdb-462d-ab4e-e67d304c5b40" />

_Ensimmäisen palvelimen DNS-tietueet_



## Tietueen lisääminen käsin.
Osoitetietueet voi lisätä käsin valitsemalla vyöhykekansion ja valitsemalla hiiren 2-painikkeen valikosta `New Host (A or AAAA)`. Jos halutaan luoda käänteishakutietueita, on ensin luotava niitä varten käänteishakuvyöhyke.

<img alt="image" src="https://github.com/user-attachments/assets/4937461b-7b8e-49ba-ac9d-a86eeae11966" />

_Service-tietue, jonka avulla on määritelty Windows-lisenssien aktivointipalvelin koulun laboratorioverkosta._

Laboratorioverkon aktivointipalvelin aktivoi Microsoft Academy ohjelmaan liittyvistä asennusmedioista tehdyt palvelimet. Sen käyttämiseksi tarvitaan tieto siitä, mistä koneesta palvelu löytyy. Edellisessä kuvassa näkyvät tarvittavat asetukset.