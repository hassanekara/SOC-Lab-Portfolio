# Projet 03 — Monitoring d'authentification : détection de password spraying

**MITRE ATT&CK :** [T1110.003 — Brute Force: Password Spraying](https://attack.mitre.org/techniques/T1110/003/)
**Stack :** Samba AD DC (auth JSON audit) · Wazuh · corrélation par fréquence

---

## 🎯 Objectif

Surveiller les authentifications sur l'AD et écrire une règle de corrélation capable de **distinguer un password spraying d'échecs de connexion isolés** — un faux positif fréquent quand on alerte naïvement sur chaque échec.

## 🧱 Construction

### 1. Audit d'authentification côté dc01
L'audit `auth_json_audit` (niveau 3) alimente `/var/log/samba/auth_audit.json`, collecté par l'agent Wazuh. Chaque tentative porte un `Authentication.status` (`NT_STATUS_*`).

### 2. Règle de base + échec d'authentification
`/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="samba,ad,auth,">

  <!-- Base : toute authentification journalisée -->
  <rule id="100200" level="3">
    <decoded_as>json</decoded_as>
    <field name="Authentication.status">NT_STATUS</field>
    <description>Samba AD: authentication event</description>
  </rule>

  <!-- Échec : mauvais mot de passe ou utilisateur inexistant -->
  <rule id="100201" level="8">
    <if_sid>100200</if_sid>
    <field name="Authentication.status" type="pcre2">WRONG_PASSWORD|NO_SUCH_USER</field>
    <description>Samba AD: failed authentication</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>

  <!-- CORRÉLATION : spraying = beaucoup d'échecs en peu de temps -->
  <rule id="100202" level="12" frequency="6" timeframe="120">
    <if_matched_sid>100201</if_matched_sid>
    <description>Password spraying detected: 6+ failed auths in 120s</description>
    <mitre>
      <id>T1110.003</id>
    </mitre>
  </rule>

</group>
```

### Le point clé — la corrélation
- `100201` (niveau 8) = **un** échec. Normal, ça arrive (faute de frappe).
- `100202` (niveau 12) ne se déclenche que si **6 échecs ou plus surviennent en 120 secondes** (`frequency` + `timeframe` + `if_matched_sid`). C'est la signature d'un spraying, pas d'un utilisateur maladroit.

## ✅ Validation

Spraying lancé depuis Kali (NetExec/`nxc`) → une rafale d'échecs `100201` suivie de l'alerte de corrélation **niveau 12** `100202` mappée T1110.003. Un échec isolé, lui, ne remonte qu'en niveau 8 → **pas de faux positif**.

📸 *Voir [`screenshots/`](screenshots/) — voir [NAMING-GUIDE](screenshots/NAMING-GUIDE.md).*

---

## 🏢 En entreprise

Le password spraying (un mot de passe commun testé sur beaucoup de comptes) contourne les verrouillages par compte. Un SOC doit alerter sur le **volume/temps**, pas sur l'échec unitaire — sinon noyade sous les faux positifs. C'est un cas d'école de *detection engineering* : calibrer un seuil utile.

## 🔧 Outils équivalents

- **Windows/AD réel** : Event ID 4625 (échec de logon) + règles de corrélation Splunk/Sentinel.
- **Microsoft** : Entra ID Protection, Defender for Identity (détection native du spraying).

## ❓ Questions d'entretien

<details>
<summary>Différence entre brute force et password spraying ?</summary>
Brute force = beaucoup de mots de passe sur UN compte (déclenche le lockout). Spraying = UN mot de passe commun sur BEAUCOUP de comptes (évite le lockout par compte). D'où la détection par volume global.
</details>

<details>
<summary>Comment éviter les faux positifs sur les échecs d'authentification ?</summary>
Ne pas alerter sur l'échec unitaire. Corréler sur un seuil (fréquence) dans une fenêtre de temps — ici 6 échecs / 120s via <code>frequency</code> et <code>timeframe</code>.
</details>

<details>
<summary>Event ID Windows pour un échec de connexion ?</summary>
4625.
</details>
