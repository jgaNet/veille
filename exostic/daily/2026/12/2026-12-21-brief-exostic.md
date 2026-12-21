---
title: "Brief Exostic — 21 décembre 2026"
date: 2026-12-21T20:15:00+01:00
type: daily
feed: exostic
category: briefing
summary: "Point hebdomadaire du lundi : le budget 2027 (PLF et PLFSS) est adopté définitivement depuis le 18 décembre, mais ni une saisine du Conseil constitutionnel ni une promulgation ne sont confirmées à ce jour ; même situation d'attente pour la loi résilience (NIS2/DORA/CER). Sur la stack, la faille critique Node.js 26 signalée le 17 décembre reste sans exploitation active documentée."
---

# Brief Exostic — 21 décembre 2026

**20 h 15 (heure de Paris) — point hebdomadaire du lundi**

## 💼 Marché du conseil

### Budget 2027 et loi résilience : adoptés, mais ni saisine ni promulgation confirmées — note 9/10 🟢

**Résumé :** le PLF et le PLFSS 2027 ont été adoptés définitivement le 18 décembre
(texte adopté n° 413 et n° 412 à l'Assemblée nationale, après rejet des
dernières motions de censure). La loi résilience (NIS2/DORA/CER) a été
adoptée par les deux chambres les 14 et 15 décembre et attend sa suite. Les
dossiers législatifs officiels de l'Assemblée nationale (PLF 2027, PLFSS
2027) et du Sénat (résilience), relus directement ce jour, ne mentionnent
ni promulgation ni saisine du Conseil constitutionnel pour aucun des trois
textes ; la page des décisions du Conseil constitutionnel, également relue
directement, ne fait apparaître aucune affaire liée à ces textes parmi ses
décisions les plus récentes (la dernière, du 17 décembre, porte sur un
texte sans rapport). Une recherche en ligne a fait remonter un article
évoquant une saisine du PLFSS par LFI, mais la page n'a pas pu être rechargée
pour en vérifier la date et le texte concerné (une autre page du même
recoupement semble se rapporter au PLFSS 2026, déjà tranché, et non à celui
de 2027) : cette piste n'est donc pas retenue comme établie.

**Confirmé :** l'adoption définitive des trois textes aux dates ci-dessus,
par lecture directe des dossiers législatifs officiels.

**Incertain :** l'existence et le contenu d'une éventuelle saisine du
Conseil constitutionnel sur le PLF ou le PLFSS 2027 ; la date exacte de
promulgation des trois textes, qui doit intervenir d'ici le 31 décembre
pour le budget (délai constitutionnel) et vers le 30 décembre pour la loi
résilience (délai usuel après adoption, non confirmé par un texte officiel).

**Ce que ça change pour Exostic : à surveiller.** Rien à faire avant la
publication des textes au Journal officiel. Les dispositions à vérifier le
moment venu restent celles déjà identifiées (facturation électronique,
régime social et fiscal des indépendants pour le budget ; périmètre NIS2
et obligations de signalement pour la loi résilience) — voir les briefs du
16 et du 19 décembre.

**Sources croisées :**
- **Source primaire** — [Dossier législatif PLF 2027, Assemblée nationale](https://www.assemblee-nationale.fr/dyn/17/dossiers/PLF_2027) (lu directement le 21 décembre 2026)
- **Source primaire** — [Dossier législatif PLFSS 2027, Assemblée nationale](https://www.assemblee-nationale.fr/dyn/17/dossiers/plfss_2027) (lu directement le 21 décembre 2026)
- **Source primaire** — [Dossier législatif résilience, Sénat](https://www.senat.fr/dossier-legislatif/pjl24-033.html) (lu directement le 21 décembre 2026, dossier non clos à cette date)
- **Source primaire** — [Décisions du Conseil constitutionnel](https://www.conseil-constitutionnel.fr/les-decisions) (lu directement le 21 décembre 2026, aucune affaire listée sur ces trois textes)
- Piste non retenue, non revérifiable aujourd'hui : [banquedesterritoires.fr, « PLFSS : le Conseil constitutionnel saisi par LFI »](https://www.banquedesterritoires.fr/plfss-le-conseil-constitutionnel-saisi-par-lfi)

## 🔐 Sécurité

### Node.js 26 : faille `JSON.parse()` (CVE-2026-143945), toujours sans exploitation active documentée — note 9/10 🟢

**Résumé :** aucune évolution depuis le brief du 20 décembre, qui détaille la
faille et son correctif (26.15.1). Relecture directe de l'avis officiel
nodejs.org ce jour : toujours aucun score CVSS publié, toujours aucune
exploitation dans la nature signalée par l'éditeur. Plusieurs éditeurs de
sécurité (parties intéressées, qui vendent des produits de détection) ont
publié des analyses reprenant l'avis officiel depuis le 18 décembre, sans
preuve supplémentaire d'exploitation (ni échantillon, ni journal
d'attaque) : une bannière publicitaire associée au mot « NemesIIS » sur
l'un de ces articles ne se rapporte à aucune donnée concrète sur cette CVE.

**Ce que ça change :** inchangé — à faire sans délai pour tout projet resté
en Node.js 26.x non mis à jour vers 26.15.1 ; rien à faire pour Node.js 22
ou 24.

**Sources croisées :**
- **Source primaire** — [nodejs.org, avis officiel](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability) (relu directement le 21 décembre 2026, dernière mise à jour affichée : 17 décembre)
- **Partie intéressée** — [socradar.io, 18 décembre](https://socradar.io/blog/cve-2026-143945-nodejs-json-parse-rce/) (éditeur de renseignement sur les menaces ; confirme l'absence de rapport public d'exploitation)
- Voir le brief du 20 décembre 2026 pour le détail complet de la faille.

## 📅 Échéances à venir

- 2026-12-30 (environ, non confirmé) — Loi résilience (NIS2/DORA/CER) : promulgation attendue — marché
- 2026-12-31 (au plus tard) — PLF et PLFSS 2027 : promulgation attendue après une éventuelle saisine du Conseil constitutionnel — marché
- 2027-01 (jour non précisé) — npm : fin de la publication directe par jeton d'accès contournant la 2FA — sécurité

## 🧭 Ce qu'il faut retenir

- Le budget 2027 et la loi résilience sont tous deux adoptés mais pas
  encore promulgués : une semaine de plus sans confirmation officielle
  d'une saisine du Conseil constitutionnel ni d'une date de publication au
  Journal officiel, malgré une échéance constitutionnelle qui approche
  (31 décembre pour le budget).
- La faille critique Node.js 26 (CVE-2026-143945), annoncée le 17 décembre
  avec son correctif, n'a connu aucune évolution vérifiable cette semaine :
  pas de score CVSS publié, pas d'exploitation active documentée — la
  recommandation reste de mettre à jour sans attendre pour qui tourne
  encore en 26.x non patché.
- Semaine par ailleurs calme sur le reste du périmètre : rien de nouveau et
  suffisamment établi sur Kubernetes, AWS, npm (hors l'échéance de janvier
  déjà suivie), TypeScript, la facturation électronique ou les secteurs
  clients d'Exostic depuis le brief du 19 décembre.
