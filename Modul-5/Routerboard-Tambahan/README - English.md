## Additional Material for Trying Out MikroTik Routerboard

## Table of Contents

- [1. Trying Out the Routerboard](#1-trying-out-the-routerboard)
   - [1.1 Setup and Topology](#11-setup-and-topology)
   - [1.2 Connecting to a Laptop Using a UTP Cable](#12-connecting-to-a-laptop-using-a-utp-cable)
   - [1.3 Winbox](#13-winbox)
   - [1.4 Default Configuration and Setting Up a Temporary IP](#14-default-configuration-and-setting-up-a-temporary-ip)
   - [1.5 Configuring the Other Interfaces](#15-configuring-the-other-interfaces)
- [2. Tips and Tricks](#2-tips-and-tricks)
   - [2.1 Force Reset](#21-force-reset)
   - [2.2 If the Indicator Light Doesn't Turn On](#22-if-the-indicator-light-doesnt-turn-on)

## 1. Trying Out the Routerboard

### 1.1 Setup and Topology

We will use the topology shown below. You can prepare 2 MikroTik Routerboards, 1 unmanaged switch with at least 4 ports, and at least 5 UTP cables.

![topology in gns](./../images/routerboard-real-setup-1.png)

Here's roughly what it looks like when implemented in real life
![topology implemented in real life](./../images/routerboard-real-setup-2b.png)

### 1.2 Connecting to a Laptop Using a UTP Cable

From the switch, plug one cable into any port and the other end into your laptop, then make sure WinBox is already installed.

**a.** If you're using Linux, you can create a new connection profile:
```
sudo nmcli connection add \
  type ethernet \
  ifname enp2s0 \
  con-name mikrotik-connection \
  ipv4.method manual \
  ipv4.addresses 192.168.88.2/24 \
  ipv4.never-default yes \
  ipv6.method disabled
```

**Note: adjust ifname (enp2s0) to match your local ethernet interface name**

Then simply change the connection state to use the newly created connection profile
```
sudo nmcli connection up mikrotik-connection
```

![nmcli and ip print](./../images/routerboard-real-setup-3.png)

To add an IP other than 192.168.88.2, you can use the following command:
```
sudo nmcli connection modify mikrotik-connection \
+ipv4.addresses <IP>/<SUBNET>
```

**b.** If you're using Windows, press `Win+R` and type `ncpa.cpl`

![step setup ip windows](./../images/windows-set-ip-1.png)

Then click the icon labeled "Ethernet"
![step setup ip windows](./../images/windows-set-ip-2.png)

Click the `Properties` button
![step setup ip windows](./../images/windows-set-ip-3.png)

Find the entry named `Internet Protocol Version 4`, then click the `Properties` button on the right side
![step setup ip windows](./../images/windows-set-ip-4.png)

Then select the `Use the following IP address:` option, and fill it in as shown below:
![step setup ip windows](./../images/windows-set-ip-5.png)

![step setup ip windows](./../images/windows-set-ip-6.png)

To add an IP other than the one above, click the `Advanced` button, and in the window that appears, click `Add`
![step setup ip windows](./../images/windows-set-ip-7.png)

![step setup ip windows](./../images/windows-set-ip-8.png)

![step setup ip windows](./../images/windows-set-ip-9.png)

Once done, close all the open windows using the `OK` or `Close` button
![step setup ip windows](./../images/windows-set-ip-10.png)

### 1.3 Winbox

Open the WinBox application; you should see 2 Routerboards detected and available to connect to, as shown below:
![open winbox](./../images/routerboard-real-setup-4.png)

Open R1's configuration to find out which MAC address to access — you can check the sticker attached under the MikroTik Routerboard, for example:
![R1 MAC photo](./../images/routerboard-real-setup-5a.jpg)

If there are 2 MAC addresses listed as in the picture above, just remember the top one (the ethernet MAC) — the bottom one is the MAC for the Wi-Fi interface

![R1 MAC photo](./../images/routerboard-real-setup-5b.png)

After that, you can log in directly using that MAC address.

### 1.4 Default Configuration and Setting Up a Temporary IP

The default configuration of the routerboard is generally as shown below; we will set up a temporary IP and then remove the default configuration

![default configuration](./../images/routerboard-real-setup-6.png)

Make sure you set up the temporary IP on the interface connected to the switch (here, ether2)

```
/ip address add address=10.254.0.2/25 interface=ether2 disabled=no
/ip firewall filter add chain=input action=accept protocol=tcp src-address=10.254.0.1 dst-port=22,8291 place-before=0 comment="Temporary Management"
/ip address print
/ip firewall filter print
```

The `src-address` in the firewall filter command is the address we will add to the laptop/local ethernet interface.

![result from previous cmds](./../images/routerboard-real-setup-7.png)

Next, add the `src-address` IP used in the filter command — if using Linux:
```
sudo nmcli connection modify mikrotik-connection \
+ipv4.addresses 10.254.0.1/25
```

then try pinging the routerboard's IP address
```
ping -c 4 10.254.0.2
```

![](./../images/routerboard-real-setup-8.png)

![](./../images/routerboard-real-setup-9.png)

If the ping succeeds, the next step is to remove the routerboard's default configuration
```
/ip address remove [find interface=bridge]
/interface bridge port remove [find interface=ether2]
/ip dhcp-client remove [find]
/ip dhcp-server remove [find]
/ip dhcp-server network remove [find]
/interface bridge port remove [find]
/interface bridge remove [find]
```

![](./../images/routerboard-real-setup-10a.png)
![](./../images/routerboard-real-setup-10b.png)

When you run the commands above all at once, you'll get a timeout because the default bridge interface disappears; to regain access, use the IP that was already set on ether2 earlier

![](./../images/routerboard-real-setup-10c.png)

Do the same thing for the 2nd Routerboard, but there's no need to change the `src-address` in the firewall rule

```
/ip address add address=10.254.0.3/25 interface=ether2 disabled=no
/ip firewall filter add chain=input action=accept protocol=tcp src-address=10.254.0.1 dst-port=22,8291 place-before=0 comment="Temporary Management"
/ip address remove [find interface=bridge]
/interface bridge port remove [find interface=ether2]
```

```
ping -c 10.254.0.3
```

```
/ip address remove [find interface=bridge]
/interface bridge port remove [find interface=ether2]
/ip dhcp-client remove [find]
/ip dhcp-server remove [find]
/ip dhcp-server network remove [find]
/interface bridge port remove [find]
/interface bridge remove [find]
```

### 1.5 Configuring the Other Interfaces

```
# On R1
/system identity set name=R1
/ip address add address=10.254.50.1/30 interface=ether4 disabled=no

/ip firewall filter add chain=input action=accept protocol=udp dst-port=520 in-interface=ether4 place-before=6
/routing rip instance add name=rip1 redistribute=connected,rip,dhcp
/routing rip interface-template add instance=rip1 interfaces=ether2,ether4

# If there is a WAN connection

/ip dhcp-client add interface=ether1 add-default-route=yes use-peer-dns=yes disabled=no
/interface list add name=WAN

/interface list member add list=WAN interface=ether1

/ip firewall nat add chain=srcnat out-interface-list=WAN action=masquerade
```

```
# On R2
/system identity set name=R2
/ip address add address=10.254.50.2/30 interface=ether4 disabled=no

/ip firewall filter add chain=input action=accept protocol=udp dst-port=520 in-interface=ether4 place-before=6
/routing rip instance add name=rip1 redistribute=connected,rip,dhcp
/routing rip interface-template add instance=rip1 interfaces=ether2,ether4
```

![](./../images/routerboard-real-setup-11.png)
![](./../images/routerboard-real-setup-12a.png)
![](./../images/routerboard-real-setup-12b.png)

after that, feel free to do whatever you want, for example try pinging `8.8.8.8` from R2

![ping test](./../images/routerboard-real-setup-13.png)


## 2. Tips and Tricks

### 2.1 Force Reset

you can watch the tutorial [here](https://youtu.be/n1yYet3ajhY?si=GUB1njs-MMX90Zkb)

### 2.2 If the Indicator Light Doesn't Turn On

```
/system leds add interface=ether1 leds=led1 type=interface-activity
/system leds add interface=ether2 leds=led2 type=interface-activity
/system leds add interface=ether3 leds=led3 type=interface-activity
/system leds add interface=ether4 leds=led4 type=interface-activity
/system leds add interface=ether5 leds=led5 type=interface-activity
```

run the above command on the routerboard whose ethernet indicator light is off (otherwise it stays on)

only some routerboards are affected by this bug after netinstalling the latest RouterOS version
