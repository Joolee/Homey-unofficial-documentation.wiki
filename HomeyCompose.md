[HomeyCompose](https://apps.developer.homey.app/advanced/homey-compose) is a powerful tool but saying the documentation is sparse would be an understatement. This page tries to list a few ways you can utilize HomeyCompose.

# Templating
This subject ís actually covered in the documentation but it might be nice to show a few use cases. All properties defined in a template will be _merged_ with the properties already defined in a driver. You can use this to build standard drivers by combining multiple templates.

For example I define the folowing templates:
* .homeycompose/drivers/templates/default-images.json
  * ```json
    {
        "images": {
            "large": "{{driverAssetsPath}}/images/large.png",
            "small": "{{driverAssetsPath}}/images/small.png"
        }
    }
    ```
* .homeycompose/drivers/templates/default-sensor-capabilities.json
  * ```json
    {
        "class": "sensor",
        "capabilities": [
            "measure_idle_time",
            "device_heartbeat"
        ]
    }
    ```
* .homeycompose/drivers/templates/pair-list-settings-done.json
  * ```json
    {
        "pair": [{
                "id": "list_devices",
                "template": "list_devices",
                "options": {
                    "singular": true
                },
                "navigation": {
                    "next": "settings"
                }
            },
            {
                "id": "settings",
                "navigation": {
                    "prev": "list_devices",
                    "next": "done"
                }
            },
            {
                "id": "done",
                "template": "done"
            }
        ]
    }
    ```

For a sensor device, my `driver.compose.json` file might simply look like this:
```json
{
	"name": {
		"en": "Energy AC/DC",
		"nl": "Energie AC/DC"
	},
	"capabilities": [
		"device_specific_capability"
	]
	"$extends": [
		"default-images",
		"default-sensor-capabilities",
		"pair-list-settings-done"
	]
}
```


## 