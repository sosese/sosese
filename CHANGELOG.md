# CHANGELOG — sosese.tech

Versions publiées (`ghcr.io/sosese/sosese:<tag>`) et déploiements. Le détail est dans git (`git log vA..vB`).

## Journal des déploiements

Une ligne par `deploy.sh` ou rollback (RUNBOOK §3.2, §4).

| Date | En ligne | Précédente | Remarque |
|---|---|---|---|
| 2026-12-13 | `v0.13` | `v0.12` | textes et mentions légales ; vérifications de `deploy.sh` OK, production identique au tag (RUNBOOK §8) |
| 2026-10-27 | `v0.12` | `v0.11` | correctif de sécurité Node.js 22.23.3 → 22.23.4 ; vérifications de `deploy.sh` OK, formulaire de contact vérifié en production |
| 2026-10-09 | `v0.11` | `v0.10` | envois plus rapides |
| 2026-10-09 | `v0.10` | `v0.9` | questionnaire vérifié en production |
| 2026-10-07 | `v0.9` | `v0.9-v2-preview.1` | premier déploiement par `deploy.sh` ; build du tag identique à la production |
| 2026-09-21 env. | `v0.9-v2-preview.1` | `v0.8` | préversion hors de `main`, non consignée à l'époque |
| 2026-09-15 | `v0.2` | — | première mise en production |

## Non publié

Rien.

## Versions

| Tag | Date | Contenu |
|---|---|---|
| `v0.13` | 2026-12-13 | textes alignés sur les contrats clients : ce qui est remis (accès, mode d'emploi, méthode, réglages, rapports), lieu d'hébergement, maintenance, essai de dix jours ouvrés, construction en 4 à 12 semaines, ce que l'assistant garde, calcul des prix (règle dans `DESIGN.md`, « Copy ») ; mentions légales et confidentialité sans champ « à compléter » |
| `v0.12` | 2026-10-27 | **sécurité** : image de base épinglée sur `node:22.23.4-alpine` (failles Node.js du 21/10/2026, dont CVE-2026-111497, RCE dans le décodeur Brotli, probablement atteignable par les corps de requête compressés en `br`) ; documentation resserrée, composants et CSS non utilisés supprimés ; logo client optimisé (69 → 42 ko) ; actions GitHub à jour (Node 24) |
| `v0.11` | 2026-10-09 | envois plus rapides : accusé de réception après la réponse, connexion SMTP gardée ouverte |
| `v0.10` | 2026-10-08 | site « moins geek » : voix en « je », offre en trois assistants, témoignage de Jason, sobriété visuelle, planche du protocole ; `deploy.sh` accepte les préversions |
| `v0.9` | 2026-10-07 | questionnaire prospects, hero en texte seul, scripts `release.sh` / `deploy-vps.sh` |
| `v0.9-v2-preview.1` | 2026-09-21 | préversion hors de `main` (branche `codex/site-v2`) |
| `v0.8` | 2026-09-20 | nouveau visuel de hero, accueil resserré |
| `v0.7` | 2026-09-17 | contenu de la `v0.6` avec les dépendances de la `v0.5` |
| `v0.6` | 2026-09-17 | **jamais publiée** (test de démarrage en échec, piège 13) |
| `v0.5` | 2026-09-15 | terminal animé pour tous |
| `v0.4` | 2026-09-15 | cas client, dépendances de la `v0.2` rétablies |
| `v0.3` | 2026-09-15 | **jamais publiée** (piège 13) |
| `v0.2` | 2026-09-15 | première mise en production |
| `v0.1` | 2026-09-15 | première image |
