Automaat testid asuvad [/server/test](https://github.com/Kaspar94/TVL/tree/develop/server/test) kaustas. Testitakse kõik `businessClient` endpointid ja `xmlController` endpointe.

Testide tulemust on võimalik näha nii githubis commitide järel olevate linnukeste või ristidena
![Pilt linnukestest ja ristidest commitide järel](https://i.imgur.com/xm3RZlG.png)

Või saab näha [jenkinsis](http://71b6d0c1.ngrok.io/job/TVL/96/testReport/)

Testide käivitamiseks tuleb jooksutada server kaustas `npm test`
![npm test käsu output konsoolis](https://i.imgur.com/kQ4aGHy.png)