# h6 - WiFi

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


## a) [WiFiChallenge Lab](https://lab.wifichallenge.com/challenges) tehtävät

Käytin tehtävien teossa tarpeen hyödyksi walkthroughta ([r4ulcl 2023](https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/#01-what-is-the-channel-that-the-wifi-global-access-point-ap-is-currently-using)), sillä tämä oli itselle ensimmäinen kerta WiFi-verkko labroissa.

### Recon

**01. What is the channel that the wifi-global Access Point (AP) is currently using?**

Laitoin ensiksi WLAN-monitoroinnin päälle, kuten esimerkiksi Larin [luentokalvoissa](https://hhmoodle.haaga-helia.fi/pluginfile.php/5055846/mod_resource/content/1/01-WIFI.pdf) tehtiin komennolla: ```sudo airmon-ng start wlan0```

<img width="416" height="142" alt="image" src="https://github.com/user-attachments/assets/5a91155c-6e5a-46ec-a24d-42513b6da71e" />

Sitten aloitin kuuntelun ja tallensin kaappauksen komennolla: ```sudo airodump-ng wlan0mon -w scan --manufacturer```

<img width="530" height="238" alt="image" src="https://github.com/user-attachments/assets/bdd57c1d-a6b1-4ceb-ab3c-feec6961db7b" />

- Ei löytynyt kohdetta "wifi-global".

Tarkastelin [airodump-ng manuaalia](https://www.aircrack-ng.org/doku.php?id=airodump-ng) ja walkthrough:ta, jos sieltä löytyisi parametrit kohteen etsimiseen. Näiden perusteella päivitetty komento: ```sudo airodump-ng wlan0mon -w scan --manufacturer --wps --band abg```

```--manufacturer``` = Näyttää laitteen valmistajan.
```--wps``` = Näyttää WPS-tiedot, mikäli niitä on.
```--band``` = Määrittää kuunneltavat kaistat.

<img width="539" height="271" alt="image" src="https://github.com/user-attachments/assets/647de707-24f9-46da-a8e7-05c15fcd065d" />

- Päivitetyllä komennolla tuli huomattavasti enemmän tuloksia. Veikkaisin, että --band komennolla määritetyt kaistat mahdollisti tämän.

<img width="194" height="119" alt="image" src="https://github.com/user-attachments/assets/3a16a144-4e15-4174-9b30-e116ff43a637" />

- Naps!

**02. What is the MAC of the wifi-IT client?**

Huomasin, että wifi-IT näkyi aiemmin ajetussa kaappauksessa, joten ajoin uuden kappauksen pelkästään kanavalle "11" komennolla: ```sudo airodump-ng wlan0mon -w scan --manufacturer --wps -c11```

<img width="528" height="230" alt="image" src="https://github.com/user-attachments/assets/0a118156-f803-4046-8fb7-13541e12d84c" />

- ```BSSID``` = Access pointin MAC-osoite.
- ```STATION``` = Access pointia etsivän laitteen MAC-osoite.
- ```wifi-IT MAC``` = 10:F9:6F:AC:53:52

<img width="207" height="124" alt="image" src="https://github.com/user-attachments/assets/20cff10f-a61f-4c3e-94a5-4392da11f2fc" />

**03. What is the probe of 78:C1:A7:BF:72:46?**

Probet ovat airodumpin manuaalin mukaan clientin antamia verkon nimiä, joihin se pyrkii ottamaan yhteyttä.

Vastaus näkyykin aiemmassa kaappauksessa MAC-osoitteen "78:C1:A7:BF:72:46" Probes sarakkeessa.

Sen löytäisi myös kaappauksen csv-tiedostosta käyttäen grepiä. Etsin sen komennolla: ```grep "78:C1:A7:BF:72:46" scan-02.csv```

<img width="515" height="15" alt="image" src="https://github.com/user-attachments/assets/c55d2540-0804-4ff5-9cdd-099603c79532" />

- ```Flag``` = wifi-offices

<img width="202" height="129" alt="image" src="https://github.com/user-attachments/assets/a7e4f4cc-5c36-44b7-87a5-5c0908ac4346" />

**04. What is the ESSID of the hidden AP (mac F0:9F:C2:6A:88)?**

Tässä vaiheessa tarvitsin apua paljon läpikävelystä. Tässä käytettiin rockyou tekstitiedostoa, johon tehtiin prefix "wifi-".

Otin root-oikeudet käyttöön terminaalissa komennolla: ```sudo -i```

Muokattu rockyou.txt tehtiin komennolla: ```cat ~/rockyou-top100000.txt | awk '{print "wifi-" $1}' > ~/wifi-rockyou.txt```

<img width="361" height="104" alt="image" src="https://github.com/user-attachments/assets/ebcf6ac5-d9d9-4bd0-a1f9-31ae0980bd1d" />

Tätä muokattua rockyou-tiedostoa pystytään hyödyntämään mdk4-työkalulla, jota käytetään IEEE 802.11 protokollan yleisten haavoittuvuuksien hyväksikäyttöön ([mdk4 MAN](https://man.archlinux.org/man/extra/mdk4/mdk4.8.en)).

Ajoin komennot:
```
iwconfig wlan0mon channel 11
mdk4 wlan0mon p -t F0:9F:C2:6A:88:26 -f ~/wifi-rockyou.txt
```


<img width="290" height="122" alt="image" src="https://github.com/user-attachments/assets/a30b8a83-a464-4b20-8da5-99faece9e1d7" />

- Tulos tuli supernopeasti, mikä yllätti.
- ```Flag``` = wifi-free

<img width="201" height="119" alt="image" src="https://github.com/user-attachments/assets/ed15bbd4-84c1-4ff5-9c76-469efde2c05e" />

Halusin vielä tehdä parista eri osa-alueesta tehtäviä, joten jatkoin eteenpäin.

### OPN

**05. What is the flag in the hidden AP router behind default credentials?**

Käytin taas läpikävelyä, sillä en oikein tiennyt miten edetä.

Aloitin luomalla ```free.conf```-tiedoston, jota käytetään seuraavalla työkalulla, jotta voidaan yhdistää bashilla. Avasin tekstieditorin komennolla: ```nano free.conf``` ja syötin sinne seuraavat rivit:

```
network={
	ssid="wifi-free"
	key_mgmt=NONE
	scan_ssid=1
}
```

Sitten käytin työkalua ```wpa_supplicant```, joka on ymmärtääkseni WiFin suojaukseen ja todentamiseen käytettyö ohjelmisto.

Ajoin komennon: ```wpa_supplicant -Dnl80211 -iwlan2 -c free.conf```

<img width="320" height="24" alt="image" src="https://github.com/user-attachments/assets/ef6d738d-506b-4049-9929-996eb44d19b6" />

Avasin toisen terminaalin root-oikeuksilla ja syötin sinne komennon: ```dhclient wlan2 -v```

<img width="746" height="171" alt="image" src="https://github.com/user-attachments/assets/426f1e0b-d562-4b57-b3bb-b42477e5b8f4" />

Nyt on saatu IP-osoite, jonka syötin selaimeen:

<img width="284" height="289" alt="image" src="https://github.com/user-attachments/assets/018d323e-f5aa-4f69-b9c6-76c22ae2e6bd" />

Kokeilin syöttää tyypilliset käyttäjä/salasana -kombot, eli admin/admin:

<img width="280" height="209" alt="image" src="https://github.com/user-attachments/assets/bb1bebef-f57d-436a-8336-f2679cfd84b0" />

- Klassikkotempaus!


<img width="198" height="122" alt="image" src="https://github.com/user-attachments/assets/e0433323-2727-4473-99bd-d27eb098633b" />


### PSK

Jälleen joudun katsomaan walkthrough:ta, sillä työkalut eivät ole ihan vielä kovin tuttuja.

Aloitin verkon kaappauksen ja monitoroinnin komennolla: ```airodump-ng wlan0mon -w scan-psk -c 6 --wps```

Odotin hetken aikaa ja suljin monitoroinnin. Seuraavaksi tulisi käyttää ```aircrack-ng```-työkalua, jolla voidaan murtaa salasana. 

Ajoin ```aircrack-ng``` aikaisempaan kaappaukseen käyttäen rockyou-sanalistaa komennolla: ```aircrack-ng scan-psk-01.cap -w ~/rockyou-top100000.txt```

<img width="361" height="196" alt="image" src="https://github.com/user-attachments/assets/c85c2437-00a5-457b-95db-38320e00bfcc" />

<img width="345" height="260" alt="image" src="https://github.com/user-attachments/assets/fb4c3b5b-a4a0-4280-8ad4-420db2a0d388" />

- Ok wow.

<img width="196" height="117" alt="image" src="https://github.com/user-attachments/assets/9bc17ad0-956b-4c71-b018-c613234b62f2" />


## b) Opitut asiat

Opin Recon-osiossa analysoimaan WiFi-liikennettä ja filteröimään sitä tilanteen mukaan. Oli mielenkiintoista, miten erilaisilla parametreillä sai erittäin paljon tuloksia ja tietoa laitteista.  Recon-osion viimeisessä tehtävässä tehty piilotetun ESSID selvitys oli todella mielenkiintoista. En olisi uskonut sen olevan noinkin "yksinkertaista".

OPN-kohdassa tehtävässä 5 opin luomaan wpa_supplicant -työkalun konfigurointi-tiedostoja.

PSK-osion tehtävässä opin murtamaan ```wifi-mobile```-verkon PSK-avaimen käyttäen ```aircrack-ng```-työkalua ja rockyou sanalistoja. Se oli ehkä mielenkiintoisin tehtävä, sekä myös "pelottavin". En olisi uskonut, että esijaettujen avainten murto Wifi-verkoissa olisi noin helppoa, mikäli tuo on "yleinen" tapa.



## c) Miten suhtautumisesi WLanin turvallisuuteen muuttui sen jälkeen kun teit harjoitukset?

Suhtautumiseni muuttui paljon. Ajattelin ennen, että langattomien verkkojen kuuntelu ja murtautuminen olisi paljon hankalampaa. Tulen jatkossa suhtautumaan etenkin julkisiin WiFi-verkkoihin kriittisemmin ja pyrin olemaan käyttämättä niitä. Muutin jo heti kättelyssä salasanani erittäin hankaliksi, jottei niitä löytyisi ainakaan mistään rockyou-sanalistoista.

## Lähteet

Aircrack-ng s.a. airodump-ng. Luettavissa: https://www.aircrack-ng.org/doku.php?id=airodump-ng.

Arch Linux s.a. mdk4(8) — Arch manual pages. Luettavissa: https://man.archlinux.org/man/extra/mdk4/mdk4.8.en.

Iso-Anttila, L. s.a. 01-WIFI.pdf. Haaga-Helia Moodle. Luettavissa: https://hhmoodle.haaga-helia.fi/pluginfile.php/5055846/mod_resource/content/1/01-WIFI.pdf. Luettu: 29.11.2026.

Karvinen, T. & Iso-Anttila, L. 2026. Verkkoon tunkeutuminen ja tiedustelu. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/.

r4ulcl. 8.8.2023. Walkthrough WiFiChallenge Lab 2.0. Luettavissa: https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/#01-what-is-the-channel-that-the-wifi-global-access-point-ap-is-currently-using.

WiFiChallenge Lab s.a. Challenges. Luettavissa: https://lab.wifichallenge.com/challenges.
