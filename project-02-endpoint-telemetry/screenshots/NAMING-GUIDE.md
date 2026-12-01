# Captures à déposer ici — Projet 02

| Nom de fichier | Ce que la capture doit montrer |
|----------------|-------------------------------|
| `01-sysmon-installe.png` | Sysmon installé (service + log `Microsoft-Windows-Sysmon/Operational` dans l'Observateur d'événements) |
| `02-sysmon-event1.png` | Un Event ID 1 Sysmon montrant une chaîne parent → enfant |
| `03-agent-ossec-conf.png` | Le bloc `<localfile>` eventchannel dans l'`ossec.conf` de l'agent |
| `04-rule-logtest.png` | `wazuh-logtest` déclenchant la règle `100300` niveau 12 (Office → PowerShell) |
| `05-alerte-dashboard.png` | L'alerte T1566.001 / T1059.001 dans le dashboard Wazuh |

## Insertion dans le README
```markdown
![Office → PowerShell détecté](screenshots/04-rule-logtest.png)
```
