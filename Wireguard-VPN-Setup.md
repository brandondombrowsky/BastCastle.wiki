## Quick Version
1. [How to set up a Point-to-Site VPN](https://www.procustodibus.com/blog/2020/11/wireguard-point-to-site-config/)
1. [How to allow access to local devices](https://serverfault.com/questions/1039643/wireguard-vpn-cant-access-internet-and-lan)
    - just the `PostUp` and `PostDown` commands

## Step-by-Step
### Pre-Setup
#### Set up EC2 Instance
- Name: Home Assistant
- Application and OS Image: Ubuntu
- Key pair: Create new key pair
- Network Settings:
  - Select an existing security group: `homeassistant-sg`
- Launch instance
  - *Take note of public ip address*
  - Go to Security tab
  - Click on security group
  - Edit inbound rules
  - Allow all traffic on your IP
#### [Install Docker](https://docs.docker.com/engine/install/ubuntu/)
1. SSH into EC2 instance
    - Default user `ubuntu` (for now)
1. `sudo apt-get update`
1. `sudo apt install -y docker.io`
1. `sudo docker run hello-world`
  - Test the installation
#### [Install Home Assistant Container](https://www.home-assistant.io/installation/Linux#install-home-assistant-container)
1. `sudo docker run -d \
  --name homeassistant \
  --privileged \
  --restart=unless-stopped \
  -e TZ=America/Los_Angeles \
  -v /homeassistantcontainer:/config \
  --network=host \
  ghcr.io/home-assistant/home-assistant:stable`
    - This sets the time zone to Pacific
    - This generates configuration files in `~/homeassistantcontainer/`
1. Check successful installation: `http://<ec2-instance-public-ip>:8123`
### [Wireguard Setup](https://www.procustodibus.com/blog/2020/11/wireguard-point-to-site-config/)
#### EC2 Instance: Endpoint A
##### Install Wireguard
1. `sudo apt install wireguard`
    - Or view alternate installations [here](https://www.wireguard.com/install/)
##### Generate Wireguard Keys
1. `mkdir wireguard-keys && cd wireguard-keys` (optional)
#### Local Server: Host B
##### Install Wireguard
1. `sudo apt install wireguard`
    - Or view alternate installations [here](https://www.wireguard.com/install/)
##### Generate Wireguard Keys
1. `mkdir wireguard-keys && cd wireguard-keys` (optional)

### EC2 Settings
#### Inbound Rules
![image](https://user-images.githubusercontent.com/38815390/218819659-e2b7c13b-94d9-4197-be70-7327c76a4874.png)
#### Outbound Rules
![image](https://user-images.githubusercontent.com/38815390/218819805-a16d2a80-2f3a-4975-bf6b-edec73a1914c.png)


### Example Configuration
#### EC2 Wireguard Configuration
```
# /etc/wireguard/wg0.conf
# EC2 instance config

# local settings for Endpoint A
[Interface]
PrivateKey = <Host A Private Key>
Address = 10.0.0.1/32
ListenPort = 51821

# remote settings for Host B
[Peer]
PublicKey = <Endpoint B Public Key>
Endpoint = <Local Server public IP>:51822
AllowedIPs = 192.168.0.0/24
```
#### Local Server (Raspberry Pi) Wireguard Configuration
```
# /etc/wireguard/wg0.conf
# Raspberry Pi config

# local settings for Host B
[Interface]
PrivateKey = <Host B Private Key>
Address = 10.0.0.2/32
ListenPort = 51822

# IP forwarding
PreUp = sysctl -w net.ipv4.ip_forward=1
# IP masquerading
PreUp = iptables -t mangle -A PREROUTING -i wg0 -j MARK --set-mark 0x30
PreUp = iptables -t nat -A POSTROUTING ! -o wg0 -m mark --mark 0x30 -j MASQUERADE
PostDown = iptables -t mangle -D PREROUTING -i wg0 -j MARK --set-mark 0x30
PostDown = iptables -t nat -D POSTROUTING ! -o wg0 -m mark --mark 0x30 -j MASQUERADE
# IP Address Forwarding (How to allow local device discovery from EC2)
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o enp2s0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o enp2s0 -j MASQUERADE

# remote settings for Endpoint A
[Peer]
PublicKey = <Endpoint A Public Key>
AllowedIPs = 10.0.0.1/32
```

### Notes
- Need to add devices by IP in Home Assistant Dashboard
- *can* `ping` RPi and local device IP from EC2
- *cannot* `ping` EC2 private IP from RPi
- *cannot* ping VPN addresses (`10.0.0.1/2`) from VPN devices
  - But this seems to be as intended with NAT MASQUERADEing