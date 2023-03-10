In order to set up Google integration, Home Assistant must be deployed to an HTTPS (not the default HTTP) URL. See [DuckDNS and HTTPS](https://github.com/brandondombrowsky/BastCastle/wiki/DuckDNS-and-HTTPS).

## [Google Assistant Integration](https://www.home-assistant.io/integrations/google_assistant/)

This integration allows Google Home/Assistant to control devices and scripts configured in Home Assistant.

### Setup
Follow [this](https://www.juanmtech.com/how-to-integrate-google-assistant-with-home-assistant-without-a-subscription/) tutorial.
  - Use port `8123` *instead of* `443` for all URLs.
  - Add `expose_by_default: true` to `configuration.yaml`(or `google_assistant_integration.yaml` depending on how your config files are structured) to expose all entities.
  - URL **must** be HTTPS, so default HA setup will not work. See [DuckDNS setup](https://github.com/brandondombrowsky/BastCastle/wiki/DuckDNS-and-HTTPS).

### Exposing Scripts, Scenes, and Entities in Google
Take a look [here](https://www.youtube.com/watch?v=h7SsPhEfNEI).
- After making changes to HA configuration files:
  1. Restart HA.
  1. Run "resync my devices" command with Google.
  1. Exposed Home Assistant entities should now display in the Google Home app and be accessible from Google Assistant.

## [Google Assistant SDK Integration](https://www.home-assistant.io/integrations/google_assistant_sdk/)

This integration allows Home Assistant to run commands in Google Assistant.

For example, "Hey Google, lock my front door".

### Interaction
Sending commands from HA to GA is relatively straightforward: simply call the `google_assistant_sdk.send_text_command` service (see Integration link for more details).

### Getting Data Responses
Unfortunately, due to an error in the Google Assistant API, Home Assistant receive responses from Google Assistant queries. For example, saying "Hey Google, is my front door locked?" cannot receive a response. 

![image](https://user-images.githubusercontent.com/38815390/224210609-fbccbc7a-e6da-486a-b5da-9abe39d22347.png)

In order to handle this, there is a [custom integration](https://github.com/tronikos/google_assistant_sdk_custom). For this project, it is not necessary.