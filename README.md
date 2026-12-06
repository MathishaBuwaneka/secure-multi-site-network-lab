# Secure Multi-Site Enterprise Network Lab

A two-site enterprise network security lab built in **GNS3** using **OPNsense**, **Alpine Linux**, **IKEv2/IPsec**, **Suricata IDS**, **PKI/TLS**, and hardened SSH.

The project demonstrates network segmentation, least-privilege firewalling, secure service exposure, encrypted site-to-site communication, intrusion detection, and packet-level validation with Wireshark.

> Originally developed as a COIT12202 secured multi-site network project and preserved here as a reproducible networking/security lab for further development.

![Final topology](Topology.png)

## What was implemented

- Two sites in one local GNS3 topology
- Separate **WAN, LAN and DMZ** trust zones at each site
- OPNsense firewalls at both sites
- Non-overlapping IPv4 addressing
- Site A Alpine Linux service host
- Private certificate authority and CA-signed HTTPS certificate
- TLS 1.3 HTTPS service
- Hardened SSH with direct root login disabled
- Password-ageing policy on the Site A server
- Least-privilege firewall policy between LAN, DMZ and WAN
- IKEv2/IPsec site-to-site tunnel between the two OPNsense firewalls
- Before/after Wireshark packet captures showing plaintext ICMP vs encrypted ESP
- Suricata IDS on Site A with a custom ICMP detection rule
- Validation screenshots, packet captures, report and presentation

## Network architecture

```text
                         Transit Switch
                        172.16.100.0/24
                         /             \
                        /               \
                 OPNsense-A ======== OPNsense-B
                 172.16.100.1  IPsec  172.16.100.2
                   /      \              /      \
                  /        \            /        \
         Site A LAN       Site A DMZ  Site B LAN   Site B DMZ
        10.11.1.0/24     10.11.2.0/24 10.12.1.0/24 10.12.2.0/24
             |                 |             |            |
            PC1          SiteA-Server       PC2          PC4
        10.11.1.50        10.11.2.10    10.12.1.50   10.12.2.50
```

### IPsec protected networks

```text
10.11.1.0/24  <==== IKEv2 / IPsec ====>  10.12.1.0/24
```

## Addressing

| Device / Zone | Address / Network | Purpose |
|---|---|---|
| Transit | `172.16.100.0/24` | Firewall-to-firewall underlay |
| OPNsense-A WAN | `172.16.100.1/24` | Site A IPsec peer |
| Site A LAN | `10.11.1.0/24` | Trusted Site A users |
| OPNsense-A LAN | `10.11.1.1/24` | Site A LAN gateway |
| PC1 | `10.11.1.50/24` | Site A LAN test host |
| Site A DMZ | `10.11.2.0/24` | Site A service zone |
| OPNsense-A DMZ | `10.11.2.1/24` | Site A DMZ gateway |
| SiteA-Server | `10.11.2.10/24` | CA, HTTPS and SSH host |
| OPNsense-B WAN | `172.16.100.2/24` | Site B IPsec peer |
| Site B LAN | `10.12.1.0/24` | Trusted Site B users |
| OPNsense-B LAN | `10.12.1.1/24` | Site B LAN gateway |
| PC2 | `10.12.1.50/24` | Site B LAN test host |
| Site B DMZ | `10.12.2.0/24` | Site B DMZ zone |
| OPNsense-B DMZ | `10.12.2.1/24` | Site B DMZ gateway |
| PC4 | `10.12.2.50/24` | Site B DMZ test host |

## Security policy

The design follows a basic **least-privilege / defence-in-depth** model.

| Traffic | Policy | Validation |
|---|---|---|
| LAN -> DMZ | Allow | Internal host can reach the required DMZ service |
| DMZ -> LAN | Block | DMZ host cannot initiate into the internal LAN |
| WAN -> Site A DMZ TCP/443 | Allow | HTTPS/TLS connection succeeds |
| WAN -> Site A DMZ ICMP | Block | Ping remains blocked |

This limits the impact of a compromised DMZ system and exposes only the service that is required.

## Site A secure services

### Private CA and HTTPS

The Site A Alpine server (`sitea-server.a2.test`, `10.11.2.10`) uses a locally created private CA and a CA-signed server certificate.

Validated properties include:

- TLS 1.3
- CA verification succeeds
- HTTP response succeeds
- Certificate SAN includes the server DNS name and IP address

### SSH hardening

The SSH configuration was hardened with controls such as:

- `PermitRootLogin no`
- named admin account allowed
- `MaxAuthTries 3`
- empty passwords disabled
- X11 forwarding disabled

Validation evidence shows the admin login succeeding while direct root SSH login is denied.

## IKEv2/IPsec site-to-site VPN

The tunnel was established directly between:

```text
OPNsense-A: 172.16.100.1
OPNsense-B: 172.16.100.2
```

with the protected LANs:

```text
10.11.1.0/24 <-> 10.12.1.0/24
```

Successful runtime status was verified with strongSwan as:

```text
a2-site: ESTABLISHED
lan-lan: INSTALLED, TUNNEL
```

### Packet-capture proof

