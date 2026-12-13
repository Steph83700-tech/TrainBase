# TrainBase 1.0-a1 — candidat à validation
Extraction réversible de V12.2, sans modification fonctionnelle. L'écran conserve volontairement le titre V12.2. Les cinq scripts classiques restent chargés dans leur ordre d'origine ; les dépendances globales et surcharges historiques sont conservées. Les 18 PNG sont extraits sans réencodage, avec empreintes SHA-256. CSS externe.

## Installation et test
Décompresser intégralement le ZIP. Sur ordinateur, ouvrir index.html dans un navigateur, ou servir le dossier avec `python -m http.server 8000` puis ouvrir http://localhost:8000. Sur smartphone, privilégier un hébergement de test HTTPS privé ; ne pas publier les sauvegardes personnelles. Ne pas déplacer index.html seul. Pas encore de PWA ni de service worker.

Avant tout essai, exporter une sauvegarde depuis V12.2 et conserver l'original. Utiliser un profil navigateur de test ou une origine distincte : la clé localStorage renfo-v10 reste inchangée et deux versions sur la même origine peuvent partager les données. Importer une copie JSON via Suivi, vérifier les cinq séances et trois modèles, exporter puis comparer. Tester les cinq onglets, séance classique, circuits et multiblocs, reprise, chronomètre, sept animations, CSV et impression. Ne pas remplacer la version de production avant validation.

## Contrôles
- node --check : cinq scripts OK.
- Reconstruction de la source V12.2 à partir des fichiers extraits : égalité exacte du texte, y compris les données base64.
- 18 PNG distincts, empreintes dans media/SHA256SUMS.txt.
- Essai Chromium automatisé bloqué par politique de navigation (ERR_BLOCKED_BY_ADMINISTRATOR, file et HTTP local) avant chargement : aucun test fonctionnel exécuté.
- Les risques de stockage et défauts connus de V12.2 restent présents. IndexedDB, fixtures complémentaires, recette appareil et refactorisation métier restent à faire.
- Aucune donnée personnelle incluse dans ce dossier.
