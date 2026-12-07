# YOUNES CRM — socle de transition vers Digital Loyalty Card

Interface CRM bilingue (Français / العربية), thème clair. Authentification Supabase avec clé publishable côté navigateur.

## Modules conservés dans cette branche
- Dashboard
- Contacts
- Entreprises
- Opportunités
- Tâches
- Notes
- Gestion des sociétés (accès administrateur)

## Modules retirés de l'interface dans cette branche
- Commandes HERMANO et son écran de synchronisation
- MS HOUSE BARBER et son interface de gestion
- Page publique de réservation Barber et fichiers statiques associés

## Configuration actuelle
- Projet Supabase CRM : `axmtmljpdwmpsclxzldt`
- URL : `https://axmtmljpdwmpsclxzldt.supabase.co`
- Le site HERMANO FOOD et son projet Supabase distinct ne font pas partie de cette branche et ne doivent pas être modifiés.

## Important — nettoyage de la base non effectué
Cette branche retire les interfaces et fichiers du dépôt uniquement. Les tables `crm_barber_*`, `crm_external_orders`, `crm_tenants`, les migrations et l'Edge Function `crm-hermano-sync` restent présentes dans Supabase jusqu'à réalisation et vérification d'une sauvegarde complète et d'un plan de migration réversible.

## Sécurité déjà appliquée au projet CRM
Les privilèges `TRUNCATE` ont été retirés de `anon` et `authenticated` sur les tables du schéma `public`. Le rôle `service_role` et les privilèges du propriétaire restent inchangés.

## Prochaine étape
Concevoir et tester le modèle multi-tenant Digital Loyalty Card (Super Admin, commerçants, employés, clients, cartes, points/tampons, récompenses et transactions) avant toute suppression de tables ou déploiement de cette branche.
