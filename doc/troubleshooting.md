# Troubleshooting

## pfSense installation

| Problem | Cause | Fix |
|---|---|---|
| "CPU doesn't support long mode"; kernel refused to boot | pfSense is 64-bit only and the VM was set to a 32-bit OS type | Settings > General, set the version to FreeBSD (64-bit) |
| Kernel panic: "running without device atpic requires a local APIC" | I/O APIC was disabled in the VM | Settings > System > Motherboard, enable I/O APIC |
| "Cannot connect to installer daemon" loop | The current pfSense CE and Plus downloads use the new Netgate Installer, which failed to start in the VM | Used the legacy pfSense CE 2.7.2 ISO with the classic installer |
| Download hash did not match the checksum file | Compared against the checksum for a different version (2.7.1, not 2.7.2) | Downloaded the `.sha256` file for the exact file; the hashes matched |

## Ubuntu client

**Unattended install hung, then failed**
- Symptom: `watchdog: BUG: soft lockup - CPU#0 stuck`, later `build-essential ... exit status 100`.
- Fix: enabled I/O APIC, 2 CPUs and 4 GB RAM. The `build-essential` failure came from ticking *Install Guest Additions* in the unattended wizard, which needs to download compilers. The base system still booted. Guest Additions are left unticked and installed afterwards.

**`apt` could not find any packages**
- Symptom: `Unable to locate package`, with `file:/cdrom ... no longer has a Release file`.
- Cause: the only configured source was the install ISO.
- Fix: disabled the `cdrom` source and configured `archive.ubuntu.com` and `security.ubuntu.com` in `/etc/apt/sources.list.d/ubuntu.sources`.

**Shared folder: mount permission denied**
- Cause: the group change (`usermod -aG vboxsf`) only applies after logging in again.
- Fix: rebooted to apply it.

## DNS

**DNS failed while ping and HTTPS worked**
- Symptom: `ping 8.8.8.8` and `curl https://1.1.1.1` worked from the client through pfSense, but name resolution timed out.
- Diagnosis:
  - On the host, `nslookup google.com 8.8.8.8` also timed out, so the problem was not the VM.
  - The host resolves normally because it uses an encrypted DNS service (DoH). Plain DNS (port 53) to outside resolvers is dropped on the Wi-Fi network.
  - pfSense's DNS Resolver runs recursively by default, which sends plain port 53 queries out the WAN, so it fails on that network.
- VirtualBox flags tried on the pfSense VM: `--natdnshostresolver1 on` and `--natdnsproxy1 on`. Neither produced working resolution on the Wi-Fi, and the root cause was not established.
- Workaround: built the lab over a phone hotspot, which allows plain DNS. Resolution then worked, with pfSense forwarding to the DNS server learned on its WAN.
- Open item: find a setup that works on the original Wi-Fi (forward to the Wi-Fi's own resolver, or DNS over TLS on port 853 if reachable).

## DMZ web server

| Problem | Cause | Fix |
|---|---|---|
| Installer showed `enp0s3` with DHCP address 10.0.2.15/24 | Adapter 1 was still on VirtualBox NAT, not the `dmz` internal network | Changed Adapter 1 to Internal Network `dmz` (Devices > Network), then set the static IP |

## Firewall rules

| Problem | Cause | Fix |
|---|---|---|
| DNS rules did not cover most queries | Both DNS rules were TCP only, and DNS uses UDP for most queries | Changed both rules (LAN and OPT1) to TCP/UDP |
| DMZ block rule only covered TCP | Rule protocol was TCP | Widened to any protocol so ICMP and UDP are blocked explicitly |

## Lessons learned

- Read the full error message. Each boot error named its own cause.
- When verifying a download, make sure the checksum is for the same file and version.
- Take a snapshot before making changes so there is a known-good state to return to.
- Halt pfSense cleanly from the console menu before powering off the VM.
- Test the DNS path separately from IP connectivity: ping and HTTPS working does not mean name resolution works.