The repository contains the matched capture pair:

- [`captures/pre-vpn.pcapng`](captures/pre-vpn.pcapng) — readable cross-site ICMP traffic
- [`captures/post-vpn.pcapng`](captures/post-vpn.pcapng) — encrypted ESP traffic on the transit link

Evidence images:

- [`pre-vpn-wireshark.png`](evidence/final_evidence_images/final_evidence_images/pre-vpn-wireshark.png)
- [`post-vpn-wireshark.png`](evidence/final_evidence_images/final_evidence_images/post-vpn-wireshark.png)
- [`vpn-established-a.png`](evidence/final_evidence_images/final_evidence_images/vpn-established-a.png)
- [`vpn-established-b.png`](evidence/final_evidence_images/final_evidence_images/vpn-established-b.png)

## Suricata IDS

Suricata was demonstrated on **OPNsense-A**, monitoring Site A DMZ traffic.

A custom ICMP rule was used:

```text
alert icmp any any -> any any (msg:"A2-CUSTOM ICMP Ping Detected"; sid:1000001; rev:1;)
```

The generated alert is preserved here:

- [`suricata-alert.png`](evidence/final_evidence_images/final_evidence_images/suricata-alert.png)

This demonstrates a second security layer: OPNsense enforces policy while Suricata provides detection and visibility.

## Additional evidence

- [HTTPS/TLS validation](evidence/final_evidence_images/final_evidence_images/https-test.png)
- [Admin SSH success](evidence/final_evidence_images/final_evidence_images/ssh-admin-success.png)
- [Root SSH denied](evidence/final_evidence_images/final_evidence_images/ssh-root-denied.png)
- [Site B LAN/DMZ test](evidence/final_evidence_images/final_evidence_images/site-b-lan-dmz-test.png)

## Repository structure

```text
.
├── README.md
├── Topology.png
├── Secured-Multi-Site-Network.gns3
├── captures/
│   ├── pre-vpn.pcapng
│   └── post-vpn.pcapng
├── evidence/
│   └── final_evidence_images/
├── project-files/
│   └── vpcs/                 # safe VPCS startup configurations
├── report/
│   └── Final_Security_Justification_Report.docx
└── presentation/
    └── Secured_Multi_Site_Network_Panel_Ready.pptx
```

## Running the GNS3 project

### Requirements

- GNS3 2.2.x
- Local QEMU / software emulation (TCG is sufficient)
- Wireshark + Npcap for packet capture
- OPNsense 26.1 Nano base image
- Alpine Linux server base image

### Important: base images are not stored in this repository

The original GNS3 QEMU disks are **linked clones**. They reference local base images similar to:

```text
D:/GNS3/Images/OPNsense/OPNsense-26.1-nano-amd64.img
D:/GNS3/Images/Alpine-Server-hda.qcow2
```

The QEMU disk images are intentionally excluded from GitHub because they are large and can contain runtime configuration, credentials, private keys and IPsec secrets.

To run the lab on another machine, obtain/import the appropriate OPNsense and Alpine base images and remap the QEMU appliances in GNS3 as required.

### Recommended startup order

1. Start OPNsense-A and wait for its console menu.
2. Start OPNsense-B and wait for its console menu.
3. Start the Site A Alpine server.
4. Start the VPCS hosts.
5. Verify interface addressing and local LAN/DMZ reachability before testing cross-site functions.

## Known limitations

The coursework snapshot is intentionally preserved with the following known limitations:

- The IKEv2/IPsec tunnel was successfully established and captured, but the custom strongSwan service does not reliably auto-start after a fresh OPNsense reboot.
- Site B post-decryption PF handling still needs cleanup for a fully persistent end-to-end VPN policy.
- Suricata was demonstrated on Site A only.
- Kerberos was not completed in this snapshot.

These are useful continuation tasks rather than hidden issues.

## Future roadmap

Planned extensions for the personal portfolio version include:

- make IPsec startup and firewall handling fully persistent
- deploy Suricata consistently at both sites
- add centralized logging / SIEM monitoring
- add VLANs for users, servers, management and guest access
- automate configuration and validation using Ansible/Python
- measure VPN latency, throughput and IDS response
- add an **MPLS L3VPN provider core** using OSPF/IS-IS, LDP, MP-BGP and VRFs
- optionally run IPsec over the MPLS service to demonstrate the difference between provider VPN isolation and encryption

## Security note

Do **not** commit:

- real IPsec pre-shared keys
- private CA/server keys
- passwords or password hashes
- full OPNsense/Alpine QEMU disks
- `.img`, `.qcow2` or ISO images containing live system state

Sanitize all exported configurations before publishing them.

## Technologies

`GNS3` · `OPNsense` · `FreeBSD` · `Alpine Linux` · `PF` · `IKEv2` · `IPsec` · `strongSwan` · `Suricata` · `OpenSSL` · `TLS` · `OpenSSH` · `Wireshark` · `Git/GitHub`

## Project status

**v1.0 — coursework baseline preserved.**

The current version demonstrates the major networking and security controls and serves as the baseline for continued development into a larger enterprise/service-provider networking portfolio lab.
