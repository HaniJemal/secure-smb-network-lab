# Build Guide

Steps to reproduce the stage 1 lab. Problems that came up along the way are in [troubleshooting.md](troubleshooting.md).

## 1. pfSense VM

1. Create a VM with type BSD and version FreeBSD (64-bit), 2 GB RAM, 16 GB disk.
2. Enable I/O APIC under Settings > System > Motherboard.
3. Configure three adapters: Adapter 1 NAT, Adapter 2 Internal Network `staff`, Adapter 3 Internal Network `dmz`.
4. Download the pfSense CE 2.7.2 legacy DVD ISO. Compare the SHA256 hash of the `.gz` file with the `.sha256` file for the same version, then decompress it.
5. Install with the classic installer.
6. Assign interfaces: WAN to em0, LAN to em1, OPT1 to em2.
7. Set LAN to 10.0.10.1/24 with DHCP from 10.0.10.100 to 10.0.10.200. Set OPT1 to 10.0.50.1/24 with no DHCP.
8. Take a snapshot as a recovery point.

## 2. Staff client

1. Create an Ubuntu VM with 2 CPUs and 4 GB RAM, I/O APIC enabled, attached only to the `staff` network. Leave Guest Additions unticked during installation and install them afterwards.
2. Confirm the client receives 10.0.10.100/24 by DHCP with gateway 10.0.10.1.
3. Install a desktop and Firefox (`xubuntu-core`).
4. Open `https://10.0.10.1`, run the setup wizard and change the admin password.
5. In Services > DNS Resolver, enable Forwarding Mode. Keep the DNS Forwarder service disabled.
6. If `apt` reports a `cdrom` source, disable it and use `archive.ubuntu.com` and `security.ubuntu.com` in `/etc/apt/sources.list.d/ubuntu.sources`.

## 3. DMZ web server

1. Create an Ubuntu Server VM with I/O APIC enabled and Adapter 1 on the internal network `dmz`. Use a manual install.
2. On the installer's network screen, set `enp0s3` to a manual IPv4 configuration: subnet 10.0.50.0/24, address 10.0.50.10, gateway 10.0.50.1, name server 10.0.50.1. The installer writes this to netplan.
3. During setup, add a temporary pass rule on OPT1 (source OPT1 net, destination any) so `apt` can reach the internet. Remove it once the final ruleset is in place.
4. Install nginx:
   ```bash
   sudo apt update && sudo apt install -y nginx
   ```
5. Replace the default page:
   ```bash
   echo '<h1>DMZ web server</h1><p>10.0.50.10 - behind pfSense</p>' | sudo tee /var/www/html/index.nginx-debian.html
   ```

## 4. Firewall rules

Create the LAN and OPT1 rules in [firewall-rules.md](firewall-rules.md), remove the temporary allow-any rule on OPT1, then run the tests in [testing.md](testing.md).
