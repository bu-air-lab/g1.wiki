Welcome to the Unitree G1 wiki!

# Introduction

Unitree G1 is a high-performance bipedal robot developed by [Unitree Robotics](https://www.unitree.com/) and is suitable for educational, research, and development applications.
This wiki aims to assist new students participating in the lab to learn the G1 from basic operation to advanced control and application, and to operate and develop the G1 smoothly.

This wiki will provide a step-by-step explanation of the following:
* Introduction to G1
* Initial setup and Wi-Fi/SSH connection
* How to install the SDK and work with ROS
* How to write basic walking and control programs
* Examples of using sensors such as cameras and LiDAR
* Troubleshooting

## Prerequisite Knowledge
To make use of this wiki, the following basic knowledge will facilitate your understanding:
* Basic Linux (Ubuntu) operation
* Elementary programming in Python or C++
* Basic concepts of ROS (Robot Operating System)

## System Requirements
| Item              | Recommended Configuration                     |
|-------------------|-----------------------------------------------|
| Development PC OS | Ubuntu 22.04 LTS (compatible with ROS Humble) |
| ROS Version       | ROS2 Humble                                   |
| G1 Control SDK    | Unitree SDK (Python/C++)                      |
| Network Setup     | Ethernet, Router, or local Wi-Fi connection   |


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
