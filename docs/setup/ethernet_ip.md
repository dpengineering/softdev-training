---
title: Set Your Ethernet IP Address
parent: Setup
nav_order: 1
---

# Set Your Ethernet IP Address

Every Pi that runs the DPEA image has the address 172.17.21.2 on its Ethernet port. Your computer can only reach that address if its own Ethernet port has an address on the same network.

This page gives the Ethernet port of your computer the address 172.17.21.1. Your Wi-Fi does not change, so the internet still works.

{: .warning }
This page is for your own computer. Do not change the network settings of a DPEA workstation.

## The values

| Setting | Value |
|:--|:--|
| IP address | 172.17.21.1 |
| Subnet mask | 255.255.252.0 |
| Subnet prefix length (some Windows versions ask for this, not the mask) | 22 |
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

## Windows 10

1. Connect the Ethernet cable from your computer to the Pi.
2. Press Win + I to open **Settings**.
3. Click **Network & Internet**, then click **Ethernet**.
4. Click the name of the connection.
5. Below **IP settings**, click **Edit**.
6. Change **Automatic (DHCP)** to **Manual**.
7. Turn on **IPv4**.
8. Type 172.17.21.1 in **IP address** and 22 in **Subnet prefix length**.
9. Leave **Gateway** and **Preferred DNS** empty.
10. Click **Save**.

## If Windows Settings does not save

Some Windows versions do not save a manual address that has no gateway. Use the Control Panel.

1. Press Win + R, type ncpa.cpl, and press Enter.
2. Right-click the Ethernet adapter and choose **Properties**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** and click **Properties**.
4. Select **Use the following IP address**.
5. Type 172.17.21.1 in **IP address** and 255.255.252.0 in **Subnet mask**. Leave **Default gateway** empty.
6. Click **OK**, then click **Close**.

## Check the connection

1. Make sure that the Pi has power. Wait about one minute for it to start.
2. Open a terminal. On Windows, open PowerShell.
3. Ping the Pi:

   ```bash
   ping 172.17.21.2
   ```

4. Look for replies that show a time, for example time=1.8 ms. On macOS, press Ctrl + C to stop the ping.

If you see Request timed out or no replies, check the cable and the values. Make sure that you changed the adapter that the cable connects to.

## Use the port on a normal network again

The manual address stays on that port or adapter. To use the port on a normal network, change the setting back:

- **macOS:** Set **Configure IPv4** to **Using DHCP**.
- **Windows:** Set **IP assignment** to **Automatic (DHCP)**.
