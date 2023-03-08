## Welcome to the BastCastle Wiki! 

The BastCastle repo is an open-source collection of yaml scripts that integrate with Home Assistant (HA) and Google Assistant,
within a docker, inside an AWS EC2 instance. In its current state, the code supports the following smart
device use cases:
- Lights
- A curtain rod
- A lock
- Plugs
- Dampers

The scripting provides CI/CD integration, custom linting, and code for the aforementioned use cases. The
Wiki includes instructions for editing user permissions in Home Assistant and a step-by-step guide to
setting up an EC2 instance with point-to-site VPN using Wiregaurd.

## Documentation
All resources and documentation used in the creation of this repo can be found on the following
publicly accessible websites.
- [Amazon Web Services](https://aws.amazon.com) - Used to host our server in the cloud (though feel free to choose your own cloud provider).
- [Amazon Web Services integration]( https://www.home-assistant.io/integrations/aws/) - This HA site walks you through integrating HA and AWS. 
- [Custom yamllint](https://yamllint.readthedocs.io/en/stable/configuration.html) - A default linter was used in tandem with GitHub runners, along with a few modifications.
- [Dependabot](https://github.com/frenck/home-assistant-config/blob/master/.github/dependabot.yaml) - This was added to ensure changes to Frenck's CI pipeline automatically update the BastCastle repo.
- [EC2 setup]( https://aws.amazon.com/ec2/) - If using AWS, this is the way to go. If using another cloud provider, use their computing method.
- [Frenck's CI](https://github.com/frenck/home-assistant-config) - BastCastle uses Frenck's open-source CI pipeline setup.
- [Google Assistant integration]( https://www.home-assistant.io/integrations/google_assistant/) - This HA site walks you through integration with Google Assistant.
- [Home Assistant]( https://www.home-assistant.io/) - Learn all you need to know about HA before getting started.
- [Raspberry Pi]( https://www.raspberrypi.com/) - host local VPN server for securely connected cloud to local network
- [Wireguard]( https://www.procustodibus.com/blog/2020/11/wireguard-point-to-site-config/) - Keep your HA and AWS installation safe with point to site VPN setup.

### Products
- [Zemismart Curtain Track](https://www.zemismart.com/products/-bcm500ds-tyw) - To carry blackout curtains.
- [Yale Smart Lock](https://shopyalehome.com/collections/smart-locks/products/yale-assure-lock-sl-with-wi-fi-and-bluetooth?variant=39341912981636) - To lock the front door.
- [Kasa Smart Plugs](https://www.kasasmart.com/us/products/smart-plugs/kasa-smart-wi-fi-power-strip-hs300) - To power the vents.
- [Dampers](https://suncourt.com/collections/automated-airflow-control-dampers/products/zonemaster-adjustable-motorized-damper-zo206) - To regulate HVAC systems.
- [Lights](https://www.philips-hue.com/en-us) - To practice with.

### Product Demo Videos ---> ToDo: add video links of our work!
- [Curtains]()
- [Lights]()
- [Dampers (Manufacturer Install Video)](https://www.youtube.com/watch?v=ZSxEgMHDpzg)
    - [Smart Plugs](https://www.kasasmart.com/us/products/smart-plugs)
- [Lock]()

Browse the Wiki for additional specifications on how to consume the elements within the repository.