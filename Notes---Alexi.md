(information will eventually be migrated to relevant pages, but putting it all here for now)

## References

### Project Spec
1. Upgrading my home automation systems with at least the following three things (a) A home assistant server deployed via Docker ideally in the cloud (https://www.home-assistant.io/) (b) Smart curtains to use with my new black out curtains (c) A smart central ac/heat system.
1. Ideally integration with my existing Google Assistant, so I can use Google Assistant to invoke voice commands but have it run a home assistant routine (like "Go to bed" which then checks if my front door is locked and if it is skips trying to lock it).
1. I think you might at least need a smart device (e.g., an outlet) and a Google Assistant device (e.g., a phone with the Google Home app). I use Kasa devices for my smart blubs, light switches, and outlets which are very cheap on [Amazon](https://www.amazon.com/s?k=kasa&crid=1UWSNR276RW4J&sprefix=kasa%2Caps%2C172&ref=nb_sb_noss_1)

### Major Software 
- [Home Assistant](https://www.home-assistant.io/)
- [Google Assistant Integration](https://www.home-assistant.io/integrations/google_assistant/) - Home Assistant
- [AWS Integration](https://www.home-assistant.io/integrations/aws/) - Home Assistant
### Useful Stuff
- [What is Docker?](https://aws.amazon.com/docker/) - AWS
- [Install Home Assistant Container](https://www.home-assistant.io/installation/raspberrypi#install-home-assistant-container)
    - setup for containers, using Docker
- Home Assistant: [splitting up the configuration](https://www.home-assistant.io/docs/configuration/splitting_configuration/)
  - How to split configuration into multiple files for organization and readability
    - nested `!include`s are valid
    - can include whole directories (files must be `*.yaml`)
- Home Assistant [storing secrets](https://www.home-assistant.io/docs/configuration/secrets/)
### Random Stuff that may be useful later
- [Motion Blinds](https://motionblinds.com/en/) -> maybe a different option for blackout curtains?
- [Example](https://demo.home-assistant.io/#/lovelace/0)
    - a very pretty example of what the Home Assistant dashboard *can* look like
#### Deploying Docker to AWS
- [Medium Article](https://medium.com/geekculture/deploy-to-aws-docker-in-10-minutes-68a60724dcb9) - ok example

## General Notes and Thoughts

### Lingering Questions
- how are we going to deal with the different parts of the project? subdirectories, or different branches, or different repos?
- how to connect devices to Home Assistant that are on a different network?

### Thoughts on steps
1. get docker running on AWS
1. install Home Assistant^
1. get some test devices and make sure it works

## Troubleshooting
#### Where do Home Assistant files live?
- use `docker info` to find docker root directory
- use `docker ps` to list docker images
- use `docker inspect <image [homeassistant]>` to view information on an image
  - this will show where the configuration files live
  - this directory contains `configuration.yaml`, `scripts.yaml`, `automations.yaml`, `scenes.yaml`, etc
#### Docker Configuration Layout
- ~~pretty sure you can just add `script !include scripts.yaml <other-script.yaml>` to `configuration.yaml` (needs testing)~~
- use `script: !include_dir_list scripts/` to include all scripts in the `scripts/` directory
- include `script default: !include scripts.yaml` to include the default script file
  - still figuring out how to change default configuration