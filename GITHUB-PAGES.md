# Publier Mon Planner Santé sur GitHub Pages

## Fichiers à publier

Publie uniquement le contenu du dossier `planner-sante/` :

- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `.nojekyll`
- `icons/`
- `GITHUB-PAGES.md` (facultatif)

**Ne publie jamais** le dossier `planner-sante-owner/`, sa clé privée ou ses codes.

## Méthode avec l'interface GitHub

1. Crée un dépôt GitHub **public** nommé `mon-planner-sante`.
2. Dans le dépôt, clique sur **Add file → Upload files**.
3. Envoie le contenu du dossier `planner-sante/` à la racine du dépôt, en conservant le dossier `icons/`.
4. Valide avec **Commit changes**.
5. Ouvre **Settings → Pages → Build and deployment**.
6. Choisis **Deploy from a branch**, la branche `main` ou `master`, et le dossier `/(root)`.
7. Clique sur **Save** et attends la publication.

L'application sera accessible à cette adresse :

```text
https://VOTRE-PSEUDO.github.io/mon-planner-sante/
```

## Utilisation par une personne

1. Elle ouvre le lien sur son téléphone.
2. Elle copie un code fourni par toi dans l'écran d'activation.
3. La vérification locale du code se fait hors-ligne.
4. Elle entre son prénom, obligatoire pour terminer l'installation.
5. Le planner reste utilisable hors-ligne et ses données restent sur son téléphone.

Les codes sont dans `planner-sante-owner/codes.txt`. Pour en générer d'autres avec Node.js :

```bash
cd planner-sante-owner
node generate-codes.mjs generate 10
```

Les nouveaux codes sont ajoutés à la fin du fichier.

## Limites actuelles

- Un code peut être activé sur plusieurs appareils ; la limite de trois appareils n'est pas implémentée.
- Un code signé hors-ligne ne peut pas être révoqué à distance sans changer de clé ou ajouter un mécanisme de révocation.
