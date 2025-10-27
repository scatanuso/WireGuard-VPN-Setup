<h1>WireGuard VPN Setup using VULTR Cloud platform</h1>

 ### [YouTube Demonstration](https://youtu.be/wTz7Go2K0-M)

<h2>Description</h2>
Built and configured a secure WireGuard VPN infrastructure by deploying an Ubuntu VPS on Vultr as the VPN server and configuring a Windows 11 host as the client. Established encrypted tunneling from the client to the cloud VPS to securely route internet traffic.
<br />


<h2>Tools, Utilities, and Languages Used</h2>

- <b>WireGuard VPN</b> 
- <b>VULTR Public Cloud</b>

<h2>Environments Used </h2>

- <b>Ubuntu 22.04</b>(21H2)
- <b>Windows 11</b>(21H2)

<h2>Setup walk-through:</h2>

<p align="center">
Topology Diagram: <br/>
<img src="https://i.imgur.com/zSbLw0C.png" height="80%" width="80%" alt="Logical Topology"/>
<br />
<br />
Configuring Ubuntu VPS on VULTR: <br/>
<img src="https://i.imgur.com/6gzf5ip.png" height="80%" width="80%" alt="Configuring Ubuntu VPS on VULTR"/>
<img src="https://i.imgur.com/YXwPj3M.png" height="80%" width="80%" alt="Configuring Ubuntu VPS on VULTR"/>
<br />
<br />
Deploying VPS on VULTR: <br/>
<img src="https://i.imgur.com/rzT1gpk.png" height="80%" width="80%" alt="VPS Deployed"/>
<br />
<br />
Established SSH connection from host machine to VPS on VULTR: <br/>
<img src="https://i.imgur.com/ZCKGMaz.png" height="80%" width="80%" alt="SSH connection"/>
<br />
<br />
Installed WireGuard onto VPS and applied updates: <br/>
<img src="https://i.imgur.com/EE2U7C2.png" height="80%" width="80%" alt="Installed WireGuard"/>
<br />
<br />
Generated WireGuard public and private keys: <br/>
<img src="https://i.imgur.com/JXdDnlU.png" height="80%" width="80%" alt="Public and Private Keys"/>
<br />
<br />
Installed WireGuard onto host machine and created new tunnel to generate a client public key : <br/>
<img src="https://i.imgur.com/dyhyd4p.png" height="80%" width="80%" alt="Client public key"/>
<br />
<br />
Configured the WireGuard network configuration file on VPS to use to establish a VPN connection: <br/>
<img src="https://i.imgur.com/nx4ScqP.png" height="80%" width="80%" alt="VPS wireguard configuration file"/>
<br />
<br />
Configured WireGuard interface and other network parameters on host machine to establish VPN connection through VPS on VULTR: <br/>
<img src="https://i.imgur.com/t52qUZN.png" height="80%" width="80%" alt="Host machine cconfiguration"/>
<br />
<br />
Enabling IP Forwarding:  <br/>
<img src="https://i.imgur.com/dnz0DSe.png" height="80%" width="80%" alt="enable ip forwarding"/>
<br />
<br />
Adding NAT with iptables and configuring NAT with our network interface: <br/>
<img src="https://i.imgur.com/TY0TyzC.png" height="80%" width="80%" alt="Configuring NAT and iptables"/>
<br />
<br />
Installing iptables-persistent enabling iptables persistent: <br/>
<img src="https://i.imgur.com/IdTc8NC.png" height="80%" width="80%" alt="Enabling iptables persistent"/>
<img src="https://i.imgur.com/u2zg59A.png" height="80%" width="80%" alt="Enabling iptables persistent"/>
<br />
<br />
Enabling WireGuard service and starting it. Verifying that the service is running : <br/>
<img src="https://i.imgur.com/ntwfVUI.png" height="80%" width="80%" alt="Starting WireGuard Service"/>
<br />
<br />
Activating WireGuard VPN from host machine: <br/>
<img src="https://i.imgur.com/d2LF9E9.png" height="80%" width="80%" alt="Activating WireGuard"/>
<br />
<br />
Displaying WireGuard connection status from VPN server:  <br/>
<img src="https://i.imgur.com/XjqvLxW.png" height="80%" width="80%" alt="WireGuard connection status"/>
<br />
<br />
Pining WireGuard VPN server and Google DNS server from host machine and to verify connectivity to the internet:  <br/>
<img src="https://i.imgur.com/V2KTb2z.png" height="80%" width="80%" alt="pinging server"/>
<br />
<br />
We can see the data transmission path from our VPN client to Google's DNS server: <br/>
<img src="https://i.imgur.com/ceGDT7V.png" height="80%" width="80%" alt="Running tracert"/>
<br />
<br />
Verifying that our VPN tunnel is working by going to web browser from our host machine and verifying that our Public IP address is the IP address of our VULTR VPS public IP: <br/>
<img src="https://i.imgur.com/SlN4tWX.png" height="80%" width="80%" alt="VULTR Public IP address"/>
<br />
<br />
