# G1 Initial Setup
This section guides you through the necessary preparations to get your Unitree G1 robot up and running.

## Required Items
Before you begin, ensure you have the following:

Item | Notes
-- | --
Unitree G1 Robot | Ensure battery is charged
Development PC | Ubuntu 22.04 LTS recommended
Power Adapter + Cables | For charging the robot
Wi-Fi Router or Hotspot | Required for network connection
USB-C to Ethernet Adapter | For initial static IP setup if needed
Unitree App (optional) | Available on Android for initial control

## Powering on the G1

1. Insert the battery into the robot and press the power button until the lights turn on. One short press and one long press.
2. Wait until the startup sequence completes (LED indicators stabilize).
3. The robot enters default pose.

## Connecting to Wi-Fi
There are two main methods:
### A. Via Unitree App (Easy Setup)
  1. Connect your phone to the G1's hotspot (SSID: <code inline="">G1-XXXX</code>).
  2. Open the app → "Device" tab → select the G1 unit.
  3. Go to "Wi-Fi Settings" and provide your router credentials.
  4. Once connected, the G1 will be on the same network as your development PC.
### B. Manual via Static IP (Advanced)
  1. Connect your PC directly to the G1 via USB-Ethernet adapter.
  2. Set your PC’s IP to <code inline="">192.168.123.xxx</code>.
  3. SSH into the G1:
     ```bash
     ssh unitree@192.168.123.161
     ```
     Password (default): <code inline="">123</code>
     Use <code inline="">nmtui</code> or edit <code inline="">/etc/netplan/</code> files to add your Wi-Fi credentials.

## SSH Access
Once G1 is on the same Wi-Fi as your development PC:
<pre><code class="language-bash">ssh unitree@&lt;G1-IP-address&gt;
# Default password: 123
</code></pre>

If unsure about the IP, check your router's DHCP client list or use a network scanner like <code inline="">nmap</code>.

## Firmware Check &amp; Update (Optional)
> Note: Firmware updates may be unstable. Check Unitree forums or support before proceeding.

### To check the firmware version:

<code class="language-bash">cat /etc/g1_version

### To update firmware:

Use the Unitree App or official USB tool (if provided).

Be cautious: updating firmware may brick the robot if interrupted.
