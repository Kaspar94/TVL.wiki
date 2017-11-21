``## businessClient
* **GET /businessClient** - Loeb kõik ärikliendid
  * Request
    * Header: `Authorization` tag at header with basic auth
  * Response body: JSON äriklientide massiiv
* **GET /businessClient/l** - Loeb kõik ärikliendid, kuid ainult väljadega: id, name, deliveryCountry
  * Response body: JSON äriklientide massiiv, väljadega: id, name, deliveryCountry
* **POST /businessClient** - loob uue ärikliendi
  * Request
    * Header: `Authorization` tag at header with basic auth
    * Body: JSON object
  * Response body: JSON uue ärikliendi andmetega
* **GET /businessClient/\<id\>** - Tagastab ühe ärikliendi
  * Request
    * Header: `Authorization` tag at header with basic auth
  * Response body: JSON äriklient
* **GET /businessClient/l/\<id\>** - Tagastab ühe ärikliendi, kuid ainult väljadega: id, name, deliveryCountry
  * Response body: JSON äriklient, väljadega: id, name, deliveryCountry
* **PUT /businessClient/\<id\>** - Uuendab äriklienti
  * Request
    * Header: `Authorization` tag at header with basic auth
    * Body: JSON äriklient
  * Response body: JSON uuendatud äriklient
* **DELETE /businessClient/\<id\>** - kustutab ärikliendi
  * Request
    * Header: `Authorization` tag at header with basic auth
  * Response body: `{"status": "success"}` or `{"status": "error", "cause": "id not found"}`
* **GET /businessClient/where?<attribute1=value1[&attributeN=valueN]>** - Loeb ja filtreerib ärikliente, kui value ees on `*`, siis otsitakse valuet ka sõnede seest. Näiteks: `/where?name=*omn` tagastab ka Omniva EE, Omniva LT, TestOmNaa jne
  * Request
    * Header: `Authorization` tag at header with basic auth
  * Response body: JSON äriklientide massiiv
* **GET /businessClient/l/where?<attribute1=value1[&attributeN=valueN]>** - sama nagu eelmine, aga saab filtreerida ainult, id, name ja deliveryCountry järgi.
  * Response body: JSON äriklientide massiiv, väljadega: id, name, deliveryCountry

## xmlController
* **GET /returnCountries** - Loetleb olemasolevad riigid
  * Response body: JSON olemasolevate riikide massiiv
* **PUT /return/client** - Saadab andmed front-endist back-endi XML faili koostamiseks
  * Request
    * Body: Tagastuse andmed
    * Response body: Boolean: True kui XML faili saatmine Omniva APIle onnestus, muidu False

# Muud

* **GET /login** - Kontrollib kas kasutajanimi ja parool sobivad
  * Request
     * Header: `Authorization` tag at header with basic auth
  * Response body: JSON kasutaja id ja kasutajanimega