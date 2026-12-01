# Architecture du lab

## Vue d'ensemble

Le lab combine deux mondes :

- **Nœud ARM (Apple Silicon)** — deux Macs sous UTM hébergeant les VMs ARM64 du cœur SOC.
- **Nœud x86 (HP ProDesk 400 G4)** — sous Proxmox VE, pour un Windows Server AD DS réel et de futures cibles vulnérables x86.

## Réseau

Réseau de lab **isolé et filaire** : `10.10.10.0/24`, sans passerelle, physiquement séparé du réseau domestique (`192.168.1.0/24`). Cela garantit que les attaques simulées restent confinées.

- Switch **TP-Link TL-SG105E / SG605E** (Easy Smart, capable de port-mirroring pour capter le trafic vers Suricata).
- Deux adaptateurs **USB-C → Ethernet** côté Macs.

| Machine | OS | Rôle | IP |
|---------|----|----|-----|
| dc01 | Ubuntu Server (ARM64) | Samba AD DC — domaine `lab.test` (Kerberos/LDAP/DNS) | `10.10.10.10` |
| ubuntu-soc | Ubuntu Server (ARM64) | Wazuh manager (SIEM/XDR) + Suricata (NIDS) | `10.10.10.50` |
| win11-ep | Windows 11 (ARM64) | Endpoint joint au domaine — Sysmon + agent Wazuh | DHCP |
| kali | Kali Linux (ARM64) | Red Team — simulation d'attaques | `10.10.10.30` |

## Nœud Proxmox (x86)

- **HP ProDesk 400 G4 Desktop Mini** — Intel i5-8500T, 8 GB RAM, 256 GB NVMe.
- **Proxmox VE** (hyperviseur type-1).
- VM **Windows Server 2022** (Desktop Experience) promue **AD DS**.
- Stockage LVM/ext4 (pas de ZFS, pour économiser la RAM sur 8 GB).

## Flux de détection

```
[Attaque Kali] → [dc01 / win11-ep génèrent des logs] → [Agent Wazuh / Suricata]
      → [Wazuh manager : décodage + règles locales] → [Alerte mappée MITRE ATT&CK]
```

Les règles de détection vivent dans `/var/ossec/etc/rules/local_rules.xml` sur le manager Wazuh.
