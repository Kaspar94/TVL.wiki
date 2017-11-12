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
 * Urlist üleandmise riik määratakse koos keelega [http://193.40.11.151/?lang=lt](http://193.40.11.151/?lang=lt), on üleandmise riik Läti [#49](https://github.com/Kaspar94/TVL/issues/49) 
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

### Iteratsioon 3 lubadused / reaalsus ###
1. Muudatuste nimekiri / tehtud
2. Automaattestid / tehtud
3. Äriklientide soovituse autocomplete / tehtud
4. Back-End äriklientide päringu optimiseerimine / tehtud
5. API päringu esialgne versioon / tehtud
6. Tõlked RU ja EN / tehtud
7. Back-End testid / tehtud
8. Bug'ide parandused / tehtud
9. Keele valiku seade / tehtud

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

### 2.iteratsiooni lubadused / reaalsus
1. Muudatuste nimekiri / tehtud
2. Kõik vajalikud mock-up'id / tehtud
3. Äriklientide andmemudel / pole vajalik
4. Erakliendi vaade andmete sisestamiseks / tehtud
5. Erakliendi andmete haldus / tehtud
6. Ärikliendi andmete vaade / tehtud
7. Ärikliendi andmete lisamise vaade / tehtud
8. Ärikliendi andmete muutmine (kliendipoolne) / tehtud
9. Ärikliendi andmete muutmine (back-end) / tehtud
10. Ärikliendi andmete filtreerimine (kliendipoolne) / tehtud
11. Ärikliendi andmete filtreerimine (back-end) / tehtud
12. Back-End äriklientide saatmise päring / tehtud
13. Tõlked EE, LV ja LT / EE on tehtud, LV ja LT on lükatud järgmisse iteratsiooni
14. Eristada kliendi ja admin osapooled. / ajutiselt tehtud, muudab tulevikus
15. Bug'ide parandused / tehtud
16. Numbrite valideerimine / tehtud
17. CI on ülesse sätitud / tehtud