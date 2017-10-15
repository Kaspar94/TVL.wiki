# Funktsionaalsed nõuded

[Use Case'id](https://docs.google.com/document/d/1sNVVqUFSCv9tAdmEsl8dLFeRrheP44QRhMVor50Cnaw/edit)

Omniva tagastuse vormistamise lahenduse arendamiseks, vastavalt nõuete dokumendile - [tagastuslahenduse-nouded.docx](https://www.docdroid.net/aiCX8pw/tagastuslahenduse-nouded.docx) , on kehtestatud järgnevad funktsionaalsed nõuded:

## 1. Kasutajaliidese nõuded saadetise tagastamiseks

Saadetis - tagastatav pakk.  
Klient - saadetise tagastaja.  
Ettevõte - saadetise kättesaaja.

**1. Saadetise tagastamise vorm peab antud järjekorras sisaldama välju:**
   1. Saadetise üleandmise riik
   2. Ettevõte
   3. Kliendi nimi
   4. Kliendi mobiilinumber
   5. Kliendi e-mail

**2. Klient on saadetise tagastamiseks kohustatud täitma väljad: 1.1.1, 1.1.2, 1.1.3 ja omal valikul 1.1.4 või 1.1.5.** 

**3. Väli 1.1.1 - ettevõtted on kuvatud rippmenüüs, kust klient saab valida, kellele saadetist tagastada.**
	
**4. Väli 1.1.2 - saadetise üleandmise riigid on kuvatud rippmenüüs, kust klient saab valida, millises riigis saadetist Omnivale üle anda.**

**5. Väli 1.1.3 - klient saab sisestada oma täisnime.**
	
**6. Väli 1.1.4 - klient saab sisestada oma mobiilinumbri.**
	
**7. Väli 1.1.5 - klient saab sisestada oma e-maili aadressi.**

**8. Vormi lõpus peab olema nupp, mida vajutades, vormi andmed saadetakse ja salvestatakse vastavalt punktile 2.3 ning valideeritakse vastavalt punktidele 2.4, 2.5, 2.6.**

**9. Kui punkt 1.8 õnnestus, siis tuleb kliendile kuvada vastav teade ning nupp, mis võimaldab tagastada saadetist samade andmetega uuesti.**

**10. Rakenduse sulgemiseks peab olema kliendile alati kuvatud vastav nupp.**

## 2. Süsteemi nõuded

Äriklient - ettevõte, kellele klient saab saadetist tagastada

**1. Iga valikus oleva ärikliendi kohta on vaja hoida järgnevaid andmeid:**

   1. Kliendi AXAPTA kood
   2. Kliendi nimi
   3. Kliendi aadress (tänav-maja)
   4. Kliendi aadress (asula)
   5. Kliendi aadress (sihtnumber)
   6. Kliendi aadress (riik)
   7. Saadetise üleandmise riik
   8. Teenuse kood

Ühel ärikliendil võib olla süsteemis maksimaalselt kolm aadressi komplekti. Üks iga üleandmise riigi kohta.
	
**2. Globaalselt on vaja hoida iga riigi kohta eraldi (EE, LV, LT) järgnevaid andmeid:**

  1. Kliendi aadress (tänav-maja)
  2. Kliendi aadress (asula)
  3. Kliendi aadress (sihtnumber)
  4. Kliendi aadress (riik)

**3. Andmete salvestamisel tuleb koostada Omnivaga kokkulepitud formaadis XML-fail ning seejärel saata see Omniva süsteemile läbi API.**

**4. Kui klient on täitnud mobiiltelefoni numbri ja see valideerub, siis tuleb punktis 2.3 mainitud XML-failis saadetisele lisada lisateenus GN.**

**5. Kui klient on täitnud e-maili aadressi ja see valideerub, siis tuleb punktis 2.3 mainitud XML-failis saadetisele lisada lisateenus GM.**

**6. Valideeruvad ainult Eesti, Läti ja Leedu mobiilinumbrid ning õiges formaadis e-mail aadressid.**

**7. Rakendus on kättesaadav kõigile kasutajatele Omniva veebilehelt.**

**8. Saadetise üleandmise riik peab olema vaikimisi täidetud selle riigiga, kust klient rakendusse saabus.**