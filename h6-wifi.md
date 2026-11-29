<img width="416" height="142" alt="image" src="https://github.com/user-attachments/assets/1ed88d92-f6b2-4b59-ac90-18b24cf8e39e" /># h6 - WiFi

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




## b) Opitut asiat

## c) Miten suhtautumisesi WLanin turvallisuuteen muuttui sen jälkeen kun teit harjoitukset?
