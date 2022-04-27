# uri_disabled
```
  Error: uri_disabled
    at Remote Process
```
This error occurs when your app tries to write a notification using the [`createNotification`](https://apps-sdk-v3.developer.homey.app/ManagerNotifications.html#createNotification) method. When the user has disabled notifications entirely or just for your app, the method will reject the returned promise. You can [catch](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise/catch) this rejection in the normal way for Javacript promises.