# Comment publier ce portfolio sur GitHub

## Étape 1 — Déposer tes screenshots
Pour chaque projet, place tes captures dans le dossier `screenshots/` correspondant,
en suivant le `NAMING-GUIDE.md` qui s'y trouve. (Optionnel mais recommandé : insère-les
dans les README aux endroits marqués 📸.)

## Étape 2 — Créer le dépôt sur GitHub
Sur github.com → **New repository** → nom : `SOC-Lab-Portfolio` → **Public** → *Create*.
(Ne coche pas "Add a README", on en a déjà un.)

## Étape 3 — Pousser depuis ton Mac
Ouvre un terminal dans le dossier `SOC-Lab-Portfolio` et lance :

```bash
cd SOC-Lab-Portfolio
git init
git add .
git commit -m "SOC home lab portfolio: projets 1-3 (detection engineering, MITRE ATT&CK)"
git branch -M main
git remote add origin https://github.com/hassanekara/SOC-Lab-Portfolio.git
git push -u origin main
```

Si Git te demande de t'authentifier : utilise un **Personal Access Token** comme mot de passe
(GitHub → Settings → Developer settings → Personal access tokens → generate, scope `repo`).

## Étape 4 — Ajouter le lien à ton LinkedIn / CV
Mets `github.com/hassanekara/SOC-Lab-Portfolio` dans ta section Home Lab. ✅

---

### Pour ajouter les projets 4-10 plus tard
Crée un dossier `project-04-...`, copie la structure (README + screenshots/), puis :
```bash
git add . && git commit -m "Ajout projet 04" && git push
```
