# Grind the Money

App familiale : tâches quotidiennes, roulette du week-end, validation par le parent, cagnotte débloquée en fin de mois.

URL : https://grind-the-money.web.app (Firebase Hosting, dépôt privé)

Mise en ligne ou mise à jour, depuis ce dossier : `npx firebase-tools@latest deploy --only hosting,firestore:rules`

## Mise en service Firebase
1. Créer un projet Firebase dédié (plan Spark).
2. Firestore : créer la base en mode production.
3. Firestore > Règles : coller `firestore.rules`, puis Publier (jamais le mode test).
4. Authentication : activer E-mail/Mot de passe.
5. Domaines autorisés : `grind-the-money.web.app` y est par défaut.
6. Paramètres du projet > Vos applications > Web : copier `firebaseConfig` dans `FIREBASE_CONFIG`, en haut du script de `public/index.html`.
7. Ouvrir l'app aussitôt en ligne et créer le compte parent : **le premier compte créé devient le parent**.
8. Réglages : créer un code pour chaque enfant. Il se connecte avec son prénom et ce code.

Sans `FIREBASE_CONFIG`, l'app tourne en mode essai : données sur l'appareil, sans mot de passe.

## Limite connue
Le hasard de la roulette est calculé sur le téléphone. Le serveur bloque un second tirage, une tâche déjà prise et tout montant modifié, mais pas un enfant sachant programmer qui choisirait sa case.
