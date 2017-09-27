# Funktsionaalsed nõuded #

Kliendi poolt (Omniva) on saadetud TVL arendustiimile süsteemi nõuded.

### 1. Kasutajaliidesele (kliendi) nõuded ( Viide: <a href="http://docdro.id/aiCX8pw">Nõuded</a> ) ###

1. Väli 1. Klient saab ettevõttete rippmenüüst valida, kellele ta soovib saadetist tagastada. Rippmenüü. Kohustuslik.
2. Väli 2. Klient üleandmise riigi rippmenüüst saadetise üleandmise riigi. Kohustuslik. Rippmenüü.
3. Väli 3. Klient sisestab oma nime. Kohustuslik.
4. Väli 4. Klient sisestab oma mobiiltelefoni numbri (kohustuslik, kui e-mail on puudu või ei ole valiidne).
5. Väli 5. Klient sisestab oma e-maili aadressi (kohustuslik, kui mobiil on puudu või ei ole valiidne).
6. Nupp 1. Klient saab andmed salvestada ning saata.
7. Nupp 2. Klient saab teha uue saadetise samade andmetega peale õnnestunud paki tagastust ( õnnestunud paki tagastus on tagastus, kus süsteem on kõik vajalikud andmed ära valideerinud ja tagastanud sellekohase vastuse ) ( NB! nupp on näha ainult juhul, kui eelmise saadetise andmete saatmine õnnestus).
8. Nupp 3. Klient saab rakenduse sulgeda.

### 2. Süsteemi nõuded ( Viide: <a href="http://docdro.id/aiCX8pw">Nõuded</a> ) ###

1. Iga valikus oleva (Omniva kliendi kellele kliendi klient saab tagatada) kliendi kohta on vaja hoida järgmisi andmeid:
	* Kliendi AXAPTA kood
	* Kliendi nimi
	* Kliendi aadress (tänav-maja)
	* Kliendi aadress (asula)
	* Kliendi aadress (sihtnumber)
	* Kliendi aadress (riik)
	* Saadetise üleandmise riik
	* Teenuse kood

   Ühe kliendikoodi kohta võib tulla max. 3 aadressi komplekti(1 iga saadetise üleandmise riigi kohta).

2. Globaalselt on vaja hoida järgmiseid andmeid:
   Allolevad andmed on iga riigi kohta eraldi (EE,LV,LT):
	* Saatja aadress (tänav-maja)
	* Saatja aadress (asula)
	* Saatja aadress (sihtnumber)
	* Saatja aadress (riik)

3. Andmete salvestamisel tuleb koostada XML fail kokkulepitud formaadis ja saata see Omniva süsteemile läbi API.
4. Kui klient on täitnud mobiiltelefoni numbri ja see valideerub, siis tuleb saadetavas XML-is saadetisele lisada lisateenus GN.
5. Kui klient on täitnud e-maili aadressi ja see valideerub, siis tuleb saadetisele XML-is lisada lisateenus GM.
6. Valideeruvad ainult Eesti, Läti ja Leedu mobiilinumbrid.
7. Rakendus on kättesaadav kõigile kasutajatele Omniva veebilehelt.
8. Saadetise üleandmise riik võiks olla vaikimisi täidetud selle riigiga, kust klient rakendusse saabus.