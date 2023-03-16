## DuckDNS Setup
Simply navigate to [DuckDNS](https://www.duckdns.org/), set up a subdomain, and give it the IP address of the EC2 instance.

ToDo: more?; EC2 settings

## HTTPS Setup
To set up HTTPS, SSL certificates are required. Take a look at one way to generate them [here](https://community.home-assistant.io/t/certificate-for-ssl-tls-via-domain-ownership/196968).

By default, these scrips are generated within `/etc/*`, which Docker (running Home Assistant) cannot access. These keys must be moved to a different location, in this case they are located in `<home assistant config directory>/certs/`. Make sure that file access is configured so that Docker can access them.