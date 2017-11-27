# Peer review
**Infosüsteem perelepitusteenuse parendamiseks ja statistilise info kogumiseks**

## Code review
### Front-end
* There is no such thing as AngularJS 4 as it says in the project's README.md file.<br>
* The folder hierarchy uses two languages, should stick with one.<br>
* I can see that you use JHipster but you have not removed all the unnecessary files.<br>
* There are many translations files and none of them are used inside the project. It is not good practice to hard-code all your translations.<br>
* Polyfills are not activated, that can create projects with Internet Explorer.<br>
* I saw no clear building instructions for building it locally.<br>
* The responses you make with the back-end, the only time you use Basic Authentication is for logging in. You should also use Basic Authentication for every request that comes after logging in. Otherwise, the data can be accessed really easily.
* Why do you export login service from that folder if you could just put the login service in the same folder?
 Services can be called from any place you know. https://i.imgur.com/9zKSTUO.png
There’s also an issue when “burger” menu appears for smaller screen sizes, the username and sign out button disappears.

At `/juhtumid/<id>/seanss/seansi-lisamine` back button "Tagasi" leads to nowhere.

### Back-end

* No design issues, antipatters or inefficient code found, but one minor thing that `ut.tvp.backend.controller.UserController` password recovery and activation email contain hardcoded ip address. E.g. `http://193.40.11.125/kinnita/%s/%s`
* Bugs:
After following install instructions on Ubuntu 16.04 and doing`sudo -u backend psql tvp_db -f backend/scripts/add_initial_data.sql` command there is a bug when adding new entries. If adding new "Juhtum", "Lepitaja" or "Seanss" to "Juhtum" without other seanses, then in backend terminal error pops up. After clicking add button multiple times, the request goes through. After this adding new entry to that table works perfectly.

For example when adding new "Juhtum" for the first time with initial data:

Entering all fields correctly, pressing Save button first time:

    ERROR: duplicate key value violates unique constraint "pereliige_pk"
        Detail: Key (id)=(1) already exists.
    ...

Pressing Save button second time:

    ERROR: duplicate key value violates unique constraint "case_pk"
        Detail: Key (id)=(1) already exists.
    ...

Pressing it third time works. And when repeating adding new case, everything works first time when pressing Save button


## Installation test
As for the installation ease of use, everything was fairly easy to follow, but it doesn’t mean that there weren’t any issues involved.    

There was a case, where _npm install_ and _npm start_ failed because there was already a newer version of _node_ and _npm_ installed and some additional steps were needed to downgrade the existing versions.    

One more minor notice, line `sudo -u backend createdb tvp_db` should be inserted before `sudo -u backend psql tvp_db -c "ALTER USER backend WITH PASSWORD 'backend';"`. Also, how would one run the project locally on a Windows operating system.

## Acceptance test

Acceptance tests were done according to iteration 2 and 3 release notes.

**Autentimine**

* Kasutusjuht 14
   * _Kasutaja jätab ühe neist, kas parooli või emaili, sisestamata ja vajutab nuppu "Logi sisse"_ - Vastatakse "Kasutajanimi või parool vale!", kuid Kasutusjuht 14 on kirjas, et siis peaks vastama, et vastavad lahtrid tühjad.
   * _Kui tegemist on esmakordse logimisega, kuvatakse kasutajale parooli muutmise ankeet, ..._ - Esmakordne logimine tekib siis kui emailil saadetud lingile minna?

**Perelepitajad**

* Kasutusjuht 2
   * _Trigger: Kasutaja vajutab “Tagasi” nupule, sisestamine on pooleli._ - Tagasi vajutades ei ilmu kontroll akent
   * _Trigger: Kasutaja vajutab nupule “Salvesta”, mõned lahtrid on täitmata. - Täitmata lahtrite tõttu ei lõpetata andmete sisestamist ega kuvata perelepitajate nimekirja, vaid teatatakse kasutajale, et kõik lahtrid tuleb ära täita._ - Salvesta nupp on hoopis _disabled_

**Juhtumid**

* Kasutusjuht 1 
   * _Trigger: Kasutaja vajutab “Tagasi” nupule, sisestamine on pooleli._ - Tagasi vajutades ei ilmu kontroll akent
   * _Trigger: Kasutaja vajutab nupule “Salvesta”, mõned lahtrid on täitmata. - Täitmata lahtrite tõttu ei lõpetata andmete sisestamist ega kuvata perelepitajate nimekirja, vaid teatatakse kasutajale, et kõik lahtrid tuleb ära täita._ - Salvesta nupp on hoopis _disabled_

* Kasutusjuht 3
   * Sama mis eelmistel. Kuid "Tagasi" nupp ei vii kuskile.

* Release notes all "Omavalitsus saab lisada juhtumi.", Kasutusjuhtudes pole seda eraldi välja toodud. Ning `Kasutusjuht 1` all on `Kasutaja: koordinaator`, aga sammude juures on omavalitsus välja toodud `(omavalitsus näeb enda poolt lisatud juhtumeid)`.


Notes about the code:
* When adding a 'Juhtum', and the description field is filled. Then it does not allow to add a new description, neither does it tell you if something is wrong. https://i.imgur.com/CezJDIS.png
* The date choosing option should be formatted differently because, in the EU, people do not use mm/dd/yyyy system.
* You are making too many requests when going to different tabs. Also, some of your requests are returning a failure. https://i.imgur.com/gil2jiq.png
* You can hold variables inside service classes and import them from there, don't make a request every time a tab is pressed.


## Conclusion
There is still a lot to do with this project and because it has so much functionality, it should be done as soon as possible. Currently, there are many flaws in the code and the user-friendliness could be improved a lot. It seems that the code has been written lazily and there hasn't been a lot of attention to checking for flaws.