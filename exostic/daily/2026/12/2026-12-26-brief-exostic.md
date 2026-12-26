---
title: "Brief Exostic — 26 décembre 2026"
date: 2026-12-26T20:00:00+01:00
type: daily
feed: exostic
category: briefing
summary: "Un seul sujet retenu : la date cible de fin des jetons npm contournant la 2FA est précisée au 28 février 2027 (et non plus « janvier 2027 »). Les échéances PLF/PLFSS et loi résilience n'ont pas évolué depuis le 23 décembre."
---

# Brief Exostic — 26 décembre 2026

Journée calme (23 au 26 décembre) : un seul sujet franchit le seuil d'entrée. Les deux échéances institutionnelles suivies (budget 2027, loi résilience) n'ont pas bougé au 26 décembre à 20 h.

## 🔐 Sécurité

### npm : la fin des jetons contournant la 2FA précisée au 28 février 2027 (et non plus « janvier 2027 ») — note 8/10 🟢

**Résumé.** Le changelog officiel de GitHub du 14 décembre 2026 vise désormais le **28 février 2027** comme date cible pour la suppression automatique des jetons d'accès granulaires (GAT) « bypass-2FA » autorisant la publication directe sur npm. La cible précédemment suivie ici (« janvier 2027 », signalée le 2026-12-22 d'après la documentation npm, sans jour précis) est remplacée par cette date plus tardive et plus précise.

**Confirmé.** À cette échéance, npm prévoit d'expirer automatiquement les jetons GAT bypass-2FA à publication directe. Deux alternatives restent disponibles : la publication directe classique avec 2FA, et le « trusted publishing » (jeton OIDC émis à la volée depuis une CI, par exemple GitHub Actions) ; une troisième voie, le « staged publishing », permet de continuer à utiliser un jeton GAT bypass-2FA mais soumet chaque version à l'approbation d'un mainteneur authentifié en 2FA.

**Incertain.** GitHub qualifie explicitement cette date de cible (« targeting »), pas d'échéance ferme — elle a déjà été précisée une fois depuis l'annonce initiale et pourrait encore bouger.

**Ce que ça change pour Exostic : à surveiller.** Qui publie des paquets npm via un jeton classique ou un jeton GAT en contournement de la 2FA dispose d'environ deux mois de marge supplémentaire par rapport à ce qui était supposé en décembre. Le point reste à vérifier avant la bascule vers le « trusted publishing » ou un flux d'approbation en 2FA, sans urgence tant que les jetons actuels fonctionnent.

**Sources :**
- **Source primaire** — [GitHub Changelog, 14 décembre 2026](https://github.blog/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/)
- **Indépendante** — [DecryptionDigest](https://www.decryptiondigest.com/blog/npm-bypass-2fa-tokens-expire-february-2027-trusted-publishing-github-actions)
- **Indépendante** — [tproger.ru](https://tproger.ru/news/npm-nametil-na-28-fevralya-2027-otzyv-tokenov-publikacii-v-obhod)

## 📅 Échéances à venir

- **2026-12-30 (environ, non confirmé)** — Loi résilience (NIS2/DORA/CER) : promulgation attendue ; aucune saisine du Conseil constitutionnel contre ce texte n'apparaît sur conseil-constitutionnel.fr au 26 décembre.
- **2026-12-31 (au plus tard)** — PLF et PLFSS 2027 : décision du Conseil constitutionnel toujours attendue — les dossiers 2026-919 DC (loi de finances) et 2026-918 DC (PLFSS) restent classés « affaires en instance » sur conseil-constitutionnel.fr au 26 décembre, aucune décision publiée.
- **2027-02-01** — AWS Lambda : blocage de la création de fonctions `nodejs20.x` et `nodejs18.x`.
- **2027-02-28 (cible, non confirmée)** — npm : fin des jetons contournant la 2FA (voir ci-dessus).
- **2027-02-28** — Kubernetes 1.35 : fin de vie côté projet amont (passage en maintenance le 28 décembre 2026, confirmé sur kubernetes.io).

## 🧭 Ce qu'il faut retenir

Les deux échéances institutionnelles majeures (budget 2027, loi résilience) restent suspendues à l'identique depuis le dernier brief, sans décision nouvelle au 26 décembre. Le seul mouvement de la période est administratif et vient de npm, qui précise sa propre échéance de sécurité : un flou « janvier 2027 » devient une cible explicite au 28 février 2027 — un rappel que ces dates cibles bougent et méritent d'être revérifiées plutôt que planifiées sur la première annonce.
