# Visual Studio Code Javascript debugger
Homey has port 9222 open to allow setting up debugging sessions with Javascript debuggers like Visual Studio Code or Chrome.

## Advantages
* You can set breakpoints and do thinks like inspecting the current variables in all scopes, step through running code and even view code from Athom's internal classes
* The `console.log` calls are greatly enhanced with expandable objects and arrays

## Setup
The best configuration I've come up with for now is the following.
1. Make a directory called .vscode in the root of your repository
2. Create the file `launch.json` with the following content
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch app",
            "type": "node",
            "request": "launch",
            "program": "/usr/local/bin/homey",
            "args": ["app", "run"],
            "serverReadyAction":{
                "pattern": "Logging stdout & stderr",
                "action": "startDebugging",
                "name": "Attach to Homey"
            }
        },
    {
        "name": "Attach to Homey",
        "type": "node",
        "request": "attach",
        "restart": true,
        "address": "192.168.1.50",
        "port": 9222,
        "localRoot": "${workspaceFolder}",
        "remoteRoot": "/"
    } ]
}
```
3. Change the IP address in the file to the address of your Homey
4. Enter the following code to the start of app.js
```javascript
if (process.env.DEBUG === '1') {
	require('inspector').open(9222, '0.0.0.0', true);
}
```

## Usage
1. Launch de debugger with F5 or through the debugging tab (ctrl+shift+D)
   * Make sure the 'run and debug' dropdown is set to 'Launch app'
2. Wait until the dropdown list appears in the little floating bar that appeared
3. Change the dropdown in the debugging console (bottom) to 'Attach to Homey'

## Caveats
* Switching to the 'Attach to Homey' window must be done manually and can only be done when the attaching has been finished
* The IP address is hard-coded (This should be fixable)
* As far as I know, only port 9222 is supported so you can only debug one app at a time
* When a syntax error or other crash occurs before the debugger is attached, the error is not visible anywhere
  * There is a bug-report open for node.js to fix this behaviour. The problem is that starting the inspector swallows all `console.error|log` messages.
* The error `(node:17855) [INSPECTOR_ASYNC_STACK_TRACES_NOT_AVAILABLE] Warning: Warning: Async stack traces in debugger are not available on 32bit platforms. The feature is disabled.` is shown. This is simply due to a limitation of Nodejs on the Homey platform.
