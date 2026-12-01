# NHK SOC Home Lab — Detection Engineering Portfolio

> Lab SOC personnel construit from scratch pour pratiquer la **détection d'intrusion**, le **SIEM/XDR** et la **threat detection** façon analyste SOC. Chaque projet suit un cycle Red → Blue : on simule une attaque, on la détecte, on écrit la règle.

**Auteur :** Nouradine Hassane Kara — Étudiant en Cybersécurité & IA (ESAIP)
🔗 [LinkedIn](https://www.linkedin.com/in/nouradine-hassane-kara/) · [GitHub](https://github.com/hassanekara)

---

## 🎯 Objectif du lab

Reproduire un environnement d'entreprise réaliste (Active Directory, endpoints Windows, SIEM) pour **développer, tester et valider des règles de détection** mappées sur le framework **MITRE ATT&CK** — dans une logique de detection engineering.

## 🧱 Architecture

Réseau filaire **isolé** `10.10.10.0/24` (aucune passerelle, séparé du Wi-Fi domestique), monté sur un switch TP-Link Easy Smart (port-mirroring capable).

| Machine | Rôle | IP |
|---------|------|-----|
| **dc01** | Contrôleur de domaine (Samba AD DC, domaine `lab.test`) | `10.10.10.10` |
| **ubuntu-soc** | SIEM/XDR — Wazuh manager + Suricata | `10.10.10.50` |
| **win11-ep** | Endpoint Windows 11 joint au domaine (Sysmon + agent Wazuh) | DHCP |
| **kali** | Machine d'attaque (Red Team) | `10.10.10.30` |

Un second nœud **x86** (HP ProDesk 400 G4 sous **Proxmox VE**) héberge un **Windows Server 2022 AD DS** réel, qui étend le lab ARM.

Détails complets : [`docs/architecture.md`](docs/architecture.md)

**Stack :** Wazuh (SIEM/XDR) · Sysmon · Suricata · Samba AD DC · Windows Server 2022 AD DS · Proxmox VE · Kali Linux · MITRE ATT&CK

---

## 📁 Projets

| # | Projet | Technique MITRE | Statut |
|---|--------|-----------------|--------|
| 01 | [Active Directory & détection de changements privilégiés](project-01-active-directory-detection/) | T1098 | ✅ |
| 02 | [Télémétrie endpoint — Sysmon & détection macro → PowerShell](project-02-endpoint-telemetry/) | T1566.001 · T1059.001 | ✅ |
| 03 | [Monitoring d'authentification — détection de password spraying](project-03-authentication-monitoring/) | T1110.003 | ✅ |

---

## 🧠 Méthode

Pour chaque projet, au-delà de la construction : maîtrise des mots-clés, re-build en autonomie, correspondance avec une situation SOC réelle, outils équivalents du marché, et questions d'entretien. Objectif : savoir **expliquer et refaire**, pas seulement copier.

---

*Lab personnel — environnement isolé, à but pédagogique.*
