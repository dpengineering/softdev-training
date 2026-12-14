---
title: Set Your Ethernet IP Address
parent: Setup
nav_order: 1
---

# Set Your Ethernet IP Address

Every Pi that runs the DPEA image has the address 172.17.21.2 on its Ethernet port. Your computer can only reach that address if its own Ethernet port has an address on the same network.

This page gives the Ethernet port of your computer the address 172.17.21.1. Your Wi-Fi does not change, so the internet still works.

## The values

| Setting | Value |
|:--|:--|
| IP address | 172.17.21.1 |
| Subnet mask | 255.255.252.0 |
| Prefix length (the same mask in short form) | 22 |
| Router or gateway | Leave empty |
| DNS | Leave empty |

## macOS

1. Connect the Ethernet cable from your computer to the Pi. If your computer has no Ethernet port, use a USB Ethernet adapter.
2. Open the Apple menu and choose **System Settings**.
3. Click **Network**.
4. Click the Ethernet service. An adapter can have a different name, for example USB 10/100/1000 LAN.

   <!-- Screenshot: the Network list with the Ethernet service selected.
   ![Network settings on macOS](../assets/Images/MacNetworkEthernet.png)
   -->

5. Click **Details**, then click **TCP/IP**.
6. Set **Configure IPv4** to **Manually**.
7. Type 172.17.21.1 in **IP address** and 255.255.252.0 in **Subnet mask**. Leave **Router** empty.

   <!-- Screenshot: the TCP/IP tab with the values typed in.
   ![Manual IP address on macOS](../assets/Images/MacEthernetManualIP.png)
   -->

8. Click **OK**.

## Windows 11

1. Connect the Ethernet cable from your computer to the Pi. If your computer has no Ethernet port, use a USB Ethernet adapter.
2. Press Win + I to open **Settings**.
3. Click **Network & internet**, then click **Ethernet**. If you see more than one Ethernet adapter, click the one that connects to the Pi.
4. Find **IP assignment** and click **Edit**.
5. Change **Automatic (DHCP)** to **Manual**.
6. Turn on **IPv4**.
7. Type 172.17.21.1 in **IP address**.
8. Type 255.255.252.0 in **Subnet mask**. If the box has the name **Subnet prefix length**, type 22.
9. Leave **Gateway** and **Preferred DNS** empty.
10. Click **Save**.

## Linux

These steps use nmcli, the command line tool of NetworkManager. Most desktop versions of Linux have it.

1. Connect the Ethernet cable from your computer to the Pi.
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

{: .note }
If your computer does not have nmcli, run `sudo ip addr add 172.17.21.1/22 dev enp3s0` with your device name. This address only stays until you restart the computer.

## Check the connection

1. Make sure that the Pi has power. Wait about one minute for it to start.
2. Open a terminal. On Windows, open PowerShell.
3. Ping the Pi:

   ```bash
   ping 172.17.21.2
   ```

4. Look for replies that show a time, for example time=1.8 ms. On macOS and Linux, press Ctrl + C to stop the ping.

If you see Request timed out or no replies, check the cable and the values. Make sure that you changed the adapter that the cable connects to.

## Use the port on a normal network again

The manual address stays on that port or adapter. To use the port on a normal network, change the setting back:

- **macOS:** Set **Configure IPv4** to **Using DHCP**.
- **Windows:** Set **IP assignment** to **Automatic (DHCP)**.
- **Linux:** Run `nmcli connection delete dpea-pi`.
