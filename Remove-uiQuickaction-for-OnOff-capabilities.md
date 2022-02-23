Source: https://github.com/martijnpoppen/com.synology/commit/95022932b3acd0609e1652d9cf549f047e43e59d

Simply redefine the whole OnOff capability in your app.json and set the `uiQuickAction` property to `false`. I have not tried applying this to a single device.

The default definition is available and always up-to-date on:
https://github.com/athombv/node-homey-lib/blob/master/assets/capability/capabilities/onoff.json