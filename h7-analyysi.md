# h7 - Analyysi

- Kurssi: [Verkkoon tunkeutuminen ja tiedustelu](https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/) (Karvinen & Iso-Anttila 2026)
- Opettajat: Tero Karvinen & Lari Iso-Anttila
- Raportin kirjoittaja: Jani Karjalainen

## Käyttöympäristö

- Käyttöjärjestelmä: Microsoft Windows 10 Home
- Emolevy: Gigabyte Z170-Gaming K3
- Prosessori: Intel i5-6600K
- Näytönohjain: NVIDIA GeForce RTX 2060
- RAM: 16 GB DDR4
- Virtualisointiohjelmisto: **VMWare Workstation Pro**

## x) Luntti

Tässä tehtävässä tein yleiskatsauksen kurssin aiheista.

### [Korva netissä](https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h1-korva-netissa.md)

**Spektri**

<img width="1191" height="616" alt="image" src="https://github.com/user-attachments/assets/2fe9617d-4ac7-44c5-b67c-42be822d004d" />
- Taajuus kasvaa vasemmalta oikealle spektrissä.
- Taajuuden kasvaessa antennin pituus, aallon pituus ja läpäisy pienenee.
- Mitä korkeampi taajuus, sitä suurempi kyky siirtää tietoa. 

