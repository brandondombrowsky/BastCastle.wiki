## Useful Resources

### Transmitting messages to AWS

- Eclipse Mosquitto (MQTT Broker)
  - [Eclipse Mosquitto](https://mosquitto.org/). 
  - [Docker Hub for Mosquitto](https://hub.docker.com/_/eclipse-mosquitto)
  - [MQTT and AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html)

- AWS IoT Greengrass
  - [AWS IoT Greengrass](https://docs.aws.amazon.com/greengrass/index.html)
  - [AWS IoT Greengrass Docker Image](https://hub.docker.com/r/amazon/aws-iot-greengrass)

### Connecting Mobile Device to AWS
- [AWS Blog post on the topic](https://aws.amazon.com/blogs/networking-and-content-delivery/securely-connect-your-mobile-device-to-your-aws-environment-with-aws-client-vpn/)

### Curtain Automation

-  SwitchBot
    - [SwitchBot Curtain](https://us.switch-bot.com/pages/switchbot-curtain)
    - Hardware option for automating curtains.  Works with Home Assistant, looks like they also sell a curtain rod as well (optional, may improve performance).
    - [Link to the Home Assistant SwitchBot integration page](https://www.home-assistant.io/integrations/switchbot/)

### Smart Vents
- Keen Smart Vents
  - [Keen Smart Vents](https://keenhome.io/products/smart-vent)
  - Found a HA blog post that said they got these to work with HA
    - "Keen Smart Vents (can be bought at a large discount on eBay) connected to Wink Hub (they pair as generic Zigbee bulbs) and then automated via HA"
    

## Questions
- For client:
  - What is our AWS budget?  Might be some possible implementations that use services that aren't in the free tier.
  - Is there a local machine available for use?  If so, specs?
  - Would you like to have a container management tool (i.e. Portainer) on your EC2 instance?
- For team:  
  - Do we need to install KVM (or some other virtualization software) and pfSense on local machine in order to connect to the VPC?
  - How to allow access to VPC from mobile devices not on on-prem network?
  - Should there be a direct connection on-prem between Google Assistant and IoT Devices? If so, what determines which commands go straight to devices vs. to AWS/HA? Maybe all messages should go through MQTT broker?  AWS Greengrass/Lambda locally for this as it advertises it handles local messaging as well as with the cloud?