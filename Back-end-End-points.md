## businessClient
* **GET /businessClient** - Reads all businessClients
  * Response body: JSON list of businessclients
* **POST /businessClient** - Creates new businessClient
  * Request
    * Header: `Authorization` tag at header with basic auth
    * Body: JSON object
  * Response body: JSON of created businessClient
* **GET /businessClient/<id>** - Reads one business client
  * Response body: JSON of businessclient
* **PUT /businessClient/<id>** - Updates businessClient
  * Request
    * Header: `Authorization` tag at header with basic auth
    * Body: JSON object
  * Response body: JSON of updated businessClient
* **DELETE /businessClient/<id>** - Deletes a businesClient
  * Request
    * Header: `Authorization` tag at header with basic auth
  * Response body: `{"status": "success"}` or `{"status": "error", "cause": "id not found"}`
* **GET /businessClient/where?<attribute1=value1[&attributeN=valueN]>** - Reads and filters businessClients
  * Response body: JSON list of businessClients

# Other

* **GET /login** - A way to check if username and password are correct
  * Request
     * Header: `Authorization` tag at header with basic auth
  * Response body: JSON with users id and username