**Aallonpituuden laskukaava:** \frac{c}{f}$ ([Radio-Amatööri-Wiki 2006](https://wiki.sral.fi/wiki/Aallonpituus))

Esimerkiksi lentokoneet lähettävät säännöllisesti radiosignaaleilla tietoa navigointia ja turvallisuutta varten. 

### [Nuuh](https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h2-nuuh.md)

**Wireshark suodattimia:**

- ```dns``` = Näyttää vain DNS tulokset
- ```tls``` = Näyttää TLS-salatut tulokset
- ```http``` = Näyttää salaamattomat http-yhteydet
- ```tcp.port == <PORTTI>``` = Porttisuodatin
- ```ip.addr == <IP-OSOITE>``` = IP-suodatin
- ```frame contains "STRING"``` = Etsii tekstin tuloksista

**Linux-järjestelmien verkkoliitäntä prefixit:**

| Prefix | Liitäntä |
  | :---: | :---: |
  | en | Ethernet |
  | wl | WLAN |
  | lo | Loopback-sovitin |

  **TCP/IP mallin kerrokset:**

  | Kerros | Tehtävä |    
  | :---: | :---: |
  | Link Layer | Siirtää tiedon hyödyntäen fyysisiä johtoja, sekä MAC-osoitteita. |
  | Internet Layer | Välittää tiedon tietokoneiden välillä IPv4-osoitteita hyödyntäen. |
  | Transport Layer | Tässä tapauksessa TCP vastaa tiedon luotettavasta välityksestä. |
  | Application Layer | HTTP on sovellustason protokolla, joka tekee esimerkin pyynnön. |

  **Wireshark analysointi:**

  Wiresharkilla voit analysoida kaapattuja paketteja. Esimerkiksi selaustietoja voit tarkkailla DNS-kyselyistä ja TLS-salauksen alkuvaiheen info-osiosta.

 ### [Aaltoja harjaamassa](https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h3-aaltoja-harjaamassa.md)

  **Radiosignaalien analysointityökalut**

**URH** on GUI-työkalu, jolla voidaan analysoida radiosignaaleja. Sillä voidaan myös purkaa radiosignaalien viestejä, sekä tehdä mukautettuja dekoodereita. **RTL_433** on CLI-analysointityökalu, joka toimii samalla tavalla, kuin URH. RTL_433 on automatisoitu monitorointi ja dekoodaus työkalu, kun taas URH on sopivampi reverse-engineering hommiin ja analysointiin tuntemattomien laitteiden ja protokollien kanssa.

### [NFC ja RFID](https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/edit/main/h4-NFC-ja-RFID.md)

**RFID laitteet kotonani:**

| Laite | Info |
  | :---: | :---: |
  | iPhone |  Apple Pay & luku/kirjoitus kikkailulla | 
  | Koiran mikrosiru |  Koirien tiedot eläinlääkärissä | 
  | Parkkihallin ovilätkä |  Aukeaa ovet | 
  | Roskaputken avauslätkä | Roskaputkien avaaminen |
  | Maksukortit |  Visa jnejne.. |
  | Kotiavaimet |  Abloyn sähkölukko-avaimet |
  | HSL-kortti | Matkan osto julkisissa | 
  | Passi | Matkustusturvallisuus, väärennysten ehkäisy jne. |

**APDU**

APDU on tiedonsiirtomuoto, jota käytetään älykorttien ja älykorttilukijoiden välisessä kommunikoinnissa (Master-slave arkkitehtuuri).

**Komento-APDU (Lukija lähettää 4 tavun headerin ja valinnaisen bodyn):**

| Tavu | Kenttä | Tila | Kuvaus |
| :---: | :---: | :---: | :---: |
| 1 | CLA (Class) | Pakollinen | Määrittää komennon luokan |
| 2 | INS (Instruction) | Pakollinen | Käsky (SELECT, READ, VERIFY jnejne) |
| 3 | P1 (Parameter 1) | Pakollinen | Komennon ensimmäinen parametri |
| 4 | P2 (Parameter 2) | Pakollinen | Komennon toinen parametri |
| 5 | Lc (Length of command) | Valinnainen | Ilmoittaa tulevan data-kentän pituuden tavuina |
| 6..n | Data | Valinnainen | Kortille kirjoitettava tai lähetettävä hyötykuorma (pituus Lc) |
| n+1 | Le (Length expected) | Valinnainen | Odotetun vastausdatan enimmäispituus tavuina ( Arvo "00" tarkoittaa yleensä kaikkea saatavilla olevaa dataa 256 tavuun asti) |

**Vastaus-APDU (Älykortti palauttaa valinnaisen datan ja pakollisen 2 tavun headerin)**

| Tavu | Kenttä | Tila | Kuvaus |
| :---: | :---: | :---: | :---: |
| 1..n | Data | Valinnainen | Kortin palauttama tieto |
| n+1 | SW1 (Status Word 1) | Pakollinen | Komennon suorituksen tilakoodin ensimmäinen osa |
| n+2 | SW2 (Status Word 2) | Pakollinen | Komennon suorituksen tilakoodin toinen osa |

**Yleisiä APDU-komentoja**

- ```SELECT``` (A4)
  - Valitsee kortilla sovelluksen tai tiedoston aktiiviseksi jatkoa varten.
- ```READ BINARY``` (B0)
  - Lukee raakadataa tavu kerrallaan "läpinäkyvästä" tiedostosta, joka on tekstitiedosto täynnä peräkkäisiä tavuja.
- ```UPDATE BINARY``` (D6)
  - Kirjoittaa tai ylikirjoittaa dataa "läpinäkyvään" tiedostoon.
- ```READ RECORD``` (B2)
  - Lukee yksittäisen tietueen rakenteellisesta tiedostosta, joka on enemmänkin tietokanta verrattuna äskeiseen "läpinäkyvään" tiedostoon.
- ```VERIFY``` (20)
  - Todentaa käyttäjän tai lukijan oikeudet, esimerkiksi PIN-koodin tarkistus.

Suluissa olevat heksadesimaaliluvut ovat komentojen tunnisteet.

### [Labratakki](https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h5-labratakki.md)

**Mininet komennot:**

- ```ryu-manager ryu.app.simple_switch_13``` - Käynnistää verkko-ohjaimet.


- ```sudo mn --topo single,3 --mac --switch ovsk --controller remote``` - Luo verkon topologian.

- ```xterm``` - Avaa xterm ikkunan, joka emuloi terminaali-ikkunaa.

Mininetillä voidaan simuloida verkkoja, joihin voidaan kohdistaa turvallisesti erilaisia hyökkäyksiä, kuten SSH-honeypottia, palvelunestohyökkäyksiä, ICMP spoofing, TCP session hijacking jne.

### [WiFi](https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h6-wifi.md)

**Airodump-ng:**

```sudo airodump-ng wlan0mon -w scan --manufacturer --wps --band abg```

- ```--manufacturer``` = Näyttää laitteen valmistajan.
- ```--wps``` = Näyttää WPS-tiedot, mikäli niitä on.
- ```--band``` = Määrittää kuunneltavat kaistat.

**Airodump monitoroinnin MAC-osoitekenttiä:**

- ```BSSID``` = Access pointin MAC-osoite.
- ```STATION``` = Access pointia etsivän laitteen MAC-osoite.

**MDK4:**

Työkalu, jota käytetään yleisten IEEE 802.11-protokollan haavoittuvuuksien hyväksikäyttöön. Raportissa tällä selvitettiin piilotetun access pointin **ESSID**. MDK4 käyttää sanalistoja.

**MDK4 esimerkkikomento:**

```mdk4 wlan0mon p -t F0:9F:C2:6A:88:26 -f ~/wifi-rockyou.txt```

**Aircrack-ng:**

Aircrack-ng on työkalu, jota käytetään WiFi-verkkojen salasanan murtamiseen.


Ensiksi ajetaan ```airodump-ng``` ja tallennetaan sen kaappaus. Sitten hyödynnetään sanalistoja ja tallennettua kaappausta ```aircrack-ng```:llä.

```aircrack-ng scan-psk-01.cap -w ~/rockyou-top100000.txt``` - Esimerkki tehtäväraportista.

## a) Etsi tai tuota esimerkkisignaali. Analysoi se valitsemallasi automaatiotyökalulla.


Etsin esimerkkisignaaleja netistä ja löysin Merbanan nimiseltä GitHub-käyttäjältä repositorion täynnä testisignaaleja. Latasin [rtl_433_tests](https://github.com/merbanan/rtl_433_tests)-repositoriosta Abarth 124-spiderin [signaalikaappauksen](https://github.com/merbanan/rtl_433_tests/blob/master/tests/124-spider/02_FR_2_433.92M_250k.cu8).

Siirryin ```/Downloads```-hakemistoon, johon latasin kaappauksen.

Avasin kaappauksen ```rtl_433```-työkalulla komennolla: ```rtl_433 -r 02_FR_2_433.92M_250k.cu8```

<img width="504" height="137" alt="image" src="https://github.com/user-attachments/assets/78187181-6c94-44d9-9624-4aa2df00f284" />

- Tyypin mukaan signaali tulee rengaspaineen valvontajärjestelmästä.
- Rengaspaine = 117 kilopascalia / 1,17 baria
- Renkaan lämpötila = 18 celciusta
- Keskitaajuus = 433,92 MHz
- Näytteenottotaajuus =  250kHz

Tiedostonimen mukaan kyse on todennäköisesti auton oikean eturenkaan rengaspainemittarista. 

Signaaleissa on myös mukana CHECKSUM, joka kertoo datan pysyneen kasassa ilman virheitä tiedonsiirrossa.

Sieppauksessa on kolmen viestin purske samalta ID:ltä, jotka tulevat alle sekuntin sisällä.

Löysin vielä [rtl_433 man-sivulta](https://manpages.debian.org/testing/rtl-433/rtl_433.1.en.html) parametrin, jolla voin selvittää modulaation, joten kokeilin sitä komennolla: ```rtl_433 -r 02_FR_2_433.92M_250k.cu8 -M level```

- ```-M level``` = Tulostaa modulaation, taajuuden, vastaanotetun signaalin voimakkuuden, signaali-kohinasuhteen ja kohinan metadatan.

<img width="500" height="182" alt="image" src="https://github.com/user-attachments/assets/1b75a927-ea4f-41cf-88fb-10eba84bc4e4" />

- Modulaatio = FSK (Frequency-shift keying), eli digitaalinen data on binäärimuodossa ykkösiä ja nollia ([LINK-PP 2025](https://resources.l-p.com/glossary/fsk-modulation-what-it-is-how-fsk-works-digital-communication))
- Taajuus 1 = 434.0 MHz
- Taajuus 2 = 433.9 Mhz
- Signaali-kohinasuhde = 27.4 dB - 28.2 dB
- Kohina = -27.4 dB - -28.2 dB
- Signaalin voimakkuus (RSSI) = 1.2 dB

Taajuus 1 ja 2 vahvistavat, että tiedostonimen metadata pitää paikkaansa. Ymmärtääkseni myös kohinan ja signaali-kohinasuhteen vastakkaiset tulokset kertovat, että signaali on erittäin hyvä ja tulokset pitävät paikkaansa.

Oli mielenkiintoista tutkia rtl_433:sella syvemmin sieppauksia.

## Lähteet

Debian Manpages 2026. rtl_433(1) — rtl-433 — Debian testing. Luettavissa: https://manpages.debian.org/testing/rtl-433/rtl_433.1.en.html

Karjalainen, J. 2026. h1-korva-netissa.md. GitHub. Luettavissa: https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h1-korva-netissa.md

Karjalainen, J. 2026. h2-nuuh.md. GitHub. Luettavissa: https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h2-nuuh.md

Karjalainen, J. 2026. h3-aaltoja-harjaamassa.md. GitHub. Luettavissa: https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h3-aaltoja-harjaamassa.md

Karjalainen, J. 2026. h4-NFC-ja-RFID.md. GitHub. Luettavissa: https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/edit/main/h4-NFC-ja-RFID.md

Karjalainen, J. 2026. h5-labratakki.md. GitHub. Luettavissa: https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h5-labratakki.md

Karjalainen, J. 2026. h6-wifi.md. GitHub. Luettavissa: https://github.com/Karjiss/verkkoon-tunkeutuminen-ja-tiedustelu/blob/main/h6-wifi.md

Karvinen, T. & Iso-Anttila, L. 2026. Verkkoon tunkeutuminen ja tiedustelu. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/

LINK-PP 16.9.2025. What is FSK Modulation and How Does It Work. Luettavissa: https://resources.l-p.com/glossary/fsk-modulation-what-it-is-how-fsk-works-digital-communication

merbanan. 2026. rtl_433_tests. GitHub. Luettavissa: https://github.com/merbanan/rtl_433_tests

merbanan 2026. 02_FR_2_433.92M_250k.cu8 (tests/124-spider). GitHub. Luettavissa: https://github.com/merbanan/rtl_433_tests/blob/master/tests/124-spider/02_FR_2_433.92M_250k.cu8

Radio-Amatööri-Wiki. 2006. Aallonpituus. Luettavissa: https://wiki.sral.fi/wiki/Aallonpituus
