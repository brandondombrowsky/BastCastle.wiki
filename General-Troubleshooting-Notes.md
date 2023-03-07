### Where do Home Assistant files live?
- use `docker info` to find docker root directory
- use `docker ps` to list docker images
- use `docker inspect <image [homeassistant]>` to view information on an image
  - this will show where the configuration files live
  - this directory contains `configuration.yaml`, `scripts.yaml`, `automations.yaml`, `scenes.yaml`, etc
### Docker Configuration Layout
- use `script: !include_dir_list scripts/` to include all scripts in the `scripts/` directory
- include `script default: !include scripts.yaml` to include the default script file
  - still figuring out how to change default configuration