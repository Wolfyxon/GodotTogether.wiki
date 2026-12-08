<!-- 
DO NOT CHANGE THE TITLE!
THIS PAGE IS LINKED IN THE PLUGIN!
-->

If you can't be in the same Wi-Fi network as the people you want to collaborate with, here's how you can still do that.

# Connecting via Steam
Coming in the next release!

# VPN tunneling (recommended)
(Literally a virtual private network, **not** ProtonVPN or anything of this kind).

VPNs made for tunneling allow you to **create a virtual LAN over the internet** that you and others can connect to.  
All **connected devices**, are then able to **communicate with each other** based on their **IP addresses provided by the network**.

## The process
1. You create a virtual network on a given provider's admin panel website
2. You and other people connect to the network via link, join code or invitation. 
3. You to authorize every device or account that wants to join the network.
4. You start hosting your project with GodotTogether
5. You check your IP address assigned by the network
6. You share it and then other users use it connect to your session

## Example services
| Service                               | Max free connections | Connection method    | Account required to join network* |
|---------------------------------------|----------------------|----------------------|-----------------------------------|
| [ZeroTier](https://www.zerotier.com/) | 10                   | Network ID           |❌                                 |
| [Tailscale](https://tailscale.com/)   | infinite / 6 users   | Account invitation   |✅                                 |
| [OpenVPN](https://openvpn.net/)       | 2                    | File or network URL  |❌                                 |

*An account is always **required to create a network**, but it may not be required to just connect to one.

>[!IMPORTANT]
> Godot uses the **UDP protocol**, therefore a tunnel needs to support it.  
> The services listed above support it, but **you should pay attention to that** when **searching for other** services.

# Port forwarding
>[!CAUTION]
> This is not recommended as it **exposes your device to attacks from the global internet**.
>
> Anyone will be able to connect to your exposed ports simply by using your IP address.
>
> Make sure to **always secure your session with a password or user approval**. 

By default, home routers block all inbound traffic.

In order to allow it, you will need to configure **port forwarding** in your router's admin panel.  
By default GodotTogether uses port `5017`.

Please refer to your router's manual or online guides.