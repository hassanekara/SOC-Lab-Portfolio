# Projet 02 — Télémétrie endpoint : Sysmon & détection macro → PowerShell

**MITRE ATT&CK :** [T1566.001 — Phishing: Spearphishing Attachment](https://attack.mitre.org/techniques/T1566/001/) · [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/)
**Stack :** Sysmon · Wazuh agent · SwiftOnSecurity config

---

## 🎯 Objectif

Déployer une **télémétrie endpoint de qualité SOC** sur un poste Windows, puis détecter le scénario de phishing le plus courant : **un document Office qui lance PowerShell** (macro malveillante → exécution de commande).

## 🧱 Construction

### 1. Déploiement de Sysmon
Installation de **Sysmon** (Sysinternals) sur `win11-ep` avec la configuration de référence **SwiftOnSecurity** (`sysmonconfig-export.xml`). Sysmon installe un driver kernel (`SysmonDrv`) + un service, et journalise dans `Microsoft-Windows-Sysmon/Operational`.

Events clés capturés : **1** (création de processus, avec chaîne parent/enfant), 3 (réseau), 7 (image chargée), 8 (CreateRemoteThread), 10 (ProcessAccess / lsass), 11 (fichier), 12/13 (registre), 22 (DNS).

### 2. Remontée vers Wazuh
Dans l'`ossec.conf` de l'agent Wazuh sur `win11-ep` :

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

### 3. Règle de détection — macro Office → interpréteur
On s'appuie sur la règle Sysmon intégrée de Wazuh (`61603`, création de processus) et on analyse la **relation parent → enfant** : un process Office (Word, Excel…) qui engendre PowerShell/cmd est hautement suspect.

`/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="sysmon,attack,">

  <rule id="100300" level="12">
    <if_sid>61603</if_sid>
    <field name="win.eventdata.parentImage" type="pcre2">(?i)\\(winword|excel|powerpnt|outlook|mshta|wscript|cscript)\.exe$</field>
    <field name="win.eventdata.image" type="pcre2">(?i)\\(powershell|pwsh|cmd)\.exe$</field>
    <description>Office application spawned a command interpreter (macro → PowerShell/cmd)</description>
    <mitre>
      <id>T1566.001</id>
      <id>T1059.001</id>
    </mitre>
  </rule>

</group>
```

## ✅ Validation

Un document Office lançant PowerShell → alerte **niveau 12** `100300`, avec la chaîne parent (`winword.exe` → `powershell.exe`) et le double mapping MITRE. Testé avec `wazuh-logtest`.

📸 *Voir [`screenshots/`](screenshots/) — voir [NAMING-GUIDE](screenshots/NAMING-GUIDE.md).*

---

## 🏢 En entreprise

C'est **le** vecteur d'entrée n°1 des rançongiciels : un email, une pièce jointe Office, une macro, puis PowerShell qui télécharge la charge. Détecter la relation `Office → interpréteur` coupe la chaîne d'attaque très tôt (phase *Execution* de la kill chain).

## 🔧 Outils équivalents

- **EDR commerciaux** : CrowdStrike Falcon, Microsoft Defender for Endpoint, SentinelOne (tous exploitent la télémétrie process/parent-child).
- **Sysmon + SIEM** : la combinaison open-source équivalente, exactement ce qui est monté ici.

## ❓ Questions d'entretien

<details>
<summary>Pourquoi Sysmon plutôt que les logs Windows par défaut ?</summary>
Les logs Windows natifs sont pauvres sur la généalogie des processus. Sysmon ajoute la chaîne parent/enfant, les hash, les connexions réseau par process, les accès à lsass — indispensable pour la détection comportementale.
</details>

<details>
<summary>Qu'est-ce qui rend la relation Word → PowerShell suspecte ?</summary>
Un traitement de texte n'a aucune raison légitime de lancer un interpréteur de commandes. Cette filiation est la signature d'une macro malveillante.
</details>

<details>
<summary>Event ID Sysmon pour la création de processus ?</summary>
Event ID 1.
</details>
