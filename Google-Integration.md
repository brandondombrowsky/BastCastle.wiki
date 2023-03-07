## Setup
Follow [this](https://www.juanmtech.com/how-to-integrate-google-assistant-with-home-assistant-without-a-subscription/) tutorial
  - Use port `8123` *instead of* `443` for all URLs
  - Add `expose_by_default: true` to `configuration.yaml`(or `google_assistant_integration.yaml` depending on how your config files are structured) to expose all entities
  - URL **must** be HTTPS, so default HA setup will not work. See [DuckDNS setup](https://github.com/brandondombrowsky/BastCastle/wiki/DuckDNS-and-HTTPS).

## Exposing Scripts, Scenes, and Entities in Google
Take a look [here](https://www.youtube.com/watch?v=h7SsPhEfNEI)
- After making changes to HA configuration files:
  1. Restart HA
  1. Run "resync my devices" command with Google