Welcome to the homelab wiki!

Status: Draft
Last updated: 2026-12-11

Hardware: Protectli [MODEL, for example VP2430e]
OPNsense version: [VERSION]

Note: This is a public repo. IP addresses, MAC addresses, serial numbers and passwords are
redacted or left as placeholders. Keep real values in a private file listed in .gitignore.
Install OPNsense on the Protectli to replace the ISP router as the network router and firewall.
It provides routing, NAT, DHCP, DNS and firewall rules.

Protectli with power adapter
USB flash drive, 8 GB or larger (installer)

A second computer to prepare the USB drive and reach the web interface

Two Ethernet cables
Monitor and keyboard, or a serial console cable
Modem or upstream network for the WAN port

[ ] Record the Protectli model, serial number and MAC addresses in the private inventory.
[ ] Label the ports (WAN, LAN) on the case.
[ ] Decide on the interface plan:

Port Role Notes
Port 1 WAN Connects to modem or upstream router
Port 2 LAN Connects to switch (trunk)
Ports 3 and 4 Spare Unused for now
(Check the port numbering against the Protectli manual. It may not match the OPNsense
interface names.)

OPNsense Installation on Protectli
1. Goal
2. What You Need
3. Pre-Install Notes

1. Download the OPNsense image from the official site (opnsense.org/download). Choose
architecture amd64 and image type dvd (ISO) or vga (USB image).

2. Download the checksum file from the same page.

3. Verify the checksum:
Linux or macOS: sha256sum <image file> and compare it with the published value.
Windows: Get-FileHash <image file> -Algorithm SHA256

4. Decompress the image if it is compressed (.bz2).

5. Write the image to the USB drive with Balena Etcher, Rufus or dd. Double check the target
disk before writing.

6. Eject the USB drive safely.
1. Connect the monitor and keyboard, or connect the serial console.
2. Insert the USB drive.
3. Power on and open the BIOS setup or boot menu. The key depends on the model, so check
the Protectli documentation (commonly Del, F10 or F11).
4. Select the USB drive as the boot device.
5. Optional BIOS checks:
[ ] Confirm AES-NI is enabled.
[ ] Set power on after power loss to ON.
[ ] Check the boot order after installation.

1. At the login prompt of the live environment, log in as installer with the default installer
password from the OPNsense docs. Do not use this account on the installed system.
2. Choose the keymap.
3. Choose Install (ZFS) for a stable file system, or UFS if you prefer.
4. Select the internal disk (SSD or mSATA). Confirm that all data on it will be erased.
5. Set a strong root password and store it in a password manager.
6. Let the installation complete.
7. Select Reboot, and remove the USB drive when the system restarts.
4. Prepare the Installer
5. Boot the Protectli from USB
6. Run the Installer
1. After boot, the console menu appears.
2. Choose option 1, Assign Interfaces.
3. Skip LAGG and VLAN setup for now.
4. Assign the WAN interface to the port connected to the modem.
5. Assign the LAN interface to the port connected to your laptop or switch.
6. Confirm and let it apply.
7. Choose option 2, Set interface IP address, to confirm the LAN address: [REDACTED].

1. Connect a laptop to the LAN port.
2. Set the laptop to automatic DHCP, or a static IP in the same subnet.
3. Open the web interface at https://[LAN-IP-REDACTED].
4. Accept the self-signed certificate warning.
5. Log in as root with the password you set.

1. General: set the hostname (for example fw-core-01), domain, and DNS servers.
2. Time: set the time zone and NTP.
3. WAN: choose DHCP for Xfinity, or the type your ISP uses.
4. LAN: confirm the LAN address ([REDACTED]) and subnet.
5. Root password: confirm it.
6. Apply and reload.
[ ] Update firmware: System > Firmware > Check for Updates, then apply and reboot.
[ ] Back up the configuration: System > Configuration > Backups. Store it privately, not in
the public repo.
[ ] Create a non-root admin user and use strong passwords.
[ ] Restrict web GUI access to the LAN or management VLAN.
[ ] Enable HTTPS only and disable unused services.
[ ] Turn on automatic configuration backups if available.
[ ] Review default firewall rules. The default is deny all inbound on WAN.
[ ] Enable hardware features such as AES-NI in System > Settings > Miscellaneous.
7. First Boot and Interface Assignment
8. Connect and Log In
9. Setup Wizard
10. Post-Install Hardening

1. Connect the modem to the WAN port, and the switch uplink (switch port 1) to the LAN
port.
2. If the modem is also a router, enable bridge mode first or expect double NAT.
3. Reboot the modem so it picks up the new device, if required.
4. Test internet access from a client.
5. Add VLAN interfaces and DHCP scopes later, following the IP and VLAN plan in the
private file.
[ ] WAN has a public or upstream address.
[ ] A LAN client gets a DHCP lease.
[ ] A client can ping an outside address and resolve names.
[ ] The web GUI is reachable only from the LAN.
[ ] Firmware is up to date.
[ ] A configuration backup is saved privately.
Problem Likely cause Fix
USB does not boot
Wrong boot device or image
type
Pick the USB in the boot menu, rewrite with the vga or
dvd image
No WAN address
Modem not ready or double
NAT
Reboot the modem, check cable and WAN interface
Cannot reach web
GUI
Wrong client IP or interface
Set the client to DHCP, check LAN assignment from the
console
Locked out Firewall rule or IP change
Use the console menu to reset the interface IP or
restore a backup
Slow throughput
Hardware offload or CPU
limits
Check CPU use, update firmware, review IDS settings
Date Change Notes
2026-12-11 Guide created Draft
11. Network Cutover Notes
12. Verification
13. Troubleshooting
14. Changelog

OPNsense documentation: https://docs.opnsense.org
Protectli documentation: https://protectli.com/kb
15. References