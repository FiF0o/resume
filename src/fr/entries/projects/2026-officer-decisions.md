---
title: Publication des décisions administratives d’une collectivité
organization: Collectivité locale
location: Londres, Royaume-Uni
start: 2026-08-01
end: 2026-12-04
---

Une collectivité locale londonienne doit publier les décisions de ses agents avec un compte rendu écrit légal complet, et souhaitait réduire sa dépendance à un logiciel historique de gestion des instances. Responsable technique et Architecte — seul ingénieur, travaillant avec des agents de codage IA — mes responsabilités :

- Conception du service : approbation dans Microsoft 365, publication sur Cloudflare Workers, D1 et R2, avec 14 décisions d’architecture documentées.
- Séparation des services de lecture et d’écriture, ingestion limitée au réseau de la collectivité et données conservées dans l’UE.
- Rejet des comptes rendus légaux incomplets et exclusion des données d’approbation internes de la version publique.
- Qualité automatisée : environ 320 tests, 98 à 100 % de couverture de lignes, contrôles de contrat et d’accessibilité.

**Échelle :** 300 décisions par an (marge jusqu’à 720) · 500 requêtes par heure en pic · 24 à 97 ms au p95 en tests de charge locaux · 0 % d’erreurs à 500 utilisateurs virtuels.
**Résultat :** première mise en production en décembre 2026 après 79 pull requests en environ 3,5 mois ; coût d’exploitation de la plateforme d’environ 69 $ par an.
