## Release 16.10.2017

### New features

* Added business clients management screen.
  * Adding business client
  * Updating business client
  * Deleting business client, but no nice button, only back-end API endpoint
  * Filtering business clients by AXAPTA, nimi, tänav, asula, riik fields
* Parcel return screen
* Login screen for clients management screen

### Fixed bugs

* None

### Known bugs / Missing features

* "Tagasta toode" button doesn't send data to server and no XML is generated
* Changing the language
* Authentication unsecure over HTTP
* Unauthorized users can see all business client fields by monitoring network

### 2nd iteration promises / reality
1. Muudatuste nimekiri / done
2. Kõik vajalikud mock-up'id / done
3. Äriklientide andmemudel / not needed
4. Erakliendi vaade andmete sisestamiseks / done
5. Erakliendi andmete haldus / done
6. Ärikliendi andmete vaade / done
7. Ärikliendi andmete lisamise vaade / done
8. Ärikliendi andmete muutmine (kliendipoolne) / done
9. Ärikliendi andmete muutmine (back-end) / done
10. Ärikliendi andmete filtreerimine (kliendipoolne) / done
11. Ärikliendi andmete filtreerimine (back-end) / done
12. Back-End äriklientide saatmise päring / done
13. Tõlked EE, LV ja LT / EE is done, LV and LT is postponed to 3rd iteration
14. Eristada kliendi ja admin osapooled. / temporarily done, will be changed in the future
15. Bug'ide parandused / done
16. Numbrite valideerimine / done
17. CI on ülesse sätitud / done