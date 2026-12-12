# Chantiers

Appli de suivi des chantiers de peinture (PWA) : installable sur l'écran d'accueil, fonctionne hors connexion, synchronisée via Supabase (même compte que Budget et Camion).

- `index.html` : toute l'appli (chantiers enregistrés dans la table `budget_docs`, `coll = 'chantiers'`)
- `config.js` : URL et clé publique Supabase
- Photos : bucket privé `chantiers-photos` (un dossier par compte)

Par chantier : fiche client (appel, itinéraire, ajout à l'agenda Google), pièces et peintures (litres calculés), matériel à prévoir (envoyé dans « À racheter » de l'appli Camion), photos avant / pendant / après, heures, devis et paiements.
