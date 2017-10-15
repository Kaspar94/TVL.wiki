CI jaoks kasutame Jenkinsit (pilt 1).
Iga kord kui giti pushitakse commit (pilt 2), saab jenkins POST päringu (läbi [ngrok](https://ngrok.com/) tunneli, kuna port 8081 suletud, pilt 3.), uuendab serveris faile ning teeb buildi (pilt 4), mille sisu on scriptis (pilt 5). 

## 1.
![](https://i.imgur.com/aLEtbeZ.png)
## 2.
![](https://i.imgur.com/WN0pg3U.png)
## 3.
![](https://i.imgur.com/DgNhjzI.png)
## 4.
![](https://i.imgur.com/MgnD7HH.png)
## 5.
![](https://i.imgur.com/UGGZSB6.png)