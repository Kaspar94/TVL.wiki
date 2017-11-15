# Running application locally

1. Download [Node.js](https://nodejs.org/en/) (LTS)
2. Clone git repository `git clone https://github.com/Kaspar94/TVL.git`
3. Go to project folder `cd TVL`
4. Install front-end dependencies `npm install`
5. Build front-end app `npm run build`
6. Go to server folder `cd server`
7. Install server dependencies `npm install`
8. Create file `password.json` at `./TVL/server/api/data/`, and fill it with `{"username" : "", "password" : ""}`. This is used by `xmlController` to authenticate itself at Omniva infosystems. Command on Ubuntu for lazy people `echo "{\"username\" : \"\", \"password\" : \"\"}" > api/data/password.json` 
8. Launch server `node server.js`
9. Open browser and type `localhost`