# Module 5 Computer Networks

## Table of Contents

- [0. MikroTik Routerboard](#0-mikrotik-routerboard)
  - [0.1 Access Methods](#01-access-methods)
  - [0.2 Default MikroTik Routerboard Configuration](#02-default-mikrotik-routerboard-configuration)
  - [0.3 Reset and Backup Procedures](#03-reset-and-backup-procedures)
    - [0.3.1 Backing Up the Configuration](#031-backing-up-the-configuration)
    - [0.3.2 Resetting and Restoring the Configuration](#032-resetting-and-restoring-the-configuration)
  - [0.4 Tips and Tricks](#04-tips-and-tricks)
  - [0.5 Usage Tutorial](#05-usage-tutorial)
- [1. Firewall](#1-firewall)
  - [1.1 Definition and Function](#11-definition-and-function)
  - [1.2 How It Works and Types](#12-how-it-works-and-types)
    - [1.2.1 How a Firewall Works](#121-how-a-firewall-works)
    - [1.2.2 Types of Firewall](#122-types-of-firewall)
  - [1.3 iptables and MikroTik Firewall](#13-iptables-and-mikrotik-firewall)
    - [1.3.1 Chain Table Types](#131-chain-table-types)
    - [1.3.2 Tables and Chains](#132-tables-and-chains)
    - [1.3.3 Rules](#133-rules)
    - [1.3.4 Logging Rules](#134-logging-rules)
  - [1.4 Implementation on MikroTik-CHR](#14-implementation-on-mikrotik-chr)
- [2. Network Address Translation (NAT)](#2-network-address-translation-nat)
  - [2.1 Definition (+ NAT64)](#21-definition--nat64)
  - [2.2 Static NAT and Dynamic NAT](#22-static-nat-and-dynamic-nat)
  - [2.3 PAT / NAT Overload](#23-pat--nat-overload)
  - [2.4 CGNAT](#24-cgnat)
  - [2.5 Implementation](#25-implementation)

## 0. MikroTik Routerboard

### 0.1 Access Methods

There are several ways to access and manage the configuration of a MikroTik Routerboard device:

1. **WinBox**

    **a.** Download the latest version of WinBox [here](https://mikrotik.com/download/winbox)

    **b.** Extract the downloaded zip file and run WinBox

    ![WinBox view with 1 routerboard connected](./images/routerboard-winbox-1.png)

    **c.** To connect to the routerboard, connect an **ethernet cable from the routerboard, using any port from ether2 to ether5**. You should see something like the image above — click on the routerboard's MAC address:
    ![click the mac address](./images/routerboard-winbox-2.png)

    **d.** The default username should be `admin` with `` (blank) as the password, then click the `Connect` button
    ![connect](./images/routerboard-winbox-3.png)

    **e.** Once you're in, if you're prompted to reset the password, just click `Cancel`, and if the WinBox terminal also asks you to reset the password, just press `Ctrl+C`
    ![don't click change now pw](./images/routerboard-winbox-4.png)
    ![control c on terminal](./images/routerboard-winbox-5.png)

2. **WebFig**

For WebFig, MikroTik by default has ether2–ether5 configured on a single bridge interface with a DHCP server on the `192.168.88.0/24` subnet, so you can simply open `192.168.88.1` in your browser.

Login is the same as WinBox: username `admin`, password `` (blank)

![webfig login](./images/routerboard-webfig-1.png)
![webfig terminal view](./images/routerboard-webfig-2.png)

3. **SSH**

To connect to the routerboard over SSH, you can use the following command:
```
ssh \
  -o HostKeyAlgorithms=ssh-rsa \
  -o PubkeyAcceptedAlgorithms=+ssh-rsa \
  admin@192.168.88.1
```

or, if that doesn't work:

```
ssh -m hmac-sha1 admin@192.168.88.1
```

If you get an error similar to the one shown below, reset the SSH host key for IP `192.168.88.1` using `ssh-keygen -R 192.168.88.1`
![ssh login](./images/routerboard-ssh-1.png)

![ssh connect again](./images/routerboard-ssh-2.png)

![routerboard ssh first look](./images/routerboard-ssh-3.png)

4. **Telnet**

5. **Console Port / Serial**

> [!TIP]
>
> Best practice is actually to use the console/serial port for configuring the routerboard. However, since most routerboards don't have a console port, for the final practicum you can use a switch + WinBox combination instead.

### 0.2 Default MikroTik Routerboard Configuration

By default, a MikroTik Routerboard device ships with the following configuration:

- **Username**: `admin`, **password**: blank (on older RouterOS versions) or you're asked to set one during first-time setup (on newer versions).

- The default IP address on the ether1/ether2 interface is usually `192.168.88.1/24`, with an active DHCP server that hands out IPs to clients in the range `192.168.88.10–192.168.88.254`.

![Default IP address](./images/routerboard-configuration-def-2.png)

Notice that the bridge interface (ether2–ether5) has the IP `192.168.88.1`.

- Default interface list: port `ether1` is usually used as the WAN (towards the internet), while the other ports are grouped together in a bridge as the LAN.

![Default bridge interface and WAN](./images/routerboard-configuration-def-1.png)

Notice that ether2–ether5 are all on the same bridge interface (named `bridge`).

- Default firewall: there are already some basic rules in place (e.g. NAT masquerade for internet access, and a filter rule blocking unauthorized access from the WAN to the router itself).

![ip firewall on the Routerboard](./images/routerboard-configuration-def-3.png)

And below is the default NAT configuration on the routerboard, assigned to ether1

![Default NAT masquerade on the routerboard](./images/routerboard-configuration-def-4.png)

- On some bare RouterBOARD/CHR units, there may be **no configuration at all** (`/system reset-configuration no-defaults=yes`), meaning every interface has no IP address and the firewall is empty.

### 0.3 Reset and Backup Procedures

#### 0.3.1 Backing Up the Configuration

There are several ways and methods to back up/export a configuration file — see Module 4, Section 0 [here](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/blob/master/Modul-4/README.md).

#### 0.3.2 Resetting and Restoring the Configuration

**Resetting the Configuration**

- Soft reset via WinBox/terminal:
    `/system reset-configuration` restores the factory default configuration.
- Reset without defaults (completely blank):
    `/system reset-configuration no-defaults=yes`. The routerboard is fully reset and will not use the factory default configuration, so it can only be accessed via WinBox afterward.

- Hard reset using the physical reset button on the device (held for a certain duration during boot)
    This is useful if the device can't be reached over the network at all. Use a paperclip or similar tool to press the hole labeled `RES` until the indicator light labeled `ACT` or `USR` blinks while the Routerboard is booting.

### 0.4 Tips and Tricks

**a.** Before configuring MikroTik any further, it's a good idea to disable every `dhcp-client` on all ethernet ports

```
/ip dhcp-client remove [find]
```

**b.** By default, MikroTik has a bridge covering ether2–ether5. Assign a temporary IP using any free subnet on any port (ether1–ether5) so you can access it via WinBox, WebFig, or SSH.

Example:
```
/ip address add address=10.254.50.2/30 interface=ether4 disabled=no
```

Then add a firewall rule to allow TCP access for SSH and the MikroTik default management port
```
/ip firewall filter add chain=input action=accept protocol=tcp src-address=10.254.50.1 dst-port=22,8291 place-before=0 comment="Temporary Management
```

Make sure the temporary IP assigned in the example above can be pinged from the laptop you'll use to perform the configuration.

**c.** Remove the default bridge interface, the `dhcp-server`, and the IP address assigned to the bridge

```
/ip dhcp-server remove [find]
/ip dhcp-server network remove [find]
/ip dhcp-client remove [find]
/interface bridge port remove [find]
/ip address remove [find interface=bridge]
/interface bridge remove [find]
```

After this step, access to the MikroTik device will be lost. To reconnect, use the temporary IP address from before.

**d.** By default, the Routerboard does not allow the ports used by the RIP and OSPF protocols, so they must be allowed manually via `/ip firewall`

For RIP
```
/ip firewall filter add chain=input action=accept protocol=udp dst-port=520 in-interface=<ethernet port used for RIP routing> place-before=6
```

For OSPF
```
/ip firewall filter add chain=input action=accept protocol=ospf in-interface=<ethernet port used for OSPF routing> place-before=6
```

**e.** To access the configuration page via WinBox, ensure that the Ethernet interface on your local laptop is not in a `DOWN` state.

**f.** A single Ethernet interface can have more than one IPv4 address.

#### 0.5 Usage Tutorial

You may follow this tutorial if you have access to use a MikroTik device from the lab: [here](./Routerboard-Tambahan/README.md)

## 1. Firewall

### 1.1 Definition and Function

A firewall is a network security system used to protect a computer from various types of attacks originating from outside computers, based on predetermined security rules.

According to Wikipedia, a firewall is a protective wall or "fire wall" — a system designed to prevent unwanted access to or from an internal network.

Firewalls are necessary for security reasons, including protection against:

- Theft of data on the internal network
- Access to data by unauthorized parties
- Denial of Service

### 1.2 How It Works and Types

#### 1.2.1 How a Firewall Works

![firewall-wikipedia](https://upload.wikimedia.org/wikipedia/id/d/d6/Ilustrasi-Firewall.png?utm_source=id.wikipedia.org&utm_campaign=index&utm_content=thumbnail_unscaled&_=20070320110650)
(image source: Wikipedia)

A firewall is a mechanism for protecting computer network security by allowing network traffic deemed safe to pass through while blocking traffic deemed unsafe. This traffic control works by filtering data packets going in and out of the network.

"Good" data packets are allowed to pass through the network, while packets deemed "bad" are not allowed through. A firewall can be software or hardware with embedded software used to filter data packets. Typically, a firewall is implemented on a dedicated machine that sits at the gateway between a local network (a subnet) and another network (subnet). Firewalls are also commonly used to control who has access to a private network from outside parties.

Ways a firewall protects an internal computer network include:

- Rejecting and blocking data packets based on undesired source and destination.
- Rejecting and filtering data packets going from the internal network out to the internet. For example, when a network user tries to access an unsafe website.
- Rejecting and filtering data packets based on undesired content. For example, a firewall integrated into an antivirus will filter out and block files already infected with a virus from entering the internal network.
- Logging all network activity and firewall events.

#### 1.2.2 Types of Firewall

![firewall types](http://acw1-nt.wikidot.com/local--files/types-of-firewalls/firewallpix.jpg)

1. **Packet-Filtering Firewall**

    A type of firewall that inspects and compares the source address of a passing packet against rules or policies registered in the filtering firewall. This firewall type decides whether a data packet is allowed through or rejected. In terms of the OSI layers, this firewall operates at the network layer.

    On Linux, packet-filtering firewalls are built into the kernel (as a kernel module, or merged directly into the kernel) and can be configured using IPTables or firewalld, which are built-in application packages on Linux. The rules/policies for inspecting data packets are based on information captured from the packet header, including:

    - Source and destination IP address.
    - Source and destination TCP/UDP port number.
    - ICMP message type.

    On MikroTik, the packet-filtering firewall is likewise built into RouterOS and can be configured using the `/ip firewall <>` command.

2. **Application Filter Firewall**

    This firewall operates at the OSI application layer, so it can filter the applications used to access the internet. This firewall type is generally more expensive because it is more complex.

3. **Proxy Firewall**

    A proxy server facility uses an intermediary (proxy) as a bridge between the LAN and the WAN/internet. A proxy server generally operates at the application layer, which is why it's also referred to as an application firewall.

    Where a packet filter only filters received packets without modifying them, a proxy server receives and modifies the packet address by substituting it with the proxy server's own address, thereby hiding the real sender's address.

    To do this, a proxy server generally uses a method called Network Address Translation (NAT), which hides the private IP addresses used by the LAN. In addition to inspecting the packet address, a proxy server also inspects the packet's contents.

4. **Stateful Inspection Firewall**

    A firewall using the stateful inspection method operates between the data link and network layers of the OSI reference model. When a data packet is received, the first step stateful inspection takes is checking the packet header information against a state table to see whether a path already exists for that packet. If a path already exists, stateful inspection assumes the packet is allowed and forwards it to its destination. If no path exists yet, stateful inspection matches the data packet against the established security policy to determine whether the packet is permitted to be forwarded. Stateful inspection continuously monitors every connection and keeps a record in its state table.

For this Module 5, we'll be using MikroTik's built-in `firewall`, with `iptables` included as supplementary material — it is not part of the pre-practicum or practicum material.

### 1.3 iptables and MikroTik Firewall

#### 1.3.1 Chain Table Types

![chain tables types](https://musaamin.web.id/wp-content/uploads/2018/07/iptables-filter-nat-mangle-tables.png)

A chain is a point in the data packet flow where firewall rules are checked. Both iptables and the MikroTik firewall have the following built-in chains:

1. **INPUT**
    Inspects packets destined **for the router itself** (e.g. Winbox/SSH access to the router).

2. **OUTPUT**
    Inspects packets **generated by the router itself** that are about to leave (e.g. the router performing a ping outward) — processed before routing.

3. **FORWARD**
    Inspects packets that are **passing through / being forwarded** by the router from one network to another (e.g. traffic from a LAN client heading to the internet).

    This is the chain most commonly configured for inter-network firewalling. It is also used to filter packets headed to another NIC on the same server or host (only traffic that is forwarded/passed through the firewall).

4. **PREROUTING**
    Inspects packets **before** the routing decision is made; commonly used for NAT (DNAT) or mangle before the router decides where to forward the packet.

    This is the point where we can manipulate a network packet before it enters the routing decision — i.e., before it's decided whether the packet goes into our own Linux box or is simply "passing through."

    Used to translate addresses before the routing process occurs, by changing the packet's Destination IP.

5. **POSTROUTING**
    Inspects packets **after** the routing process is complete, right before the packet actually leaves the interface.
    Generally used for NAT (SNAT/masquerade) by changing the packet's source IP address.

On MikroTik, the `input`, `output`, and `forward` chains are used directly under `/ip firewall filter`, while the PREROUTING/POSTROUTING functions for NAT are mapped to the `dstnat` chain (at prerouting) and `srcnat` chain (at postrouting) under `/ip firewall nat`.

#### 1.3.2 Tables and Chains

Both iptables and MikroTik group rules into several *tables* based on their function, and each table only uses the chains relevant to it:

| Table | Function | Chains used |
|---|---|---|
| **filter** | Filters packets (accept/drop/reject) — the firewall's core function | INPUT, OUTPUT, FORWARD |
| **nat** | Network Address Translation — changes the source or destination IP/port | PREROUTING, POSTROUTING (+ OUTPUT) |
| **mangle** | Modifies packet headers (TTL, TOS, marking packets/connections for routing/QoS purposes) | PREROUTING, POSTROUTING, INPUT, OUTPUT, FORWARD |
| **raw** | Runs first, before connection tracking — typically used to exclude certain packets from tracking | PREROUTING, OUTPUT |

![tables and chains](https://help.mikrotik.com/docs/download/attachments/48660574/Pfd1.png?version=1&modificationDate=1608285888724&api=v2)

> iptables groups rules into several tables based on their function, and each table only uses the chains relevant to it.

**a. Filter table**

The filter table is iptables' default table (used automatically when no table is specified), responsible for filtering packets (accept/drop).

This table has several built-in chains: **INPUT**, **OUTPUT**, and **FORWARD**.

Example:

```bash
# Reject (DROP) all incoming packets from subnet 10.151.36.0/24
iptables -A INPUT -s 10.151.36.0/24 -j DROP

# Reject (DROP) outgoing packets destined for 10.151.36.5
iptables -A OUTPUT -d 10.151.36.5 -j DROP

# Allow (ACCEPT) forwarded packets originating from subnet 10.151.36.0/24
iptables -A FORWARD -s 10.151.36.0/24 -j ACCEPT
```

The equivalent implementation on MikroTik via `/ip firewall filter` (the `input`/`output`/`forward` chains replace the iptables filter table chains):

```
# Reject (drop) all incoming packets from subnet 10.151.36.0/24
/ip firewall filter add chain=input src-address=10.151.36.0/24 action=drop

# Reject (drop) outgoing packets destined for 10.151.36.5
/ip firewall filter add chain=output dst-address=10.151.36.5 action=drop

# Allow (accept) forwarded packets originating from subnet 10.151.36.0/24
/ip firewall filter add chain=forward src-address=10.151.36.0/24 action=accept
```

**b. NAT table**

The NAT table's function is to translate local network addresses as they pass through the firewall toward an outside network, via the PREROUTING (DNAT) and POSTROUTING (SNAT/masquerade) chains. A more detailed explanation of NAT is in Section 2.

Example of DNAT to forward HTTP traffic from the internet (eth0) to an internal server `10.151.73.98`:

```bash
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j DNAT --to-destination 10.151.73.98:80
```

The equivalent implementation on MikroTik via `/ip firewall nat` with `chain=dstnat` (replacing the PREROUTING chain in the iptables NAT table):

```
/ip firewall nat add chain=dstnat in-interface=eth0 protocol=tcp dst-port=80 action=dst-nat to-addresses=10.151.73.98 to-ports=80
```

Example of SNAT/masquerade so all outgoing packets through eth0 use eth0's IP as their source:

```bash
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

The equivalent implementation on MikroTik via `/ip firewall nat` with `chain=srcnat` and `action=masquerade` (replacing the POSTROUTING chain + MASQUERADE target in iptables):

```
/ip firewall nat add chain=srcnat out-interface=eth0 action=masquerade
```

On MikroTik, this table is accessed via a separate command: `/ip firewall filter`, `/ip firewall nat`, `/ip firewall mangle`, and `/ip firewall raw`.

**c. Mangle table**

The mangle table is responsible for modifying packet header contents (e.g. TTL, TOS) for QoS (Quality of Service) purposes, and can be attached to all five chains (PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING).

On MikroTik, these tables (plus raw) are accessed via separate commands: `/ip firewall filter`, `/ip firewall nat`, `/ip firewall mangle`, and `/ip firewall raw`.

#### 1.3.3 Rules

Every rule has a criteria (match) and a target (action). If a packet matches the criteria, the firewall executes the specified target; if it doesn't match, the firewall moves on to check the next rule, in order from top to bottom.

Commonly used targets in iptables:

| Target (iptables) | Equivalent action (MikroTik) | Description |
|---|---|---|
| ACCEPT | `action=accept` | Allows the data packet. |
| DROP | `action=drop` | Rejects the data packet without notifying the sender. |
| RETURN | `action=return` | Stops executing further rules on the current chain for that packet; control returns to the calling chain. |
| REJECT | `action=reject` | Rejects the packet and sends an error message back to the sender (e.g. ICMP unreachable). |
| MASQUERADE | `action=masquerade` | NAT table only; hides the packet's source behind the outgoing interface's dynamic IP. |
| REDIRECT | `action=redirect` | NAT table only; redirects the packet to the machine's own local IP (localhost). |
| *(no direct target, usually via the nftables module or the LOG chain)* | `action=log` | Logs the matching packet without stopping subsequent rule checks. |
| *(no direct target)* | `action=jump jump-target=<chain>` | Jumps to a custom chain for further inspection. |

Other full targets can be found in `man iptables-extensions`.

General iptables syntax:

```
iptables [-t table] command chain rules
```

If no table is specified, the default used is `filter`. The rule specification itself consists of `[matches...] [target]`, where a match is written as `-m matchname [options]` and a target as `-j targetname [options]`.

The most commonly used commands:

| Command (iptables) | Equivalent command (MikroTik) | Function |
|---|---|---|
| `-A`, `--append` | `/ip firewall filter add` | Adds a rule to the end of the chain |
| `-I`, `--insert` | `/ip firewall filter add place-before=<number>` | Inserts a rule at a specific position |
| `-D`, `--delete` | `/ip firewall filter remove <number>` | Deletes a rule from the chain |
| `-R`, `--replace` | `/ip firewall filter set <number> ...` | Replaces/modifies a rule at a specific position |
| `-L`, `--list` | `/ip firewall filter print` | Displays the list of rules in a chain |
| `-F`, `--flush` | `/ip firewall filter remove [find]` (removes all; there is no direct flush command) | Deletes all rules in a chain (or every chain if none is specified) |
| `-C`, `--check` | `/ip firewall filter print where ...` | Checks whether a rule already exists in the chain |

Commonly used rule parameters: `-p`/`--protocol` (protocol), `-s`/`--source` (source IP), `-d`/`--destination` (destination IP), `-i`/`--in-interface` and `-o`/`--out-interface` (incoming/outgoing interface), `-m`/`--match` (additional match module), `-j`/`--jump` (target). Each parameter can be negated by prefixing it with `!`.

Quick practical examples (bonus, optional):

```bash
iptables -L | grep policy                      # view the default policy of each chain
iptables --policy FORWARD ACCEPT                # change the default policy of a chain
iptables -A INPUT -s 10.151.36.201 -j ACCEPT    # ACCEPT a connection from a specific IP
iptables -A INPUT -s 10.151.36.0/24 -j DROP     # DROP a connection from a specific subnet
iptables -A INPUT -p tcp --dport 80 -j DROP     # DROP HTTP traffic (port 80)
iptables -F                                     # delete all rules
iptables -L                                     # view all active rules
sudo /sbin/iptables-save                        # save rules so they persist
```

The equivalent implementation of the examples above on MikroTik (`/ip firewall filter`):

```
/ip firewall filter print                                                      # view all rules, their chain and action (there's no separate per-chain default policy concept like iptables)
/ip firewall filter set [find chain=forward] action=accept                     # change the default action of a rule on the forward chain
/ip firewall filter add chain=input src-address=10.151.36.201 action=accept    # ACCEPT a connection from a specific IP
/ip firewall filter add chain=input src-address=10.151.36.0/24 action=drop     # DROP a connection from a specific subnet
/ip firewall filter add chain=input protocol=tcp dst-port=80 action=drop       # DROP HTTP traffic (port 80)
/ip firewall filter remove [find]                                              # delete all rules (equivalent to flush)
/ip firewall filter print                                                      # view all active rules
/export file=config1                                                           # save the configuration (including firewall rules) persistently, equivalent to iptables-save
```

Port-based rule testing can be done with netcat (`apk add netcat-openbsd` if not installed). Run `nc -l -p [PORT]` on the receiving side, then `nc [Receiver IP] [PORT]` on the sending node to test whether the connection is forwarded or blocked as per the configured rule.

#### 1.3.4 Logging Rules

To find out whether a firewall rule is actually hitting packets, we can log the packets that match it. There are two ways to do this on MikroTik:

1. `log=yes` on the firewall rule: the packet is logged, then processed according to that rule's action (e.g. `drop`).

2. `action=log` as a separate rule: this rule only logs and continues on to the next rule, so it must be placed **before** the `drop`/`accept` rule with the same criteria.

Use `log-prefix` to make the logs easy to filter.

| iptables | MikroTik |
|---|---|
| `-j LOG --log-prefix "BLOCK: "` | `action=log log-prefix="BLOCK: "` |
| (none, needs 2 rules: LOG then DROP) | `action=drop log=yes log-prefix="BLOCK: "` |

Example:

```bash
# iptables: log first, then drop
iptables -A INPUT -p tcp --dport 80 -j LOG --log-prefix "BLOCK-HTTP: "
iptables -A INPUT -p tcp --dport 80 -j DROP
```

```
# MikroTik: a single rule is enough
/ip firewall filter add chain=input protocol=tcp dst-port=80 action=drop log=yes log-prefix="BLOCK-HTTP: "
```

Viewing logs on MikroTik:

```
/log print                                # all logs
/log print where message~"BLOCK-HTTP"     # filter by prefix
/log print where topics~"firewall"        # all logs from the firewall
/log print follow                         # live view (Ctrl+C to stop)
/system logging print                     # check which topics are being logged
```

You can also check whether a rule is being hit by looking at its counters:

```
/ip firewall filter print stats
```

> [!NOTE]
> On iptables, logs are stored in the kernel log (`dmesg` or `/var/log/kern.log`).

### 1.4 Implementation on MikroTik-CHR

We'll use the following topology to implement Firewall and NAT. The NAT material will not be covered in the final practicum.

![firewall topology](./images/firewall-packet-filter-2.png)

1. Set Up the Non-Router Nodes

```
# Aegir
auto eth0
iface eth0 inet static
            address 10.254.1.2
            netmask 255.255.255.192
            gateway 10.254.1.1

# Yan
auto eth0
iface eth0 inet static
            address 10.254.1.3
            netmask 255.255.255.192
            gateway 10.254.1.1

# Iberia
auto eth0
iface eth0 inet static
            address 10.254.1.66
            netmask 255.255.255.192
            gateway 10.254.1.65

# Ursus
auto eth0
iface eth0 inet static
            address 10.254.1.67
            netmask 255.255.255.192
            gateway 10.254.1.65

# Kjerag

auto eth0
iface eth0 inet static
            address 10.254.1.130
            netmask 255.255.255.240
            gateway 10.254.1.129
```

2. Set Up the Router Nodes
```
# Kazdel

/system identity set name=Kazdel
/ip address add address=10.254.1.1/26 interface=ether2 disabled=no
/ip address add address=10.254.0.1/30 interface=ether3 disabled=no
/ip dhcp-client add interface=ether1 add-default-route=yes use-peer-dns=yes disabled=no

/routing rip instance add name=rip-instance afi=ip redistribute=connected,rip,dhcp originate-default=if-installed
/routing rip interface-template add interfaces=ether2,ether3 instance=rip-instance

# Lungmen
/system identity set name=Lungmen
/ip address add address=10.254.0.2/30 interface=ether1 disabled=no
/ip address add address=10.254.1.65/26 interface=ether2 disabled=no
/ip address add address=10.254.0.5/30 interface=ether3 disabled=no

/routing rip instance add name=rip-instance afi=ip redistribute=connected,rip,dhcp
/routing rip interface-template add interfaces=ether1,ether2,ether3 instance=rip-instance

# Columbia
/system identity set name=Columbia
/ip address add address=10.254.0.6/30 interface=ether1 disabled=no
/ip address add address=10.254.1.129/28 interface=ether2 disabled=no

/routing rip instance add name=rip-instance afi=ip redistribute=connected,rip,dhcp
/routing rip interface-template add interfaces=ether1,ether2 instance=rip-instance
```

3. Install nginx on Aegir

To demonstrate the firewall at work, we'll install a simple web server using nginx

```
echo "nameserver 8.8.8.8" > /etc/resolv.conf
apk update

mkdir -p /root/myweb
touch /root/myweb/index.html

cat > /root/myweb/index.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aegir Web Server</title>
    <style>
        body {
            font-family: sans-serif;
            background: #101820;
            color: #f2f2f2;
            display: grid;
            place-items: center;
            min-height: 90vh;
        }
        main {
            text-align: center;
            padding: 2rem;
            border: 1px solid #52616b;
            border-radius: 12px;
        }
        h1 { color: #66d9ef; }
    </style>
</head>
<body>
    <main>
        <h1>Aegir Web Server</h1>
        <p>HTTP service is running successfully.</p>
        <p>Server: Aegir</p>
        <p>Address: 10.254.1.2</p>
    </main>
</body>
</html>
EOF

touch /root/myweb/nginx.conf
cat > /root/myweb/nginx.conf <<'EOF'
server {
    listen 80;
    server_name aegir;

    root /root/myweb;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

nginx -c /root/myweb/nginx.conf
```

4. Configure the Firewall on Kazdel

Here, Kazdel will block the subnet `10.254.1.128/28` (behind Columbia) from accessing the web server running on Aegir (TCP port 80)

```
/ip firewall filter add chain=forward src-address=10.254.1.128/28 dst-address=10.254.1.2 protocol=tcp dst-port=80 action=drop
```

Alternatively, you can add the `log=yes` option to log the packets being forwarded through the Kazdel node

```
/ip firewall filter set numbers=0 log=yes log-prefix="BLOCK-HTTP: "
```

![kazdel firewall](./images/firewall-packet-filter-3.png)

![kazdel firewall log](./images/firewall-packet-filter-3b.png)

5. Configure the Firewall on Columbia

Here, the SSH service (port 22) on Kjerag may only be accessed from Lungmen's LAN subnet (`10.254.1.64/26`); every other subnet will be blocked (dropped),

```
/ip firewall filter add chain=forward src-address=!10.254.1.64/26 dst-address=10.254.1.130 protocol=tcp dst-port=22 action=drop
```

```
/ip firewall filter set numbers=0 log=yes log-prefix="BLOCK-SSH: "
```

![columbia firewall](./images/firewall-packet-filter-4.png)

![columbia firewall](./images/firewall-packet-filter-4b.png)

6. Configure the Firewall on Lungmen
We'll also block (drop) ICMP requests/connections coming from any subnet other than Lungmen's LAN.

```
/ip firewall filter add chain=forward src-address=!10.254.1.64/26 dst-address=10.254.1.130 protocol=icmp action=drop
```

```
/ip firewall filter set numbers=0 log=yes log-prefix="BLOCK-ICMP: "
```

![lungmen firewall](./images/firewall-packet-filter-5.png)

![lungmen firewall](./images/firewall-packet-filter-5b.png)

![lungmen firewall](./images/firewall-packet-filter-5.png)

7. To test the firewall on Kazdel, we'll use the Kjerag node to curl Aegir
```
curl -L 10.254.1.2
```

![test curl](./images/firewall-packet-filter-7.png)

It should hang and eventually time out if left running.

For the ICMP rule, you can test by pinging from Aegir or Yan toward `10.254.1.130`
```
# Aegir or Yan
ping 10.254.1.130
```

![test ping ICMP](./images/firewall-packet-filter-6.png)

And for SSH, we'll test using NC (netcat); here nc temporarily stands in for a real SSH server (it just opens and listens on port 22/tcp)
```
# Kjerag
nc -lvnp 22

# Iberia
nc -vz 10.254.1.130 22

# Yan
nc -vz 10.254.1.130 22
```

![test SSH or port 22](./images/firewall-packet-filter-8.png)
![test SSH or port 22](./images/firewall-packet-filter-9.png)

8. Verify via the log

```
/log print where message~"BLOCK"
```

Example on the Lungmen router
![drop icmp](./images/firewall-packet-filter-10.png)

## 2. Network Address Translation (NAT)

### 2.1 Definition (+ NAT64)

According to Wikipedia, **Network Address Translation** (NAT) is a method for mapping one IP address space to another by modifying network address information in the IP header of a packet while it transits a traffic routing device.

This technique was originally used to avoid having to assign a new address to every host when a network was moved, or when the upstream Internet Service Provider (ISP) changed but couldn't route that network's address space.

NAT is a popular and important tool for conserving global address space amid IPv4 address exhaustion *(IPv4 only has about 4 billion addresses)*. A single IP address that is routable on the Internet, sitting on a NAT gateway, can be used by an entire private network.

With this, NAT allows many devices on a local network to share one (or a small number of) public IP address(es), while hiding the internal address structure from the outside network.

On MikroTik, NAT is configured via `/ip firewall nat` and uses two main chains:

- **srcnat**

    Changes the packet's source address/port, used when traffic leaves the LAN heading to the internet (this chain sits at postrouting).

- **dstnat**
    Changes the packet's destination address/port, used to direct traffic from outside toward a specific device on the LAN (this chain sits at prerouting), e.g. port forwarding.

**NAT64** is a special translation mechanism that bridges IPv6 networks with IPv4 networks, allowing a client that only has an IPv6 address to still access services that are only available over IPv4.

NAT64 is usually paired with DNS64, which makes it appear as though an IPv4 server has an IPv6 address, so that an IPv6-only client can connect without any additional configuration.

### 2.2 Static NAT and Dynamic NAT

- **Static NAT**

    Static NAT has a fixed, one-to-one (1:1) mapping between a single private IP address and a single specific public IP address, configured **manually** and **unchanging**. Generally used for servers that must always be reachable from outside at a consistent address, such as an internal web server or mail server.

- **Dynamic NAT**
    Dynamic NAT maps a private IP to one of a pool of available public IPs, chosen **dynamically** as needed and released once the connection ends. Unlike static NAT, the mapping isn't fixed and depends on the availability of IPs in that pool.

### 2.3 PAT / NAT Overload

**PAT**, or **Port Address Translation** — often also called **NAT Overload** — is a form of NAT that allows many devices on a local network to share a single public IP address simultaneously, distinguishing each connection by a different port number.

This is the most common type of NAT used in homes and small offices, and on MikroTik it is implemented via the `action=masquerade` rule on the `srcnat` chain.

### 2.4 CGNAT

**CGNAT (Carrier-Grade NAT)** is a large-scale implementation of NAT carried out by an Internet Service Provider (ISP), where many customers, each with their own private IP, are made to share a small number of public IP addresses on the ISP's side.

The ISP then adds one more layer of NAT on top of the NAT already performed by the customer's own router. ISPs use CGNAT to conserve the increasingly limited allocation of public IPv4 addresses; however, it comes with drawbacks such as difficulty hosting a server from the customer's side, problems with applications that need a direct connection (P2P, online gaming), and difficulty tracing the source of traffic since one public IP is shared by many customers at once.

### 2.5 Implementation

| Command | Description |
|---|---|
| `/interface list add <>` | Creates a new interface list (e.g. LAN or WAN) so NAT rules can refer to a group of interfaces instead of a single physical interface. |
| `/interface list member <>` | Adds an interface (e.g. ether1 for WAN) as a member of an existing interface list. |
| `/interface list print` | Shows the list of interface lists and their members, to confirm the WAN/LAN interfaces are grouped correctly before being used in a NAT rule. |
| `/ip firewall nat add chain=<>` | Adds a new rule to the nat table, with `chain=srcnat` for source address translation (e.g. `action=masquerade` so the LAN can access the internet) or `chain=dstnat` for destination address translation (e.g. port forwarding to a server on the LAN). |
| `/ip firewall nat print` | Shows all registered NAT rules along with their order number, to check the order and configuration of the srcnat/dstnat rules already created. |
| `/ip firewall nat remove` | Deletes one or more NAT rules by their order number (e.g. `/ip firewall nat remove 0`). |
| `/ip firewall nat disable` | Temporarily disables a NAT rule without deleting it, useful for testing the effect of a rule (e.g. temporarily turning off masquerade) without losing its configuration. |

We'll use the same topology as the Firewall section (1.4) to implement NAT. Kazdel acts as the gateway/edge router, with `ether1` connected to the "internet" (WAN) via DHCP, and `ether2`/`ether3` facing the LAN networks (Aegir, Yan, and the networks behind Lungmen/Columbia).

**1.** Create WAN and LAN interface lists on Kazdel

Before creating a NAT rule, group the interfaces into lists so the rules are easier to read and don't rely directly on physical interface names.

```
# Kazdel
/interface list add name=WAN
/interface list add name=LAN

/interface list member add list=WAN interface=ether1
/interface list member add list=LAN interface=ether2
/interface list member add list=LAN interface=ether3

/interface list print
/interface list member print where name=WAN
/interface list member print where name=LAN
```

![interface adding member](./images/nat-configuration-1.png)

![interface list](./images/nat-configuration-2a.png)

![interface list member](./images/nat-configuration-2b.png)

2. Set Up Source NAT (Masquerade) on Kazdel

So that every host on the LAN (Aegir, Yan, and the subnets behind Lungmen/Columbia via RIP) can access the "internet" through Kazdel's `ether1` using one shared public/WAN IP:

```
# Kazdel
/ip firewall nat add chain=srcnat out-interface-list=WAN action=masquerade 
```

![srcnat masquerade kazdel](./images/nat-configuration-3.png)

3. Testing Source NAT

Perform a ping/curl from Aegir or Yan toward an address outside the network (e.g. a public DNS server or a host simulating the internet behind `ether1`), then check that the connection is logged as translated on Kazdel:

```
# Aegir or Yan
ping 8.8.8.8
curl -I https://example.com
```

```
# Kazdel
/ip firewall connection print where nat-src-address!=""
```

![ping from aegir](./images/nat-configuration-4a.png)

![test masquerade](./images/nat-configuration-4b.png)

4. Set Up Destination NAT (Port Forwarding) on Kazdel

Next, we'll publish the nginx web server running on Aegir (`10.254.1.2:80`) so it can be accessed from outside (WAN) via Kazdel's IP/port, e.g. port `8080`:

```
# Kazdel
/ip firewall nat add chain=dstnat in-interface-list=WAN protocol=tcp dst-port=8080 \
    action=dst-nat to-addresses=10.254.1.2 to-ports=80 comment="Port forward to Aegir web server"
```

![dstnat kazdel](./images/nat-configuration-5a.png)
![dstnat kazdel](./images/nat-configuration-5b.png)

> [!TIP]
> Make sure the `forward` rule in the firewall filter (Section 1) doesn't block this new traffic. If there's an overly broad `drop` rule on the `forward` chain, add an `accept` rule for port `8080` traffic before that drop rule, or use `place-before`.

5. Testing Destination NAT

From a node outside Kazdel's network (simulating an "internet client" — e.g. Kjerag, or another host only connected via `ether1`), curl toward Kazdel's WAN IP on port `8080`:

```
# Kjerag (or a node simulating a WAN client)
curl -L http://<Kazdel-WAN-IP>:8080
```

![test dstnat](./images/nat-configuration-5c.png)

The response received should be Aegir's index.html page ("Aegir Web Server"), even though the request was sent to Kazdel's IP and port — this proves the request was successfully dst-nat'ed to `10.254.1.2:80`.

![test from local browser](./images/nat-configuration-6.png)

6. Verifying the NAT Rules

```
# Kazdel
/ip firewall nat print
```

![nat print kazdel](./images/nat-configuration-7.png)

Note the rule order: the `dstnat` rule executes first (since it's at *prerouting*, before the routing decision), and only afterward does the `srcnat` rule (at *postrouting*, after routing is complete) process the reply packet on its way back out to the WAN.
