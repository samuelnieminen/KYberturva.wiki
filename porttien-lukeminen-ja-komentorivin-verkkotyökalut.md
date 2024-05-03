
## käytössä olevat verkkoasetukset saadaan komennolla

ipconfig /all



## ip-osoitteen vapautus/uusinta

ipconfig /release

ipconfig /renew



ipconfig /all -> jos outo autoconfiguration (169.254 - alkuinen) ipv4-address, tietää, että ei verkkoyhteyttä


ping komento käyttää ICMP-protokollaa /internet control message protocol), jossa ei ole porttinumerointia
tästä syystä nat-palvelua käytettäessä vastausta ei välttämättä saada, koska nat-palvelin ohjaa vastaukset väärälle koneelle


## nslookup
Ottaa yhteyden määriteltyyn nimipalvelimeen. Seuraavassa esimerkissä kysytään Rasekon web-palvelimen tietoja:

```
C:\Users\samuel.nieminen>nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> www.raseko.fi
Server:  DC1.starasoft.intra
Address:  10.66.0.2

Non-authoritative answer:
Name:    fi-rantala.seravo.com
Addresses:  2a01:4f9:4b:2349::2
          2a01:4f9:3a:14d9::2
          135.181.132.118
          135.181.140.230
Aliases:  www.raseko.fi
```

Vastaus saatiin oman nimipalvelimen välimuistista (non-autrhoritative asnwer). Vastauksesta selviää, että palvelimen todellinen nimi on`fi-rantala.seravo.com` ja että sillä on 2 IPv6-osoitetta ja 2 IPv4-osoitetta

## Reititysongelmien selvittäminen
Jos nimenselvityksessä ei ole ongelmia, lähdetään selvittämään, miksi yhteyttä ei voida muodostaa. Yleensä aloitetaan selvittämällä, kuinka pitkälle reititys toimii: Onko vika verkossa vai operaattorin verkossa tai kenties syvemmällä internetissä. Selvitys tehdään `tracert`-komennolla:

```
C:\Users\samuel.nieminen>tracert www.raseko.fi

Tracing route to fi-rantala.seravo.com [135.181.132.118]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.231.1
  2    <1 ms    <1 ms    <1 ms  192.168.66.1
  3    16 ms     1 ms     1 ms  62-183-143-129.co.dnainternet.fi [62.183.143.129]
  4     1 ms     1 ms     1 ms  rai1-sr21.net.dnaip.fi [62.78.100.209]
  5     5 ms     4 ms     4 ms  dna.ficix1.ficix.fi [193.110.226.20]
  6     7 ms     6 ms     7 ms  hetzner.ficix1.ficix.fi [193.110.226.44]
```

Taulukosta nähdään, että liikenne menee omalta reitittimeltä eli oletusyhdyskäytävältä (`192.168.231.1`) toiselle intranet-osoitteella varustetulle reitittimelle `192.168.66.1`ja sieltä operaattorin (DNA) reitittimelle. Reitittimet, joiden nimessä on `ficix.fi`ovat eri operaattoreiden verkkoja yhdistäviä reitittimiä. FICIX on lyhenne sanoista **Finnish Commercial Internet Exchange**

Jos reititinselvitys katkeaa heti alkuunsa, vika on lähimmässä reitittimessä tai koneen IP-asetuksissa. Omat asetukset tarkistetaan `ipconfig`-komennolla. Jos reitittimen IP-osoite (default gateway) on oikein, selvitetään onko se käynnissä ja verkossa.Sen voi tehdä esim. PING-komennolla. Jos kaapeli on irti tai reititin ei ile päällä sen MAC-osoitetta ei löydy ARP-välimuistista. ASian voi tarkistaa `arp -a`-komennolla. Se antaa seuraavan taulukon:

```
Interface: 192.168.231.107 --- 0xd
  Internet Address      Physical Address      Type
  192.168.231.1         c8-cb-b8-de-6b-00     dynamic
  192.168.231.100       9c-7b-ef-43-c9-13     dynamic
  192.168.231.102       84-a9-3e-8c-24-89     dynamic
  192.168.231.103       84-a9-3e-8c-24-c1     dynamic
  192.168.231.104       84-a9-3e-8c-24-92     dynamic
  192.168.231.105       84-a9-3e-8c-24-9b     dynamic
  192.168.231.106       84-a9-3e-8c-21-16     dynamic
  192.168.231.108       84-a9-3e-8c-24-26     dynamic
  192.168.231.109       84-a9-3e-8c-1f-61     dynamic
  192.168.231.110       84-a9-3e-8c-24-70     dynamic
```

Taulukosta nähdään, että `192.168.231.1`on ilmoittanut MAC-osoitteekseen `c8-cb-b8-de-6b-00`, joten kaapeli on kiinni ja laitteen virrat ovat päällä.

Virhe voi olla koneen reititystaulussa. sen sisältö selvitetään seuraavaksi `route print`-komennolla, joka antaa seuraavan vastauksen:

```
IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0    192.168.231.1  192.168.231.107     25
```

Reititystaulun ensimmäinen rivi kertoo, että kaikkien listaamattomien verkkojen liikenne ohjataan reitittimen `192.168.231.1` kautta ja että verkkokortille `192.168.231.100` on siihen suhteellisen nopea yhteys (metric 25).

:warning: Tämä ns.kustannus (Metric) vaihtelee eri käyttöjärjestelmissä. Nykyisessä Windowsin reititystaulussa suuremmat numerot tarjoittavat parempaa nopeutta. Monissa muissa järjestelmissä pieni numero merkitsee nopeampaa yhteyttä ja 255 tarkoittaa saavuttamatonta verkkoa eli katkennutta yhteyttä. Uusimmissa Windows-versioissa kustannukset kuvaavat verkon nopeutta linkin nopeudella, loikkien määrällä tai aikaviiveellä mitattuna.

Seuraavaksi selvitetään, onko palomuurissa virheellinen sääntö, joka estää yhteyden muodostamisen.


