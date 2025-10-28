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


> :warning: Kun tiedot on syötetty, palvelimen tietokanta pitää päivittää päivityspainikkeella ikkunan oikeasta yläkulmasta.

Palvelimen toiminnan voi tarkistaa oikean koneen (VMWare Host) kautta Windows:n `nslookup`-komennolla

<img alt="image" src="https://github.com/user-attachments/assets/2690c979-659e-4803-ac9b-50419d2822d8" />
