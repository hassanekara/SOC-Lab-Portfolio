# Projet 01 — Active Directory & détection de changements privilégiés

**MITRE ATT&CK :** [T1098 — Account Manipulation](https://attack.mitre.org/techniques/T1098/)
**Stack :** Samba AD DC · Wazuh · JSON audit logging

---

## 🎯 Objectif

Durcir l'Active Directory selon le **principe de moindre privilège**, puis **détecter en temps réel toute modification des groupes privilégiés** (Domain Admins, Enterprise Admins…) — une technique classique de persistance/élévation post-compromission.

## 🧱 Construction

### 1. Moindre privilège
- Création d'un compte d'administration dédié (séparé du compte utilisateur quotidien).
- Rétrogradation du compte `jdupont` : retrait des privilèges d'administration qu'il n'avait aucune raison de porter.

### 2. Activation de l'audit JSON côté contrôleur de domaine
Sur `dc01`, dans `/etc/samba/smb.conf` — l'audit des changements d'annuaire (`dsdb`) n'émet qu'à partir du niveau de log **5** (piège classique : à `:3` le fichier reste vide) :

```ini
log level = 0 auth_json_audit:3@/var/log/samba/auth_audit.json dsdb_json_audit:5@/var/log/samba/dsdb_audit.json dsdb_group_json_audit:5@/var/log/samba/dsdb_group_audit.json
```

### 3. Collecte par l'agent Wazuh
Dans l'`ossec.conf` de l'agent sur `dc01` :

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/samba/dsdb_group_audit.json</location>
</localfile>
```

### 4. Règles de détection (Wazuh)
`/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="samba,ad,">

  <!-- Règle de base : tout événement de changement de groupe -->
  <rule id="100210" level="3">
    <decoded_as>json</decoded_as>
    <field name="type">groupChange</field>
    <description>Samba AD: group membership change detected</description>
  </rule>

  <!-- Escalade : modification d'un groupe PRIVILÉGIÉ -->
  <rule id="100211" level="12">
    <if_sid>100210</if_sid>
    <field name="groupChange.group" type="pcre2">(Domain Admins|Enterprise Admins|Schema Admins|Administrators)</field>
    <description>Privileged group modification: $(groupChange.group)</description>
    <mitre>
      <id>T1098</id>
    </mitre>
  </rule>

</group>
```

## ✅ Validation

Ajout d'un utilisateur dans "Domain Admins" → alerte **niveau 12** `100211` déclenchée, avec le nom du groupe et le mapping T1098.

📸 *Voir [`screenshots/`](screenshots/) — voir [NAMING-GUIDE](screenshots/NAMING-GUIDE.md).*

---

## 🏢 En entreprise

La modification non autorisée d'un groupe privilégié est l'un des **premiers signaux de compromission AD**. Un attaquant qui ajoute un compte à "Domain Admins" s'assure une persistance. C'est exactement ce que surveillent les SOC via les Event ID Windows **4728 / 4732 / 4756** (équivalents Windows du `dsdb_group_json_audit` de Samba).

## 🔧 Outils équivalents

- **Windows/AD réel** : Event ID 4728/4732/4756 → Splunk, Microsoft Sentinel, Elastic.
- **Détection avancée** : Microsoft Defender for Identity, BloodHound (côté audit offensif).

## ❓ Questions d'entretien

<details>
<summary>Pourquoi un compte d'admin dédié plutôt qu'élever le compte quotidien ?</summary>
Réduire la surface d'attaque : si le compte quotidien (mail, navigation) est compromis par phishing, l'attaquant n'hérite pas directement des privilèges Domain Admin. Séparation des usages = moindre privilège.
</details>

<details>
<summary>Quel Event ID Windows correspond à l'ajout d'un membre dans un groupe de sécurité global ?</summary>
4728 (groupe global), 4732 (groupe local), 4756 (groupe universel).
</details>

<details>
<summary>Pourquoi l'audit dsdb n'émettait rien au début ?</summary>
Le sous-système `dsdb` de Samba n'émet ses événements qu'à partir du niveau de log 5. La config était à `:3` → fichier vide. Correction : passer à `:5`.
</details>
