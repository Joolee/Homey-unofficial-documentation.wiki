# Visual Studio Code Javascript debugger
Homey has port 9222 open to allow setting up debugging sessions with Javascript debuggers like Visual Studio Code or Chrome.

Note: This method now seems to be used by a few developers. When anything breaks, It'll probably be talked about in this forum topic:
[Homey Community - Debug app code ](https://community.homey.app/t/debug-app-code/33516)

## Advantages
* You can set breakpoints and do thinks like inspecting the current variables in all scopes, step through running code and even view code from Athom's internal classes
* The `console.log` calls are greatly enhanced with expandable objects and arrays

## Setup
The best configuration I've come up with for now is the following.
1. Make a directory called .vscode in the root of your repository
2. Create the file `launch.json` with the following content:
```json
{
	"version": "0.2.0",
	"configurations": [{
			"name": "Launch app",
			"type": "node",
			"request": "launch",
			"cwd": "${workspaceFolder}",
			"runtimeExecutable": "homey",
			"args": ["app", "run", "--remote"],
			"outputCapture": "std",
			"serverReadyAction": {
				"pattern": "Debugger listening on",
				"action": "startDebugging",
				"name": "Attach to Homey"
			}
		},
		{
			"name": "Attach to Homey",
			"type": "node",
			"request": "attach",
			"address": "192.168.55.34",
			"port": 9222,
			"localRoot": "${workspaceFolder}",
			"remoteRoot": "/"
		}
	]
}
```
3. Change the IP address in the file to the address of your Homey
4. Enter the following code before the `onInit` function in app.js:
```javascript
constructor() {
	if (process.env.DEBUG === '1') {
		try {
			require('inspector').waitForDebugger();
		}
		catch(error) {
			require('inspector').open(9222, '0.0.0.0', true);
			process.stdout.write = () => {}
		}
	}

	super(...arguments);
}
```

Note: De `process.stdout.write` line suppresses all `this.log` and `console.log` output (called stdout) in the 'Launch app' console window. In combination with the `outputCapture` property in the launch.json file, it makes sure all errors (including app crashes) are printed to the 'Launch app' window but normal messages are not shown to prevent clutter. The 'Attach to Homey' console window shows both errors (stderr) and normal output (stdout) but will miss app crashes and some low level errors.

Note2: The third parameter `true` let's the app block execution until a debugger has been connected. This means if the app restarts for some reason (maybe you let Homey restart automatically during the night?), the app won't run! Change the value to `false` if you don't want this. The downside of `false` is that you can't reliably set breakpoints during app startup.

## Usage
1. Launch de debugger with F5 or through the debugging tab (ctrl+shift+D)
   * Make sure the 'run and debug' dropdown is set to 'Launch app'!
2. Wait until the dropdown list appears in the little floating bar that appeared
3. Change the dropdown in the debugging console (bottom) to 'Attach to Homey' to see all log messages
   * Any errors that crash the app, are printed before the debugger is started or are simply missed by the debugger, will be output in the 'Launch app' console window.

## Caveats
* Switching to the 'Attach to Homey' window must be done manually and can only be done when the attaching has been finished
* The IP address is hard-coded
* The error `(node:17855) [INSPECTOR_ASYNC_STACK_TRACES_NOT_AVAILABLE] Warning: Warning: Async stack traces in debugger are not available on 32bit platforms. The feature is disabled.` is shown. This is simply due to a limitation of Nodejs on the Homey platform.

I made a [bug report](https://github.com/microsoft/vscode-js-debug/issues/1210) for Visual studio hoping to improve this workflow in the future.