When submitting issues or feature requests, it's important to provide any relevant logs--not only just the error messages, but enable debug logging to capture the details leading up to the error.

### Enable Debug Logging in Home Assistant

There are a few ways to enable debug logging in Home Assistant for PyISYoX and the ISY/IoX Integration:

1. Enable it in your [`configuration.yaml`](https://www.home-assistant.io/docs/configuration/) file (or other [yaml package](https://www.home-assistant.io/docs/configuration/packages/) file). This will persist across reboots.

```yaml
logger:
  default: info
  logs:
    custom_components.isy994: debug  # if using the hacs-isy994 integration
    homeassistant.components.isy994: debug  # if using the core version
    pyisyox: debug
```

2. Enable it by calling the [`logger.set_level`](https://www.home-assistant.io/integrations/logger/#service-set_level) Service.

* [![Open your Home Assistant instance and show your service developer tools.](https://my.home-assistant.io/badges/developer_services.svg)](https://my.home-assistant.io/redirect/developer_services/)
* Click the `Switch to YAML mode` button.
* Paste the following and click "Call Service" 

```yaml
service: logger.set_level
data:
  custom_components.isy994: debug  # if using the hacs-isy994 integration
  homeassistant.components.isy994: debug  # if using the core version
  pyisyox: debug
```

### Sharing the log file

[![Open your Home Assistant instance and show your Home Assistant logs.](https://my.home-assistant.io/badges/logs.svg)](https://my.home-assistant.io/redirect/logs/)

https://www.home-assistant.io/integrations/logger/#viewing-logs

Please make sure to use a code block, or save and attach as a text file, when sharing the logs in an issue:

````
```
Log details go here.
```
````