# Installation

```bash
git clone https://github.com/mrbungle64/ecovacs-deebot.js.git
cd ecovacs-deebot.js
npm install
```

## Files

* `app.js`: (basic functions)
* `app2.js` (standard functions)
* `mapInfos.js` (map related functions)
* `mapDataObject.js` (map data object only, incl. map image)
* `mapInfosYeedi.js` (map related functions for yeedi models)
* `airPurifier.js` (AIRBOT Z1 functions)
* `dumpIncomingMessages.js` (Output of incoming messages)

## Setup

Copy the `settings.js.example` file to the parent folder of the working directory
and then rename it to `deebotExampleSettings.js`.

```bash
cp example/settings.js.example ./../deebotExampleSettings.js
```

Add your Ecovacs account information to this file
```js
exports.ACCOUNT_ID = 'email@domain.com';
exports.PASSWORD = 'a1b2c3d4';
```

Check also the country code and device number:

```js
exports.COUNTRY_CODE = 'DE';
exports.DEVICE_NUMBER = 0; // 0 = first device, 1 = second device etc.
exports.AUTH_DOMAIN = ''; // Can be left blank for Ecovacs - 'yeedi.com' for yeedi devices
```

## Usage

```bash
cd example
node ./app2.js
```

### Debug output

```bash
cd example
NODE_ENV=dev node ./dumpIncomingMessages.js
```