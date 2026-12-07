---
title: Modernisation d’un registre public des licences
organization: Collectivité locale
location: Londres, Royaume-Uni
start: 2026-04-01
end: 2026-11-30
---

Une collectivité locale londonienne doit publier en ligne ses licences d’établissement et les demandes en cours ; son registre reposait sur un module de CMS en fin de vie, lent et sans recherche. Responsable technique et Architecte de solution, mes responsabilités :

- Conception d’une architecture edge-first (Next.js sur Cloudflare Workers, D1, R2) où les requêtes publiques n’atteignent jamais les systèmes internes.
- Développement d’un chargement nocturne qui n’importe que les champs autorisés, isole les lignes invalides et bascule les données de façon atomique.
- Refonte de la recherche et des fiches selon les modèles GOV.UK, avec un objectif WCAG 2.2 AA.
- Livraison avec des agents de codage IA encadrés par des contrôles stricts : environ 1 180 tests unitaires et 105 tests navigateur, analyses de sécurité en CI.

**Échelle :** environ 30 500 enregistrements · 122 193 lignes chargées chaque nuit · dimensionné pour 78 000 pages vues par jour · 335 ms au p95 sur l’environnement de test déployé.
**Résultat :** environ 80 pull requests en 7 mois ; chargements de données en production depuis novembre 2026, ouverture au public après validation sécurité ; coût d’exploitation estimé à environ 13 £ par mois et par environnement.
