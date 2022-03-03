All standard Homey classes support using `this.log()` and `this.error()` methods. This will log the supplied messages to console in respectively stdout or stderr and includes a timestamp, the name of the class and information of the specific instance. When an app crash occurs or a user sends a diagnostics report, the last 100 lines of both stdout and stderr will be available in the [Developers portal](https://tools.developer.homey.app/apps)

# Under the hood
All standard Homey classes extend the [`SimpleClass`](https://apps-sdk-v3.developer.homey.app/SimpleClass.html) class, which implements the log and error methods. Calling those methods with `this.log()` or `this.error()` fires the events `__log` and `__error`. Every standard Homey class listens to these events and uses them to print information about their instance to the log.

# Playing around
## Make `Device` class logging more easy to read
The `Device` class logs the full device identifier when using `this.log`. Nobody uses that and most of the times, you have a better way to identify a certain device in the logs, like it's IP address or hostname. By including this code in your onInit method, you can override the logging function:
```javascript
this.removeAllListeners('__log');
this.on('__log', (...props) => {
    this.getDriver().log.bind(this, `[TV: ${this.getIPAddress()}]`)(...props);
});
```
You can do the same for `__error`.

## Log exceptions to Sentry
The documentation is hard to find but Athom provides a class to log app crashes to the [Sentry](https://sentry.io) cloud service. The documentation can be found on https://github.com/athombv/node-homey-log

This tool will capture the NodeJS [`uncaughtexception`](https://nodejs.org/api/process.html#event-uncaughtexception) and [`unhandledRejection`](https://nodejs.org/api/process.html#event-unhandledRejection) events and close the app.

## Defining `this.debug`
It's great to be able to print debug messages in your code but they can quickly become too much and clog up the console. Wouldn't it be nice to be able to enable or disable debug messages on a per-class basis?

Paste the code below in the `onInit` function of app.js and you can start using the `this.debug()` method.
```javascript
Homey.SimpleClass.prototype.debug = function() {
    let env = {};
    try {
        env = require('/env.json');
    } catch (e) {}

    if (this.enableDebugging || env['DEBUG_ALL'] === "true" || env[`DEBUG_${this.constructor.name.toUpperCase()}`] === "true") {
        this.log('Debug:', ...arguments)
    }
}
```

When you want to enable debugging for (let's say, a class called ESPEasy), you can do that in the following ways:
* Set `this.enableDebugging = true;` in the class
* Make an [env.json](https://apps.developer.homey.app/the-basics/app#environment) file in the app root and enter:
  * ```json
    {
        "DEBUG_ESPEASY": "true"
    }
    ```
  * *The classname is changed to all uppercase
* Or simply enable debugging app-wide by declaring `DEBUG_ALL` to `"true"` in env.json

Alternatively, you can use this more fancy version which will make the debug messages much more readable but isn't heavily tested:
```javascript
Homey.SimpleClass.prototype.debug = function() {
    let env = {};
    try {
        env = require('/env.json');
    } catch (e) {}

    if (this.enableDebugging || env['DEBUG_ALL'] === "true" || env[`DEBUG_${this.constructor.name.toUpperCase()}`] === "true") {
        this.log('\x1b[33mDebug:\x1b[0m', ...args.map((arg, i) => arg === Object(arg) ? '{' + typeof(arg) + i + '}' : arg));
        args.forEach((arg, i) => arg === Object(arg) ? console.log(typeof(arg) + i + ':', arg) : null);
    }
}
```

## Extending `SimpleClass` yourself
If you want to make use of the SimpleClass methods in your own library, you can do so easily. The following is a simple template for doing so:
```javascript
const Homey = require('homey');

module.exports = class ESPEasyUnits extends Homey.SimpleClass {
    constructor() {
        super();
            this.on('__log', Homey.app.log.bind(this, `[${this.constructor.name}]`))
              .on('__error', Homey.app.error.bind(this, `[${this.constructor.name}]`));
    }
}
```
This will preserve the `this.log()`, `this.error()` and -if you added it- the `this.debug()` functionality of the `SimpleClass`

If you want to include some 'live' properties of the class in the log message, you can use a setup like this:
```javascript
this.on('__log', function() {
    Homey.app.log.call(this, `[${this.constructor.name}: ${this.hostname}]`, ...arguments)
}.bind(this))
.on('__error', function() {
    Homey.app.error.call(this, `[${this.constructor.name}: ${this.hostname}]`, ...arguments)
}.bind(this));
```