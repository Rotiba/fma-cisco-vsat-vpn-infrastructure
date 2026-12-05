# Federal Ministry of Agriculture - Enterprise WAN and VPN Infrastructure

![Cisco](https://img.shields.io/badge/Cisco-2911_ISR-blue)
![VPN](https://img.shields.io/badge/VPN-IPsec-green)
![WAN](https://img.shields.io/badge/WAN-VSAT-orange)
![Project](https://img.shields.io/badge/Original_Project-2018--2020-blue)
![Documentation](https://img.shields.io/badge/Documentation-2026-green)
![Validation](https://img.shields.io/badge/Lab_Validation-Pending-yellow)

## 1. Project Overview

This repository documents an enterprise Wide Area Network
(WAN) and secure Virtual Private Network (VPN) project
undertaken for the Federal Ministry of Agriculture, Nigeria,
through Heritage Worldwide Synergy Ltd between 2018 and 2020.

The project involved connecting six geographically distributed
locations using Cisco 2911 Integrated Services Routers,
VSAT connectivity and site-to-site IPsec VPN technology.

This repository contains reconstructed technical reference
configurations based on the original commercial project.

## 2. Project Information

| Item | Description |
|---|---|
| Client | Federal Ministry of Agriculture, Nigeria |
| Implementation Company | Heritage Worldwide Synergy Ltd |
| Engineering Role | Lead Network Engineer |
| Original Project Period | 2018-2020 |
| Portfolio Documentation | 2026 |
| Headquarters | Abuja |
| Total Locations | 6 |
| Router Platform | Cisco 2911 ISR |
| WAN Technology | VSAT |
| VPN Technology | Site-to-Site IPsec |
| Reference Architecture | Hub-and-Spoke |

## 3. Project Objectives

- Establish secure communication between distributed offices.
- Provide enterprise WAN connectivity over VSAT.
- Protect inter-office traffic using IPsec encryption.
- Enable communication between headquarters and regional offices.
- Support access to centralised organisational resources.
- Provide a maintainable network infrastructure.

## 4. Reference Network Architecture

```mermaid
flowchart TD
    HQ["Abuja Headquarters LAN"]
    RTR["Cisco 2911 HQ Router"]
    WAN(("VSAT WAN Infrastructure"))

    HQ --- RTR
    RTR --- WAN

    WAN -. IPsec VPN .- R1["Regional Router 1"]
    WAN -. IPsec VPN .- R2["Regional Router 2"]
    WAN -. IPsec VPN .- R3["Regional Router 3"]
    WAN -. IPsec VPN .- R4["Regional Router 4"]
    WAN -. IPsec VPN .- R5["Regional Router 5"]

    R1 --- S1["LAN Switch 1"]
    R2 --- S2["LAN Switch 2"]
    R3 --- S3["LAN Switch 3"]
    R4 --- S4["LAN Switch 4"]
    R5 --- S5["LAN Switch 5"]

    S1 --- L1["Regional LAN 1"]
    S2 --- L2["Regional LAN 2"]
    S3 --- L3["Regional LAN 3"]
    S4 --- L4["Regional LAN 4"]
    S5 --- L5["Regional LAN 5"]
```

The diagram represents a reconstructed hub-and-spoke
architecture. The original regional office names and
historical topology details have not been confirmed.

## 5. Reference IP Addressing Scheme

| Location | LAN Network | LAN Gateway | WAN Address | Switch Management |
|---|---|---|---|---|
| Abuja HQ | 10.20.10.0/24 | 10.20.10.1 | 198.51.100.10 | 10.20.10.2 |
| Regional Site 1 | 10.20.20.0/24 | 10.20.20.1 | 198.51.100.20 | 10.20.20.2 |
| Regional Site 2 | 10.20.30.0/24 | 10.20.30.1 | 198.51.100.30 | 10.20.30.2 |
| Regional Site 3 | 10.20.40.0/24 | 10.20.40.1 | 198.51.100.40 | 10.20.40.2 |
| Regional Site 4 | 10.20.50.0/24 | 10.20.50.1 | 198.51.100.50 | 10.20.50.2 |
| Regional Site 5 | 10.20.60.0/24 | 10.20.60.1 | 198.51.100.60 | 10.20.60.2 |

Reference WAN Gateway: 198.51.100.1

All IP addresses are illustrative and do not represent
the original production network.

The WAN addresses belong to the TEST-NET-2 documentation
range and require a simulated WAN environment.

## 6. Technologies Demonstrated

### Enterprise Routing

- Cisco 2911 Integrated Services Routers
- Cisco IOS
- IPv4 addressing and subnetting
- Static routing
- Default routing
- WAN and LAN interface configuration

### Network Security

- Site-to-site IPsec VPN
- IKE negotiation
- AES encryption
- Pre-shared key authentication
- Crypto maps
- VPN traffic selectors
- Access control lists
- SSH management

### LAN Infrastructure

- Cisco Layer 2 switching
- VLAN configuration
- Switch management interfaces
- Spanning Tree Protocol
- Port security
- BPDU Guard
- Unused port protection

### Satellite Connectivity

- VSAT WAN infrastructure
- Satellite network latency
- Bandwidth considerations
- MTU and MSS optimisation
- WAN connectivity troubleshooting

The detailed algorithms, switch features and security
settings are reference design choices rather than verified
historical production settings.

## 7. Engineering Responsibilities

- Enterprise network infrastructure planning.
- Cisco router installation and configuration.
- Multi-site WAN connectivity implementation.
- Site-to-site IPsec VPN configuration.
- IP addressing and routing implementation.
- Network connectivity troubleshooting.
- Technical implementation and support.

## 8. Consolidated Device Configuration

All reconstructed device configurations are organised
within a single configuration reference file.

[Complete Network Configuration](complete-network-configuration.cfg)

The file includes:

- Abuja headquarters router configuration.
- Five regional router configurations.
- IPsec VPN configuration.
- WAN and LAN interface configuration.
- Static and default routing.
- Standardised LAN switch configuration.
- VLAN and port security configuration.
- SSH and management access controls.
- MTU and MSS configuration.
- Verification commands.

Each device configuration must be applied separately.
The entire consolidated file must not be applied to
a single device.

## 9. VSAT and Technical Documentation

[Technical Documentation](technical-documentation.md)

The consolidated technical documentation covers:

- VSAT infrastructure architecture.
- Satellite connectivity principles.
- WAN performance considerations.
- IPsec VPN troubleshooting.
- MTU and MSS optimisation.
- Network verification procedures.
- Laboratory validation test register.
- Change management and recovery.

## 10. Modern Infrastructure Recommendations

For contemporary enterprise deployments, the following
technologies should be evaluated:

- Cisco Catalyst 8000 Edge platforms.
- IKEv2 site-to-site IPsec VPN.
- Software-Defined WAN.
- Dual ISP connectivity.
- Fibre-optic and terrestrial WAN alternatives.
- Centralised network monitoring.
- Dedicated management VLANs.
- Next-generation firewall integration.
- Modern cryptographic security policies.
- High-availability network architecture.

These are modern recommendations and are not claims
of technologies deployed during the original project.

## 11. Repository Structure

```text
fma-cisco-vsat-vpn-infrastructure/
|
|-- README.md
|-- LICENSE
|-- complete-network-configuration.cfg
|-- technical-documentation.md
```

## 12. Portfolio Development Status

- [x] Repository creation
- [x] Project overview
- [x] Reference network architecture
- [x] Reference IP addressing scheme
- [ ] Consolidated network configuration
- [ ] Consolidated technical documentation
- [ ] Final repository review
- [ ] Laboratory validation

## 13. Documentation Disclaimer

The original commercial engineering project was undertaken
between 2018 and 2020.

This GitHub repository was created in 2026 to document
the engineering experience through reconstructed technical
reference materials.

The configurations, IP addresses, regional site labels,
security settings and architecture are illustrative.

No confidential production configurations, credentials,
client data or restricted network information are included.

The repository is an independent professional portfolio
and is not an official government publication.

Laboratory validation of the reconstructed configurations
remains pending.

## 14. Author

**Rotiba Oluwafemi David**

Lead Network Engineer

Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development

Ulster University, United Kingdom

### Professional Focus

- Enterprise Network Infrastructure
- Cisco Routing and Switching
- WAN and VPN Engineering
- Network Security
- Data Centre Infrastructure
- Cloud Infrastructure
- Network Troubleshooting
