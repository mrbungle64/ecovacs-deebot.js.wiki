# Usage

## Retrieve coordinates from log output

1. Install the library and prepare the [example app](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/Example-apps)

2. Start example app:

```bash
node app2.js | grep 'LastUsedAreaValues'
```

or

```bash
NODE_ENV=dev node app2.js | grep 'LastUsedAreaValues'
```

3. Start a custom cleaning from mobile app

4. Then the coordinates are output in the log. For example:

```
[...] LastUsedAreaValues: -4498.000000,-1935.000000,-2814.000000,-3412.000000
```

5. Repeat step 3 for more custom areas