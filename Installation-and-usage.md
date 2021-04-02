## Installation

### npm

```bash
npm install ecovacs-deebot
```

### GitHub

```bash
git clone https://github.com/mrbungle64/ecovacs-deebot.js.git
cd ecovacs-deebot.js
npm install
```

## Usage

To get started, you'll need to have already set up an Ecovacs account using your smartphone.

Connecting to your vacuum is performed in two steps:
1. Connect to the HTTP API and retrieve the devices connected to your account
2. Connect to the XMPP server to send and receive messages to/from your vacuum

Once you have your account setup, step one is to log in:
```javascript
const ecovacsDeebot = require('ecovacs-deebot')
	, EcoVacsAPI = ecovacsDeebot.EcoVacsAPI
	, VacBot = ecovacsDeebot.VacBot;

// You need to provide a device ID uniquely identifying the
// machine you're using to connect, the country you're in
// (which you can for example retrieve from http://ipinfo.io/json).
// The module exports a countries object which contains a mapping 
// between country codes and continent codes. If it doesn't appear
// to work for your continent, try "ww", their world-wide catchall.
let api = new EcoVacsAPI(device_id, country, continent);

// The account_id is your Ecovacs username.
// The password_hash is an md5 hash of your Ecovacs password.
api.connect(account_id, password_hash).then(() => {
	console.log("Connected!");
}).catch((e) => {
	// The Ecovacs API endpoint is not very stable, so
	// connecting fails randomly from time to time
	console.error("Failure in connecting!");
});
```

This logs you in through the HTTP API and retrieves the required
access tokens from the server side. This allows you to requests
the devices linked to your account to prepare connectivity to your
vacuum.

```javascript
api.devices().then((devices) => {
	console.log("Devices:", JSON.stringify(devices));
	
	let vacuum = devices[0]; // Selects the first vacuum from your account
	let vacbot = api.getVacBot(api.uid, EcoVacsAPI.REALM, api.resource, api.user_access_token, vacuum, continent);
	vacbot.on("ready", (event) => {
		console.log("Vacbot ready");
	});
});
```

This connects to your vacuum. Once the session has started the bot will fire a 'ready' event. At this point you can request information from your vacuum or send actions to it.

There are [[shortcut functions]] available to run actions on your bot.

## Example
A simple usage might go something like this:

```javascript
const ecovacsDeebot = require('ecovacs-deebot')
	, EcoVacsAPI = ecovacsDeebot.EcoVacsAPI
	, VacBot = ecovacsDeebot.VacBot
	, nodeMachineId = require('node-machine-id')
	, http = require('http')
	, countries = ecovacsDeebot.countries;

let account_id = "email@domain.com"
	, password = "a1b2c3d4"
	, password_hash = EcoVacsAPI.md5(password)
	, device_id = EcoVacsAPI.md5(nodeMachineId.machineIdSync())
	, country = null
	, continent = null;
  
httpGetJson('http://ipinfo.io/json').then((json) => {
	country = json['country'].toLowerCase();
	continent = countries[country.toUpperCase()].continent.toLowerCase();
	
	let api = new EcoVacsAPI(device_id, country, continent);
	
	api.connect(account_id, password_hash).then(() => {
		api.devices().then((devices) => {
			let vacuum = devices[0];
			let vacbot = api.getVacBot(api.uid, EcoVacsAPI.REALM, api.resource, api.user_access_token, vacuum, continent);
			vacbot.on("ready", (event) => {
				vacbot.run("BatteryState");
				vacbot.run("Clean");
				setTimeout(() => {
					vacbot.run("Stop");
					vacbot.run("Charge");
				}, 60000);
				
				vacbot.on("BatteryInfo", (battery) => {
					console.log("Battery level: " + Math.round(battery));
				});
            			vacbot.on('CleanReport', (value) => {
                			console.log("Clean status: " + value);
            			});
            			vacbot.on('ChargeState', (value) => {
                			console.log("Charge status: " + value);
            			});
			});
			vacbot.connect();
		});
	}).catch((e) => {
		console.error("Failure in connecting!");
	});
});

function httpGetJson(url) {
	return new Promise((resolve, reject) => {
		http.get(url, (res) => {
			res.setEncoding('utf8');
			let rawData = '';
			res.on('data', (chunk) => { rawData += chunk; });
			res.on('end', function(){
				try {
					const json = JSON.parse(rawData);
					resolve(json);
				} catch (e) {
					reject(e);
				}
			});
		}).on('error', (e) => {
			reject(e);
		});
	});
}
```