# What App Identifier do I use?
In the [Athom documentation](https://apps.developer.homey.app/the-basics/getting-started#2.-create-a-homey-app), they gloss over the importance of choosing a good app identifier. I would argue that it is much more important than they make it seem. Why?
* Changing the identifier is not possible after releasing the app. It's a choice you'll have to live with
* If either Athom or the product manufacturer decides to make an official Homey app, their ID might clash with yours
  * To be fair, the one time I know of this happened, the app was only available in the [Homey Community Store](https://store.homey.community/) and according to Athom, was never submitted to the official app store
* If you use the official domain of the manufacturer in your identifier, they might have a problem with that

So; I would recommend using either a self-though-up domain name (which should be invalid to register, so end it with a bogus TLD and not, for example, .nl or .com) or use a domain name you own and control yourself. Reverse the result and you have your app identifier.

For example; I own `joolee.nl`. Therefore, I control the domain name `espeasy.homey.joolee.nl`. Reversing that, gives you the ID I chose for my app; `nl.joolee.homey.espeasy`.

If I didn't own a domain name, I might just have gone with `espeasy.joolee` or `joolee.espeasy`.