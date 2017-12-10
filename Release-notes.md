# Release 11.12.2017

### Uued _feature_'id
 * Filtrite kastile on lisatud fikseeritud valik riikid osas [#86](https://github.com/Kaspar94/TVL/issues/86)
 * Võimalus HTTPS'ile pealepanekuks(kui sertifikaadid ja võti olemas) [#70](https://github.com/Kaspar94/TVL/issues/70)
 * Äriklientide halduses on muutmise/lisamise jaoks lisatud sulgemisnupp vormidele [#81](https://github.com/Kaspar94/TVL/issues/81)
 * Küsitakse kinnitust iga kriitilisema operatsiooni kohta [#68](https://github.com/Kaspar94/TVL/issues/68)
### Muudatused
 * Modaalaknaid saab sulgeda nüüd "ESC" nupuga lisaks.[#88](https://github.com/Kaspar94/TVL/issues/88)
 * Tühja ärikliendi filtreerimise puhul kuvatakse teksti [#87](https://github.com/Kaspar94/TVL/issues/87)
 * Rakendus töötab nüüd ka Internet Explorer'is [#73](https://github.com/Kaspar94/TVL/issues/73)
 * Optimiseeritud päringu maht tavakasutajale [#71](https://github.com/Kaspar94/TVL/issues/71)
 * Väiksemate seadmete jaoks korrastatud vorm [#76](https://github.com/Kaspar94/TVL/issues/76)
### Parandatud kalad
 * Mitte-ASCII tähtedega probleem [#84](https://github.com/Kaspar94/TVL/issues/84)
 * Andmete muutmine taustal eemaldatud [#80](https://github.com/Kaspar94/TVL/issues/80)
 * Kasutajale teadatakse ebaõnnestunud sisselogimise puhul [#78](https://github.com/Kaspar94/TVL/issues/78)
 * Vormilt tagasitulles jätaks info meelde [#77](https://github.com/Kaspar94/TVL/issues/77)
 * Muutmisvorm ühtlustatud teiste vormidega [#74](https://github.com/Kaspar94/TVL/issues/74)

# Release 13.11.2017

### Uued _feature_'id

 * Tagastuse vormistus vaade
   * Andmete põhjal koostatakse xml fail, ning saadetakse omniva infosüsteemile [#37](https://github.com/Kaspar94/TVL/issues/37), [#62](https://github.com/Kaspar94/TVL/issues/62)
   * Email valideeritakse [#65](https://github.com/Kaspar94/TVL/issues/65)
   * Mobiilinumber valideeritakse [#66](https://github.com/Kaspar94/TVL/issues/66)
 * Keelte valik [#32](https://github.com/Kaspar94/TVL/issues/32)
   * Leedu tõlked [#23](https://github.com/Kaspar94/TVL/issues/23)
   * Läti tõlked [#22](https://github.com/Kaspar94/TVL/issues/22)
   * Inglise tõlked [#21](https://github.com/Kaspar94/TVL/issues/21)
   * Venekeelsed tõlked [#31] (https://github.com/Kaspar94/TVL/issues/31)
 * Urlist määrata keel [http://193.40.11.151/?lang=ru](http://193.40.11.151/?lang=ru) [#50](https://github.com/Kaspar94/TVL/issues/50)
 * Urlist üleandmise riik määratakse koos keelega [http://193.40.11.151/?lang=lt](http://193.40.11.151/?lang=lt), on üleandmise riik Läti, RU ja ENG puhul jääb tühjaks [#49](https://github.com/Kaspar94/TVL/issues/49) 
 * Ärikliendi nime kirjutades autocomplete [#28](https://github.com/Kaspar94/TVL/issues/28)
 * Ärikliendi kustutamise nupp [#56](https://github.com/Kaspar94/TVL/issues/56)

### Muudatused

 * Ärikliendi haldusesse mineku nupp tõstetud keelte menüüst eraldi menüüsse [#52](https://github.com/Kaspar94/TVL/issues/52)
 * Äriklientide halduses riikide valik list-view [#57](https://github.com/Kaspar94/TVL/issues/57)
 * Ominva taustavärvi muutus `#F04E23` -> `#FF6319` [#55](https://github.com/Kaspar94/TVL/issues/55)
 * Font muudetud [#54](https://github.com/Kaspar94/TVL/issues/54)

### Parandatud kalad

 * Vale login info sisestades näidatakse browseri basic auth login akent [#48](https://github.com/Kaspar94/TVL/issues/48)
 * Äriklientide valimine toimus indexi järgi, nüüd id järgi [#53](https://github.com/Kaspar94/TVL/issues/53)
 * Back-end filtreerimine liiga kitsas [#64](https://github.com/Kaspar94/TVL/issues/64)
 * Ärikliendi haldusest tagasitulemisel vale pealkiri [#61](https://github.com/Kaspar94/TVL/issues/61)
 * Eemaldada üleliigne businessClient'ite laadimine alguses [#67](https://github.com/Kaspar94/TVL/issues/67)

### Teadaolevad kalad / Puudulikud _feature_ id

 * Autentimine pole turvaline üle HTTP
 * Mittelubatud kasutajad saavad näha kõiki ärikliente network'i monitoorimisega

# Release 16.10.2017

### Uued _feature_'id

* Äriklientide haldus [#12](https://github.com/Kaspar94/TVL/issues/12)
  * Äriklientide lisamine [#13](https://github.com/Kaspar94/TVL/issues/13) [#14](https://github.com/Kaspar94/TVL/issues/14)
  * Äriklientide muutmine [#16](https://github.com/Kaspar94/TVL/issues/16) [#15](https://github.com/Kaspar94/TVL/issues/15)
  * Äriklientide kustutamine, pole _front-end_is realiseeritud veel, _back-end_ is on olemas
  * Äriklientide filtreerimine AXAPTA, nimi, tänav, asula, riik väljadega
* Tagastuse vormistamise lahenduse vaade [#10](https://github.com/Kaspar94/TVL/issues/10)
* Sisselogimise vaade [#13](https://github.com/Kaspar94/TVL/issues/13)
* Ärikliendid laetakse _back-end_ ist sisse [#19](https://github.com/Kaspar94/TVL/issues/19)

### Parandatud kalad

* Ühtegi

### Teadaolevad kalad / Puudulikud _feature_ id

* "Tagasta toode" nupp ei saa andmeid serverile ja XML ei genereerita
* Keelevahetus ei tööta
* Autentimine pole turvaline üle HTTP
* Mittelubatud kasutajad saavad näha kõiki ärikliente _network_ i monitoorimisega