---
title: "Brief Exostic — 22 décembre 2026"
date: 2026-12-22T20:00:00+01:00
type: daily
feed: exostic
category: briefing
summary: "Jour calme : l'échéance npm de janvier 2027 (fin des jetons contournant la 2FA) entre dans la fenêtre des 30 jours ; calendrier PLF/PLFSS et loi résilience inchangé."
---

# Brief Exostic — 22 décembre 2026

Journée sans alerte à volume significatif. Une seule information nouvelle à retenir — une échéance déjà suivie qui entre dans sa fenêtre de signalement — plus un point de suivi mineur sur une faille Node.js déjà connue.

## 🔐 Sécurité

### npm : fin de la publication directe par jeton contournant la 2FA — 8/10 🟢

La documentation officielle npm confirme que la publication directe de nouvelles versions via un jeton d'accès granulaire en écriture avec contournement de la 2FA ("bypass-2FA") sera supprimée en janvier 2027 (jour exact non précisé). Resteront possibles, avec ce type de jeton : la lecture des paquets privés et la mise en attente d'une publication via le flux "stage only".

**Confirmé.** Calendrier annoncé et confirmé à plusieurs reprises depuis juillet 2026 par GitHub/npm (billets de changelog officiels des 31 juillet et 18 septembre 2026) et toujours affiché sur la documentation officielle à jour (docs.npmjs.com).

**Incertain.** Aucun jour précis du mois de janvier n'est donné. GitHub/npm a déjà ajusté le calendrier de cette dépréciation à plusieurs reprises par le passé (étapes successives en 2025 puis 2026) ; rien ne garantit l'absence d'un nouveau report.

**Ce que ça change.** À faire avant l'échéance (environ janvier 2027) : toute automatisation de publication npm (CI/CD) utilisant encore un jeton d'accès avec contournement de la 2FA doit migrer vers un jeton "stage only" ou, mieux, vers le "trusted publishing" (OIDC, sans jeton stocké).

Sources croisées : docs.npmjs.com/about-access-tokens (documentation officielle) ; github.blog/changelog, billets des 31 juillet et 18 septembre 2026 (annonces officielles).

### Suivi — Node.js CVE-2026-143945 : un score CVSS circule, mais pas via l'avis officiel — 4/10 🟠

Depuis le 17 décembre, une entrée **non revue** ("Unreviewed") de la base GitHub Security Advisories (GHSA-x786-6gw9-p85p) affiche un score CVSS de 9,8 pour cette faille déjà corrigée (Node.js 26.15.1 — voir le brief du 20 décembre 2026).

**Confirmé.** L'avis officiel Node.js (nodejs.org, « Node.js 26.15.1 fixes a critical vulnerability in JSON.parse », 17 décembre) ne publie toujours, à ce jour, aucun score CVSS chiffré — seulement une gravité qualitative « Critical » — et ne mentionne aucune exploitation observée dans la nature ; il confirme un exploit RCE reproduit en interne par l'équipe sécurité, dans des conditions précises (serveur exposant directement le JSON analysé, sans reverse proxy HTTP comme nginx devant l'application).

**Incertain.** Le score 9,8 provient d'une entrée explicitement non revue par GitHub (pas de NVD, pas de l'éditeur) ; à prendre avec prudence tant qu'aucune base revue ne le confirme.

**Ce que ça change.** Rien à faire de plus : la recommandation reste celle du 20 décembre (mettre à jour vers Node.js 26.15.1). Ce point est un simple ajustement de suivi, pas une nouvelle action.

Sources croisées : github.com/advisories/GHSA-x786-6gw9-p85p (non revu) ; nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability (avis officiel).

## ✅ À faire

- Vérifier d'ici fin janvier 2027 qu'aucune automatisation de publication npm ne dépend encore d'un jeton contournant la 2FA ; migrer vers un jeton "stage only" ou le "trusted publishing" (OIDC).

## 📅 Échéances à venir

- 2026-12-30 (environ, non confirmé) — Loi résilience (NIS2/DORA/CER) : promulgation attendue (délai usuel de 15 jours après l'adoption définitive par le Sénat le 15 décembre, sauf saisine du Conseil constitutionnel).
- 2026-12-31 (au plus tard) — PLF et PLFSS 2027 : promulgation attendue après une éventuelle saisine du Conseil constitutionnel (adoption définitive actée le 18 décembre).
- 2027-01 (jour non précisé) — npm : fin de la publication directe par jeton contournant la 2FA (voir ci-dessus).

## 🧭 Ce qu'il faut retenir

- Le calendrier du PLF/PLFSS 2027 et de la loi résilience (NIS2/DORA/CER) n'a pas bougé depuis le brief du 21 décembre : adoption définitive actée pour les deux textes, mais ni saisine du Conseil constitutionnel ni promulgation confirmées à ce jour. La page des décisions et affaires du Conseil constitutionnel n'affiche aucune entrée sur ces textes au moment de la rédaction (dernière décision listée : 17 décembre, sujet sans rapport) — ce qui ne prouve pas l'absence de saisine, seulement qu'elle n'apparaît pas encore publiquement.
- L'échéance npm de janvier 2027 entre dans la fenêtre des 30 jours : c'est le moment de vérifier les pipelines de publication npm si ce n'est pas déjà fait.
- Le point sur CVE-2026-143945 illustre un écart courant entre bases de vulnérabilités tierces (scores parfois générés automatiquement, non revus) et avis éditeur officiel : vérifier toujours la source primaire avant de prioriser un correctif sur la seule foi d'un score affiché ailleurs.
