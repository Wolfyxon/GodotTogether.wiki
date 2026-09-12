<!-- 
DO NOT CHANGE THE TITLE!
THIS PAGE IS LINKED IN THE PLUGIN!
-->

If you can't be in the same Wi-Fi network as the people you want to collaborate with, you can use network tunneling services or make your device visible to the whole internet.

# Tunneling / VPN (recommended)
Tunneling allows you to **create a virtual LAN over the internet** that you and others can connect to.  
All **connected devices**, are then able to **communicate with each other** based on their **assigned local IP addresses**.

For example on ZeroTier, that IP address is called the **managed IP** which you will see for every device in the network's admin panel.

Here's a list of example services:
- [ZeroTier](https://www.zerotier.com/)
- [Tailscale](https://tailscale.com/)
- [OpenVPN](https://openvpn.net/)

# Port forwarding
>[!WARNING]
> It's not recommended as it exposes your device to potential attacks from the internet.
>
> Anyone will be able to connect to your exposed ports simply by using your IP address.

In order for devices from the internet to connect directly to your global IP address, you need to edit your router's firewall settings.
For default, GodotTogether uses the `5017` port.

There are plenty of different routers out there, so making a manual here might not be the best idea.
Please refer to your router's manual or online guides.