# ART Pilot V1.1 - Concevoir

Application web autonome pour structurer plusieurs trains SAFe et préparer leur roadmap. Aucune installation, aucun compte, aucun serveur.

## Fonctionnalités
- Création, modification, duplication, archivage et suppression de trains.
- Fiche train : chaîne de valeur, mission, périmètre, RTE et Product Management.
- Gestion des équipes : mission, périmètre, typologie facultative, effectif, compétences et rôles.
- Backlog de Features : initiative, produit, priorité, trimestre, PI, équipe pressentie, taille et statut.
- Roadmap visuelle trimestrielle.
- Sauvegarde automatique locale, export JSON complet ou par train, import JSON, export CSV des Features.

## Publier sur GitHub Pages
1. Extraire l'archive et déposer `index.html` et `README.md` à la racine du dépôt `aduplouy/art-pilot` (branche `main`).
2. Dans GitHub : **Settings > Pages > Build and deployment**.
3. Choisir **Deploy from a branch**, branche `main`, dossier `/ (root)` et enregistrer.
4. Adresse attendue : https://aduplouy.github.io/art-pilot/

## Données et limites
Les données sont stockées via `localStorage` dans le navigateur courant. Elles ne sont **pas** partagées entre collaborateurs. Exporter régulièrement le JSON pour sauvegarder et transférer les données. L'import d'un export complet remplace les données locales après confirmation ; l'import d'un train l'ajoute comme copie.

GitHub Pages est public. Ne pas saisir de données internes ou confidentielles. La V1.1 est un prototype fonctionnel avec données fictives. Les modules PI Planning, dépendances, risques et suivi de PI ne sont pas encore implémentés.
