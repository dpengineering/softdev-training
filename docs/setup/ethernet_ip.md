---
title: Set Your Ethernet IP Address
parent: Setup
nav_order: 1
---

# Set Your Ethernet IP Address

This page gives the Ethernet port of your computer the address 172.17.21.1, so that it can reach a Pi at 172.17.21.2.

## The values

| Setting | Value |
|:--|:--|
| IP address | 172.17.21.1 |
| Subnet mask | 255.255.252.0 |
| Prefix length (the same mask in short form) | 22 |
| Router or gateway | Leave empty |
| DNS | Leave empty |

## macOS

1. Connect your computer to the Pi via Ethernet.
2. Open the Apple menu and choose **System Settings**.
3. Click **Network**.
4. Click the Ethernet service. An adapter can have a different name, for example USB 10/100/1000 LAN.
5. Click **Details**, then click **TCP/IP**.
6. Set **Configure IPv4** to **Manually**.
7. Type 172.17.21.1 in **IP address** and 255.255.252.0 in **Subnet mask**. Leave **Router** empty.
8. Click **OK**.

   ![The Ethernet service on macOS with the manual address](images/MacOSNetwork.png)

## Windows 11

1. Connect your computer to the Pi via Ethernet.
2. Open **Settings > Network & internet > Ethernet**.
3. If you see more than one Ethernet adapter, click the one that connects to the Pi.
4. Find **IP assignment** and click **Edit**.
5. Change **Automatic (DHCP)** to **Manual**.
6. Turn on **IPv4**.
7. Type 172.17.21.1 in **IP address**.
8. Type 255.255.252.0 in **Subnet mask**. If the box has the name **Subnet prefix length**, type 22.
9. Leave **Gateway** and **Preferred DNS** empty.
10. Click **Save**.

## Linux

1. Connect your computer to the Pi via Ethernet.
2. Open a terminal and list the network devices:

   ```bash
   nmcli device status
   ```

3. Find the row with the type ethernet. Its first column is the device name, for example enp3s0 or eth0.
4. Make a connection with the manual address. Type your device name in place of enp3s0:

   ```bash
   nmcli connection add type ethernet ifname enp3s0 con-name dpea-pi ipv4.method manual ipv4.addresses 172.17.21.1/22
   ```

5. Turn on the connection:

   ```bash
   nmcli connection up dpea-pi
   ```

## Check the connection

Ping the Pi via your terminal:

```bash
ping 172.17.21.2
```

Replies with a time show that the connection works.

## Undo the change

- **macOS:** Set **Configure IPv4** to **Using DHCP**.
- **Windows:** Set **IP assignment** to **Automatic (DHCP)**.
- **Linux:** Run `nmcli connection delete dpea-pi`.
