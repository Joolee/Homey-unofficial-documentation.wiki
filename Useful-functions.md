# Translation
Pulling translated strings from locales/*.json is easy using the provided [`Homey.__()`](https://apps.developer.homey.app/the-basics/app/internationalization) method. Sometimes though, you need to be able to provide translations for strings defined elsewhere. Place the following method in your `app.js` class to provide this simple functionality.

Note: It does not provide the `__variable__` substitution!

## Code
```javascript
getI18nString(i18n) {
    const lang = Homey.ManagerI18n.getLanguage();
    if (i18n[lang])
        return i18n[lang];
    else if (i18n['en'])
        return i18n['en'];
    else
        return `Untranslated string: ${i18n}`;
}
```

## Example
```javascript
const buttonName = {
    "en": "Power off",
    "nl": "Schakel uit"
}

console.log(`Button name: ${Homey.app.getI18nString(buttonName)}`);
```