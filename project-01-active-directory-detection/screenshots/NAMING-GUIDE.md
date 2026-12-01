# Captures à déposer ici — Projet 01

Dépose tes PNG dans ce dossier avec ces noms (ils sont déjà référencés mentalement dans le README, tu pourras les insérer) :

| Nom de fichier | Ce que la capture doit montrer |
|----------------|-------------------------------|
| `01-moindre-privilege.png` | Le compte admin dédié créé + `jdupont` rétrogradé (sortie `samba-tool user ...` / groupes) |
| `02-config-smb.png` | La ligne `log level` dans `/etc/samba/smb.conf` avec les 3 audits JSON |
| `03-audit-json.png` | Un extrait de `dsdb_group_audit.json` montrant un `groupChange` |
| `04-rule-logtest.png` | `wazuh-logtest` affichant le déclenchement de la règle `100211` niveau 12 |
| `05-alerte-dashboard.png` | L'alerte T1098 dans le dashboard Wazuh |

## Comment insérer une image dans le README (après dépôt)
Dans le `README.md` du projet, ajoute à l'endroit voulu :
```markdown
![Détection T1098](screenshots/04-rule-logtest.png)
```

Puis supprime ce fichier NAMING-GUIDE si tu veux (il ne sert qu'à t'aider).
