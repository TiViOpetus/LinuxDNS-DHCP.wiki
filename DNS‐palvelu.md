# BIND DNS-palvelin
Palvelu on luotu ja konfiguroitu Webmin-liittymästä.

## Vyöhykkeiden luominen
Verkon nimipalvelua ylläpidetään tietokoneella, jossa sijaitsee ensisijainen vyöhyke. Tästä käytetään termiä `Master Zone`. Toinen nimipalvelin voi käyttää tästä tehtyä kopiota, jota kutsutaan termillä `Slave Zone`.

<img width="1920" height="911" alt="image" src="https://github.com/user-attachments/assets/1c48f3bf-4659-4c4f-a073-6fd891feb0ac" />

Vyöhykkeen luomisen jälkeen voidaan lisätä IPv4-osoitetietueita (A record) valitsemalla vyöhyke ja painamalla `Add Record to Selected`.

<img width="1530" height="280" alt="image" src="https://github.com/user-attachments/assets/8714149a-7f60-485f-9000-2f3c5802f21d" />

![Tietueen lisääminen](https://github.com/TiViOpetus/LinuxDNS-DHCP/blob/main/A-record.png)