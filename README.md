# SMS IMPACT

Prototype web de gestion de contacts et de préparation de campagnes SMS.

## Fonctionnalités V1
- Tableau de bord
- Ajout, recherche, suppression de contacts
- Import/export CSV
- Scanner d'une photo avec OCR (Tesseract.js dans le navigateur)
- Prévisualisation et validation manuelle des noms et numéros détectés
- Détection des doublons
- Simulation de campagnes et historique

## Mise en ligne sur GitHub Pages
1. À la racine du dépôt `sms-impact`, ajoutez `index.html`.
2. Copiez le contenu du fichier `index.html` fourni dans cette archive.
3. Ouvrez **Settings → Pages**.
4. Dans **Build and deployment**, choisissez **Deploy from a branch**.
5. Choisissez la branche **main** et le dossier **/(root)**, puis cliquez **Save**.
6. Attendez la publication. L'adresse sera normalement `https://pierreyabro93-cloud.github.io/sms-impact/`.

## Important
- Cette V1 ne transmet aucun SMS : les campagnes sont simulées.
- Les données sont conservées dans le stockage local du navigateur sur l'appareil utilisé.
- L'OCR est une aide : les numéros et les noms doivent être vérifiés avant enregistrement. Aucun nom n'est inventé.
- Pour l'envoi réel, il faudra un backend sécurisé et un fournisseur SMS. Ne placez jamais une clé API dans le code public du navigateur.
- N'importez que des contacts ayant accepté de recevoir vos messages et prévoyez un mécanisme de désinscription.
