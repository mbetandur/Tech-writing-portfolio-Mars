# Troubleshooting Guide: "Connected, No Internet" on Windows 11

**Portfolio Context:** Written for non-technical remote employees and Tier 1 Help Desk technicians to deflect Tier 2 network escalations using a structured bottom-up isolation workflow (physical link → DHCP/local IP → DNS resolution).

---

## Overview
If your Wi-Fi or Ethernet icon shows **Connected, no internet**, your computer is communicating with your local router, but traffic cannot reach external websites. Follow these steps in order to isolate and resolve the issue.

## Quick Check: Is It Just One App or Website?
Before changing network settings, confirm the scope of the outage:

* Open a different browser or visit a reliable external site (such as `example.com`).
* If only one application (such as Slack, Outlook, or an internal portal) fails to load while websites work normally, the issue is likely an application outage or VPN tunnel drop—not your internet connection.

---

## Step 1: Verify Physical and Local Link Status
Confirm your device has a stable link to your local router or switch.

* **For Wi-Fi connections:**
  1. Select the **Network** icon on the right side of the taskbar.
  2. Toggle **Wi-Fi** off, wait 10 seconds, and toggle it back on.
  3. Confirm you are connected to your primary network—not a guest network or mobile hotspot.

* **For wired (Ethernet) connections:**
  1. Unplug the Ethernet cable from both your computer and your router or wall jack, then firmly re-seat both ends until they click.
  2. Check the Ethernet port LEDs: a solid green or amber light indicates a physical link; a blinking light indicates active data transfer.

---

## Step 2: Renew Your Local IP Address
Your router uses DHCP to assign your computer a local address. If that lease expires or conflicts with another device, external traffic stops.

1. Right-click the **Start** button and select **Terminal** (or **Command Prompt**).
2. Run the following commands one at a time, pressing **Enter** after each:
   ```cmd
   ipconfig /release
   ipconfig /renew
   ```
3. Wait 10–15 seconds for the command to finish, then review the **IPv4 Address** line:
   * **Expected result:** An address starting with `192.168.x.x`, `10.x.x.x`, or `172.16.x.x`.
   * **If you see `169.254.x.x`:** Your computer could not reach the DHCP server. Restart your router and wait 2 minutes before testing again.

---

## Step 3: Flush the DNS Cache and Test Resolution
If you have a valid IPv4 address but web pages still will not load, your computer may be holding outdated DNS records, or your ISP's DNS server may be unresponsive.

1. In the same **Terminal** window, clear your local DNS cache:
   `ipconfig /flushdns`
2. Test whether you can reach an external server directly by IP address (bypassing DNS):
   `ping 8.8.8.8`
3. Interpret the result:

| Ping Result (`8.8.8.8`) | What It Means | Next Action |
| :--- | :--- | :--- |
| **Reply from 8.8.8.8** (`0% loss`) | Your internet connection works; DNS name resolution is failing. | Switch your adapter's DNS settings to `8.8.8.8` (Primary) and `1.1.1.1` (Secondary), then retest your browser. |
| **Request timed out** (`100% loss`) | Traffic is blocked from leaving your local network. | Power-cycle your modem and router (unplug for 30 seconds). If the issue persists, escalate to your ISP or IT Help Desk. |

---

## When to Contact IT Support
If you complete Steps 1–3 and still cannot reach external websites, open a support ticket and include:

* Your connection type (**Wi-Fi** or **Ethernet**)
* Your current **IPv4 Address** from Step 2
* The **Ping Result** (`Reply` or `Request timed out`) from Step 3
* Whether other devices on the same network are affected
