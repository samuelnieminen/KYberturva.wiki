
## käytössä olevat verkkoasetukset saadaan komennolla

ipconfig /all



## ip-osoitteen vapautus/uusinta

ipconfig /release

ipconfig /renew



ipconfig /all -> jos outo autoconfiguration (169.254 - alkuinen) ipv4-address, tietää, että ei verkkoyhteyttä


ping komento käyttää ICMP-protokollaa /internet control message protocol), jossa ei ole porttinumerointia
tästä syystä nat-palvelua käytettäessä vastausta ei välttämättä saada, koska nat-palvelin ohjaa vastaukset väärälle koneelle