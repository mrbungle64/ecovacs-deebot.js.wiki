# Installation

```bash
git clone https://github.com/mrbungle64/ecovacs-deebot.js.git
cd ecovacs-deebot.js
npm install
cd example
```

## Files

* app.js (deprecated)
* **app2.js**

## Setup

Add your Ecovacs account information to **app2.js** file

* email / Ecovacs ID
* password
* [country code](https://github.com/mrbungle64/ecovacs-deebot.js/blob/master/countries.js)

```javascript
const account_id = "email@domain.com";
const password = "a1b2c3d4";
const countrycode = 'DE';
```