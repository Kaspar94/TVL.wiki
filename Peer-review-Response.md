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

## Leitud bugid
1. Acceptence test 5. punkt on sama [#80](https://github.com/Kaspar94/TVL/issues/80)
2. "Kui kasutaja tahab eemaldada äriklienti, aga otsustab ümber, siis kaob ärikliendi muutmise vaatest nupp, millega saab kasutaja ilma muutmata akent sulgeda. " - Võetud arvesse [#81](https://github.com/Kaspar94/TVL/issues/81)
3. "Mitte-ASCII /businessClient/where?city= ei toimi, nt ä, ī 
	Ärikliendi otsingus ei tööta otsingingud ka ü-tähega." - Võetud arvesse [#84](https://github.com/Kaspar94/TVL/issues/84)
4. "Pealehel submit annab tagasi 200, aga {"status" : "error", "cause" : "null"}, pole näha,     kas see submit päriselt töötab, kas sisestatud asi saadetakse edasi. Eeldatavasti on see pärit https://github.com/Kaspar94/TVL/blob/iteration3/server/api/controllers/xmlController.js#L171 realt" - See ülekontroll.

## Installation test
"Mis võib tekitada takistusi on, et pealehel  https://github.com/Kaspar94/TVL/tree/iteration3 leidub juhend, mille järgimine annab 'ng' is not recognized as an internal or external command, operable program or batch file.
Selle asemel peaks seal olema viide https://github.com/Kaspar94/TVL/wiki/Local-Install-Guide lehele." - 4. iteratsioonis saab muudetud viide [#85](https://github.com/Kaspar94/TVL/issues/85)

## Lisamärkused
1. "Peale lisa nupule klikkimist ilmub modal, kus on vorm. Vormi pealkirjaks on “Äriklientide lisamine”, aga ma saan lisada ainult ühe ärikliendi korraga?" - [#63](https://github.com/Kaspar94/TVL/issues/63)
2. "Seejärel peale lisa nupule vajutamist ilmub veel üks modal, aga vana vormi kuvab ikka all. Kui popup on seal vajalik, siis võiks see olla rõhutatud ja mitte kuvada lisamise vormi all." - Kuvatakse iga vormil, et ei juhtuks olukorda, kus klient kogemata lisab/eemaldab ärikliendi.
3. "Kas kinnitamise primaarne nupp on “jah” (kasutaja lisab ärikliendi) või “ ei” (kasutaja ei lisa äriklienti). Enamasti on soovitud ikka lisamine. Primaarne nupp võiks olla paremal pool ja rõhutatud. Hetkel tõenäoliselt kasutaja vajutab “ei”, sest et ta ei mõtle läbi, mida ta teeb, ja kinnitab popup’e automaatselt, harjumusest. Kommenteeriksin samamoodi ka ärikliendi muutmise kohta." - Võetud arvesse [Link commitile](https://github.com/Kaspar94/TVL/commit/314fcf932be3b0c20c3356ef0c56c5ea24b3a533)
4. "Äriklientide halduse vaates ma muudaksin “Muuda” nupu ikooniks. Hetkel püüavad need väga palju tähelepanu. Kas eemärk on, et kui kasutaja tuleb sinna lehele, siis ta muudaks ärikliente? " - Jah, eesmärk ongi, et administraator saaks muuta ärikliente (kui soovib)
5. "Äriklientide otsingus vahetaksin “ban”-ikooni ära konkreetse nupu vastu, kus on tekst (nt Tühista). “Ban” ikoon ajaks kasutaja pigem segadusse. " - Kirjutab kasutusjuhendis selle funktsionaalsuse kohta [#60](https://github.com/Kaspar94/TVL/issues/60)
6. "Vormi väljades, kus saab valida riiki (nt “SAADETISE ÜLEANDMISE RIIK”), ma eemaldaks halli värvi ja jätaks lihtsalt valgeks. Sest et esimene mõte, kui sa näed vormis ühte halliks värvitud inputi valgete kõrval on, et seda välja muuta ei saa." Kirjutab kasutusjuhendis selle funktsionaalsuse kohta [#60](https://github.com/Kaspar94/TVL/issues/60)
7. "Otsingus, kuna riigid on fikseeritud, siis võiks olla otsingus ka dropdown. Sest et nt kui ma otsin “eesti”, siis ma ei leia midagi. " - Võetud arvesse [#86](https://github.com/Kaspar94/TVL/issues/86)
8. "Kui otsing ei anna ühtegi tulemust, siis võiks see kuvada ka vastavat teksti." - Nõustun, võetud arvesse [#87](https://github.com/Kaspar94/TVL/issues/87)
9. "Mille jaoks on vajalik ärikliendi id’d hiiglaslikus tabelis kuvada?" - Kuna ühe kliendi kohta võib max 3 rida olla, ID on unikaalne ja sellega saaks eristada ärikliente.
10. "Kuna omnival on ärikliente palju, siis ma võibolla mõtleks teha tabeli päise fikseerituks. Muidu kui kliente on rohkem kui 12, siis kaob tabeli päis ära." - See keerukam funktsionaalsus, 4. iteratsiooniks ei realiseeri.
11. "Sisselogimise vaatel võiksid olla näiteks sisse logimine vajutades klaviatuuril “enter” või modali sulgemine vajutades klahvi “esc”. " - Võetud arvesse [#88](https://github.com/Kaspar94/TVL/issues/88)
12. "Kui omniva saab päringu kätte, mis edasi saab?" - Nende süsteem teeb ülejäänud töö ära siis