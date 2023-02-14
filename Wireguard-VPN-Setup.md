## Quick Version
1. [How to set up a Point-to-Site VPN](https://www.procustodibus.com/blog/2020/11/wireguard-point-to-site-config/)
1. [How to allow access to local devices](https://serverfault.com/questions/1039643/wireguard-vpn-cant-access-internet-and-lan)
    - just the `PostUp` and `PostDown` commands
1. also make sure to enable port forwarding on router and allow traffic on the ports in the EC2 instance

## EC2 Settings

## Example Configuration Diagram

## Notes
- *can* `ping` RPi and local device IP from EC2
- *cannot* `ping` EC2 private IP from RPi