## 1. kohtumine 13.09.2017 - 40 min

2 peamist kontaktisikut, kellega saab suhelda nii skype, kui ka meili teel jooksvalt.
Edaspidised kliendiga suhtlused hakkavadki toimuma peamiselt skype ning meili teel.
Klient saatis informatiivse dokumendi, mis sisaldas endas nii
funktsionaalseid kui ka mittefunktsionaalseid nõudeid. Viisime kliendi kurssi enda kogemustega,
ning tegime kindlaks, et oleme projektist õigesti aru saanud. Rääkisime üle 
tehnilised detailid, nõuded.

## 2. kohtumine 28.09.2017 - 15 min



## 3. kohtumine 09.10.2017 -  

* KUJUNDUS: Saadetise üleandmise riik peab enne saadetise kättesaajat olema
* Front-end funktsionaalsus: Vastavalt saadetise üleandmise riigile, näidata kliendile ainult saadetise kättesaajaid vastavalt kliendi saadetise üleandmise riigil (ehk vormi saadetise üleandmise riik =  ärikliendi saadetise üleandmise riik)
* KUJUNDUS: Omniva logo rohkem vasakule, algaks tekstidega samast kohast
* Ei pea eraldi validaatoreid kirjutama, valideerib Omniva süsteemi päringute vastuste järgi
* Teha eraldi vaade õnnestunud tagastuse korral, et hoida kliente tagasta toote nuppu spämmimisest
* Back-end funktsionaalsus: luua xml fail vastavalt struktuurile (küsida Omniva'lt abi kui ei suuda luua õigesti) ja serveri vastu päringute saatmise osas ka
* Mida uurida? Kas on vaja väga palju conf'i muuta kui paneb teise serveri peale rakenduse
* Back-end: muudab andmeid ja saadab andmeid vastavalt front-end vajadusele

## 4. kohtumine 18.10.2017 - 23 min

* Keelte valiku menüü asukoht võib jääda samaks
* Admini sisselogimise koha eraldi tõsta, nagu enne oli burgermenüü
* Paigaldus: Ei oska hetkel rääkida, tuleb kaasata nende IT tüübi (server tehakse ka kindlaks (linux/windows))
* Partnerkood, senderCD  testimiseks.
* XMLis returnee aadress igal riigil eraldi, võib olla _hard coded_
* Omniva veebisüsteemi urlid saadetakse
* XMLis service code on see mis äriklientide juures juba on
* Järgmine koosolek 1. november 13:00

## 5. kohtumine 01.11.2017 - 20 min

* näidatud keelevalik, burgermenüü, autocomplete
* kui mobiilinumber tühi, siis xml'is vastava välja tühjaks jätta
* ülessättiminine, tuleb ilmselt neil eraldi server
* minimaalse ekraani resolutsiooni nõuded, uuritakse, saadetakse meili teel.
* Üleandmise riik: kui uus riik lisatakse, siis ka toimiks.
* Teha variant, kus saaks laohooneid juurde lisada/ maha võtta ning süsteem muutuks vastavalt muudatustele

## 6. kohtumine 14.11.2017

* järgmisi koosolekuid ei tule, kiired küsimused saab vastatud emaili või skype kaudu
* ülespaneku jaoks oodatakse juhendit ( juhendi tegemise dokument tuleb Omniva poolt )
* validaatoritele lisada juurde Läti ja Leedu erandi tähed
* ärikliendi halduses lisada juurde prompt, mis küsiks kas kasutaja on kindel oma tegevustes
* äriklient soovis teada, kelle intellektuaalomand hakkab see kood olema peale üleandmist ( tulevikus edasiarendamise või autoriõiguste tõttu ei tekiks probleeme )
* ülespaneku ja testimisega hakkavad tegelema tiimist Back-End arendajad ehk siis Jaagup Kuhi ja Kaspar Kliimask
