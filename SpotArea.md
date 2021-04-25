
## Retrieve current spot area from log output while cleaning

1. Install the library and prepare the [example app](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/Example-apps)

2. Start example app:

```bash
node app2.js | grep 'CurrentSpotAreaID'
```

or

```bash
NODE_ENV=dev node app2.js | grep 'CurrentSpotAreaID'
```

3. Start a cleaning from mobile app

4. Then the current spot area ids are output in the log. For example:

```
[...] CurrentSpotAreaID: 0
...
[...] CurrentSpotAreaID: 7

```

Remark: Sometimes the `CurrentSpotAreaID` is `unknown`.
This happens, for example, while the bot is charging or while it is between two spot areas.