
## käytössä olevat verkkoasetukset saadaan komennolla

ipconfig /all



## ip-osoitteen vapautus/uusinta

ipconfig /release

ipconfig /renew



ipconfig /all -> jos outo autoconfiguration (169.254 - alkuinen) ipv4-address, tietää, että ei verkkoyhteyttä


ping komento käyttää ICMP-protokollaa /internet control message protocol), jossa ei ole porttinumerointia
tästä syystä nat-palvelua käytettäessä vastausta ei välttämättä saada, koska nat-palvelin ohjaa vastaukset väärälle koneelle


## nslookup
Ottaa yhteyden määriteltyyn nimipalvelimeen. Seuraavassa esimerkissä kysytääb Rasekon web-palvelimen tietoja:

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

