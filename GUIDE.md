# Petits Chevaux Canadiens : mettre le jeu en ligne gratuitement

Durée : environ 30 minutes. Aucun coût, aucune carte bancaire. Il te faut un compte Google et un compte GitHub (gratuits).

## Étape 1 : créer le projet Firebase
1. Va sur https://console.firebase.google.com et clique sur « Créer un projet » (nom libre, Google Analytics inutile).
2. Dans le menu « Build » (ou « Création »), ouvre **Authentication** → « Commencer » → onglet « Sign-in method ». Active **Adresse e-mail/Mot de passe** et **Anonyme**.
3. Ouvre **Firestore Database** → « Créer une base de données » → mode production → choisis une région en Europe.
4. Dans Firestore, onglet **Règles** : supprime tout, colle le contenu du fichier `firestore.rules`, puis clique sur « Publier ».

## Étape 2 : relier le jeu à ton projet
1. Dans Firebase : engrenage → « Paramètres du projet » → « Vos applications » → icône Web `</>` → enregistre l'app (nom libre, sans Hosting).
2. Copie les valeurs de `firebaseConfig` dans le fichier `firebase-config.js` (remplace les `REMPLACE...`).

## Étape 3 : publier le site (GitHub Pages)
1. Sur https://github.com, crée un dépôt public (par exemple `chevaux`).
2. Clique sur « Add file » → « Upload files » et envoie **tous** les fichiers de ce dossier (sauf GUIDE.md si tu veux).
3. Va dans Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`. Enregistre.
4. Après 1 à 2 minutes, ton lien est `https://TON-PSEUDO.github.io/chevaux/`.

## Étape 4 : autoriser ton site dans Firebase
Authentication → Settings → **Domaines autorisés** → « Ajouter un domaine » → `TON-PSEUDO.github.io`.

## Étape 5 : installer sur le téléphone
- **Android (Chrome)** : ouvre le lien, menu ⋮ → « Installer l'application ».
- **iPhone (Safari)** : ouvre le lien, bouton Partager → « Sur l'écran d'accueil ».

Envoie le même lien à tes amis : ils jouent sans aucun compte (invité), ou avec un compte pour le classement.

## Limites à connaître
- **Quota gratuit** (offre Spark) : 20 000 écritures et 50 000 lectures par jour, soit environ 30 à 50 parties complètes par jour. Si le quota est dépassé, le jeu se bloque jusqu'au lendemain. Pour jouer sans limite, il faut passer au forfait payant Blaze (avec plafond de budget possible).
- **L'hôte doit rester connecté** : c'est son téléphone qui arbitre la partie. S'il quitte, il peut reprendre la partie à la réouverture.
- **Triche** : les mains sont privées, mais les points sont écrits par chaque joueur. Les règles limitent les gains à +15 / −5 par modification, ce qui reste contournable par un joueur expert.
- **Mises à jour** : renvoie le nouveau `index.html` sur GitHub. Le téléphone récupère la nouvelle version au lancement suivant.
- Sans configuration (`firebase-config.js` inchangé), le jeu fonctionne quand même en local contre des bots.
