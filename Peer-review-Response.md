[Link to Peer Review](https://docs.google.com/document/d/1_bJkcvlcc12gUV7ZokkaYT0Tzc202WOtyC7mGkb0yog/edit)

## Code review: 
1. "Toodete tagastamise leht pole kasutatav mobiilis, sest HTML koodis on kasutatud bootstrapi klasse col-4. Selle asemel soovitaksin kasutada col-sm-12 (see muudab antud vormi mobiilis täislaiuseks).Tahvelarvutite jaoks kasutada klassi col-md-8 (näiteks) ja suurte ekraanide jaoks col-lg-4. Neid bootstrapi klasse on veel teisigi erinevate ekraanisuuruste jaoks. Ainult col-4 kasutamist ma ei usaldaks." -  [#76](https://github.com/Kaspar94/TVL/issues/76)
2. "HTML’is on ilusam kasutada offsete. Selle asemel et teha kolm rida: <div class=”col-4”></div><div class=”col-4”></div><div class=”col-4”></div> Võiks kasutada bootstrapi klassi offset ja siis ei peaks tegema tühju div’e."- Koodile lisatud juurde nupp, pole vajadust _offset_'i jaoks nüüd.
3. "Failis user-form.component.html. Rida 29. Üleliigne kood: let indx = index ,
ei kasutata kuskil." - [#63](https://github.com/Kaspar94/TVL/issues/63)
4. "Failis user-form component.ts on funktsioon trimWhitespace (read 118-127). Tühikud eemaldatakse while tsüklis ja siis eraldi tsüklis ka - märgid. Selle asemel kasutaksin regexit. " - [#63](https://github.com/Kaspar94/TVL/issues/63)
5. "Success.component.html failis poleks vaja formi, sest pole ühtegi input välja. Ma piirduks ainult nupuga, kus on sees (click) = “returnAgain()”." - [#63](https://github.com/Kaspar94/TVL/issues/63)
6. "Header.component.ts failis on joonistatud funktsioonis ngAfterViewInit() kolmurk, mis illustreerib headerit. Kuna tegemist on lihtsa kolmurgaga, siis lihtsam ja vähem ressursikulukam on teha seda nt css’iga. Kood komponendis lühem." -
 [Parandatud link](https://github.com/Kaspar94/TVL/commit/1bca5fcdb06a2e8c2ce98db9cff9456f06efb7c5)
7. Kliendi info hoidmine failis (/server/api/data/) võib rakenduse jõudlust piirata. - Klient ei soovinud andmebaasi ja see lahenduse sobis neile. Kliente peaks maksimaalselt tulema kuskil 100 kandis, see ei tee erilist vahet jõudluse osas.
8. "https://github.com/Kaspar94/TVL/blob/iteration3/server/api/controllers/xmlController.js#L79 saada 400/500, aga mitte 404
Pigem 500 https://github.com/Kaspar94/TVL/blob/iteration3/server/api/controllers/xmlController.js#L151" - [#83](https://github.com/Kaspar94/TVL/issues/83)
9. "Nupud ei näe nuppude moodi välja: hiir ei muutu. Lisaksin selle jaoks lihtsa klassi css’i, mis muudab kursori sobivaks." - [#63](https://github.com/Kaspar94/TVL/issues/63)

## Acceptance test
1. "TVL-UC5 - Kasutaja tagastab uue paki - Kasutusjuht pole hetkel täiesti töökorras, sest nagu kirjas punktis 2, süsteem viib küll tagasi lehele, kuid väljad pole täidetud eelnevalt sisestatud andmetega. Sellist bug’i pole ka kusagil mainitud. " - Võetud arvesse [#77](https://github.com/Kaspar94/TVL/issues/77)
2. "TVL-UC1 - Tagastuse vormistamine, TVL-EV2 erandvoog, punkt b - “Süsteem annab kasutajale teada, et e-mail/mobiilinumber on sisestamata.” - Hetkel annab süsteem kasutajale teada, “Ebaõnnestus! Mobiilinumber ei vasta nõutele.”, mis peaks hoopis tulema TVL-EV4 erandvoo raames." - Võetud arvesse [#78](https://github.com/Kaspar94/TVL/issues/78)
3. "TVL-UC2 - Kasutaja siseneb äriklientide haldusesse, erandvoog TVL-EV1, punkt f - “Süsteem annab kasutajale teada, et sisenemisandmed on valed.” - Süsteem ei anna kasutajale midagi teada." - Võetud arvesse [#79](https://github.com/Kaspar94/TVL/issues/79)
4. "TVL-UC3 - Kasutaja muudab ärikliendi andmeid - Põhivoog ütleb, et muutmise protsessi läbimisel tuleb vajutada 3 korda “Muuda” nuppu, kuid tegelikult tuleb vajutada 2 korda. Üks kord nimekirjas ja teine kord muudatuste salvestamiseks. " - Võetud arvesse [#79](https://github.com/Kaspar94/TVL/issues/79) 
5. "TVL-UC3 - Kasutaja muudab ärikliendi andmeid - Erandvoog TVL-EV1 alusel risti vajutamisel väljade muutmise järel, taastab süsteem eelnevad andmed, kuid hetkel muudetakse andmed siiski, vaatamata sellele, et ei vajutata “Muuda” nuppu, et muudatused salvestada. (vaata bugi 1)" - Võetud arvesse [#80](https://github.com/Kaspar94/TVL/issues/80)
6. "Ülejäänud nõuded on korralikult täidetud." - Super!