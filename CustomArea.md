# Usage

## Command

```js
vacbot.run("CustomArea", "start", map_position, cleanings);
```

### map_position
* comma-separated list of exactly 4 position values for `x1,y1,x2,y2` (e.g. `-3975.000000,2280.000000,-1930.000000,4575.000000`)

### cleanings
* `1`, `2`

## Retrieve coordinates from log output

1. [Install](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/Example-apps#installation) the library via GitHub and prepare the [example apps](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/Example-apps)

2. Start the app for retrieving map related info: 

```bash
node ./mapInfos.js | grep 'Last used area values'
```

3. Start a custom cleaning from mobile app

4. Then the coordinates are output in the log. For example:

```
LastUsedAreaValues: -4498.000000,-1935.000000,-2814.000000,-3412.000000
```

5. Repeat step 3 for more custom areas

### Full log output for map related information

```bash
node ./mapInfos.js
```

If you want to retrieve all information you have to [install](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/Installation#dependencies) the [node-canvas](https://www.npmjs.com/package/canvas) library