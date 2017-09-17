# Projekti visioon #

### Praeguse olukorra kirjeldus (Viide: <a href="https://courses.cs.ut.ee/MTAT.03.138/2017_fall/uploads/Main/TagastusteVormistamiseLahendus.pdf">Projekti püstitus</a> ) ###

Ärikliendid kasutavad kaupade tarnimiseks erinevaid transpordivõrgustikke. Hetkel saab Omniva kaudu
tagastada kaupu müüjale tasuta ainult juhul, kui algne kaup on saadud läbi Omniva võrgustiku ja klient
teab, kas tagastuskoodi või algse saadetise numbrit. Kui klient on kauba saanud läbi mõne muu võrgustiku,
siis hetkel on võimalik kaupa tagastada läbi Omniva ainult tasudes transpordikulu.

### Miks on vaja tänast lahendust muuta? (Viide: <a href="https://courses.cs.ut.ee/MTAT.03.138/2017_fall/uploads/Main/TagastusteVormistamiseLahendus.pdf">Projekti püstitus</a> ) ###

Tänane lahendus ei ole kliendisõbralik. Antud arendus looks Omnivale teenuse mida kliendid vajavad ning
looks seeläbi konkurentsieelise. Antud lahendus tooks kaasa:
* Lisamüügi võimaluse, saaksime suunata rohkem saadetisi Omniva võrgustikku
* Erakliendile mugavama võimaluse tagastada kaupu läbi ühtse lahenduse

### Mida soovitakse arendada, tuleviku vaade? (Viide: <a href="https://courses.cs.ut.ee/MTAT.03.138/2017_fall/uploads/Main/TagastusteVormistamiseLahendus.pdf">Projekti püstitus</a> ) ###

Soov on tekitada Omniva kodulehele lihtne lahendus, kus eraklient saaks valida ärikliendi, kellele ta kaupa
tagastada soovib, sisestada oma andmed ning saada vastu pakikoodi SMS ja/või aadresskaardi e-maili teel,
mille alusel ta saaks kauba Omnivale üle anda. Ärikliente peab olema võimalik Omniva poolt jooksvalt
valikusse lisada, neid sealt eemaldada ja nende andmeid muuta.

### Kes hakkab süsteemi kasutama? ###

Süsteemi hakkavad kasutama kliendid, kes tahavad tagastada saadetist läbi Omniva võrgustiku. Selle jaoks on olemas Omnival andmed äriklientidest, kellele saadetakse Omniva pakiteenuse kaudu saadetis tagasi. 

### Missugune süsteem hakkab TVL olema? ###

TVL süsteem hakkab olema veebirakendus, millel on ka API funktsionaalsus. ( Omniva andmebaasile andmete saatmiseks )

### Kliendi poolt saadetud skeem, kuidas hakkaks välja nägema rakenduse _workflow_ ###

<img src="https://image.ibb.co/jPJFw5/WINWORD_2017_09_17_16_42_54.png">
