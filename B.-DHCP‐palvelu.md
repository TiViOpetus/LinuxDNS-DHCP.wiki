# DHCP-palvelin
Palvelimen tehtävänä on antaa verkon koneille niiden tarvitsemat IP-osoitteet. Webmin-sovelluksessa valitaan Servers-valikosta **DHCP Server** ja luodaan uusi osoitealue `Add a new subnet`-painikkeella. Määritykset näkyvät seuraavassa esimerkissä, joss jaetaan osoitesarjan osoitteista väli `192.68.231.128 - 240` verkon DHCP-asiakkaille. Yksinkertaisissa testausverkoissa ei erikseen tarvitse määritellä erillisiä osoitevarantoja (Address Pool). Suuremmissa yritysverkoissa ja erityisesti releointiagentteja käytettäessä, niitä tarvitaan. 

<img alt="image" src="https://github.com/user-attachments/assets/31a3d5d8-0d69-4076-9283-94d751ca9309" />

Jaettavien IP-osoitteiden ja maskin lisäksi tarvitaan tiedot mm. reittimien ja nimipalvelimien IP-osoitteista. Ne saadaan määriteltyä `Edit Client Options`-painikkeella:

<img alt="image" src="https://github.com/user-attachments/assets/4e4209ee-1dd4-4b95-8824-12af9effc4df" />

