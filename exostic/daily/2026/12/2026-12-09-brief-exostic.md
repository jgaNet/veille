---
title: "Brief Exostic — 9 décembre 2026"
date: 2026-12-09T20:15:00+01:00
type: daily
feed: exostic
category: briefing
summary: "PLFSS 2027 : nouvelle lecture engagée par 49.3, motion de censure annoncée. PLF 2027 : séance publique au Sénat ce jour, résultat non connu à l'heure de la rédaction. Node.js : publication de sécurité du 9 décembre confirmée (gravité élevée), détail à paraître."
---

# Brief Exostic — 9 décembre 2026

## 💼 Marché du conseil

### PLFSS 2027 : nouvelle lecture engagée par le Gouvernement via l'article 49.3 — note 8/10 🟢

Le 8 décembre 2026, en nouvelle lecture, le Premier ministre Sébastien Lecornu a engagé la responsabilité du Gouvernement sur le texte au titre de l'article 49, alinéa 3 de la Constitution, au lieu d'un vote classique en séance.

**Établi :** le compte rendu officiel de l'Assemblée nationale (séance du 8 décembre) mentionne l'intervention du Premier ministre au titre de l'article 49.3 sur le PLFSS 2027. La presse parlementaire avait anticipé ce recours dès le 1ᵉʳ décembre.

**Incertain :** le compte rendu consulté ne précise pas encore le périmètre exact couvert par l'engagement (article liminaire et première partie, selon la presse) ni l'issue d'une éventuelle motion de censure. La France insoumise a annoncé le dépôt d'une motion ; son adoption dépendra surtout des positions du groupe socialiste et du Rassemblement national, toutes deux présentées comme incertaines par la presse parlementaire. Le délai constitutionnel de 48 h avant un vote de censure situerait un éventuel scrutin autour du 10-11 décembre, sans date officiellement confirmée à ce stade.

**Ce que ça change :** rien à faire dans l'immédiat — aucune mesure n'est définitivement adoptée tant que le risque de censure n'est pas levé. Un gouvernement renversé renverrait l'ensemble du calendrier budgétaire à zéro (comme en 2024-2025) et retarderait d'autant les mesures fiscales et sociales applicables à une SAS de conseil (barème, cotisations, seuils). À surveiller dans les prochains jours.

**Qui parle :** l'exécutif a intérêt à présenter le recours au 49.3 comme maîtrisé ; les oppositions qui annoncent une censure ont intérêt à dramatiser le rapport de force. L'analyse ci-dessus s'appuie sur le compte rendu officiel pour le fait, et sur la presse parlementaire (LCP) pour le contexte politique, signalé comme tel.

**Sources :** [Assemblée nationale — compte rendu du 8 décembre 2026](https://www.assemblee-nationale.fr/dyn/17/comptes-rendus/seance/session-ordinaire-de-2026-2027) (officielle) · [LCP — « Budget 2027 : le premier 49.3 d'une longue série déclenché ce mardi ? »](https://lcp.fr/actualites/budget-2027-le-premier-493-d-une-longue-serie-declenche-ce-mardi-446472) · [LCP — « Budget 2027 : Sébastien Lecornu prêt à recourir au 49.3 »](https://lcp.fr/actualites/budget-2027-sebastien-lecornu-pret-a-recourir-au-493-446182)

### PLF 2027 : séance publique au Sénat ce jour, résultat non connu à l'heure de la rédaction — note 6/10 🟠

Le dossier législatif officiel du Sénat annonce une discussion en séance publique avec scrutins publics le 9 décembre 2026, dans la suite de l'examen entamé le 19 novembre. À l'heure de la rédaction de ce brief (fin d'après-midi, heure de Paris), la page officielle ne mentionne pas encore de résultat de vote ni d'étape postérieure à la première lecture au Sénat.

**Ce que ça change :** rien à faire — à surveiller au prochain passage pour le résultat du vote et la suite du calendrier (CMP ou nouvelle lecture).

**Sources :** [Sénat — dossier législatif PLF 2027](https://www.senat.fr/dossier-legislatif/pjlf2027.html) (officielle, consultée le 9 décembre)

## 🔐 Sécurité

### Node.js : publication de sécurité du 9 décembre confirmée, gravité élevée sur les trois lignes maintenues — note 7/10 🟢

Node.js a confirmé sa publication de sécurité du mercredi 9 décembre 2026 (« ou peu après ») pour les lignes 22.x, 24.x et 26.x, avec une gravité maximale corrigée de niveau **HIGH** sur chacune des trois lignes.

**Confirmé :** la date et le niveau de gravité maximal, par le billet officiel du projet.

**Incertain :** les identifiants CVE, les versions précises corrigées et le détail des failles ne sont pas encore publiés par les notes de version individuelles à l'heure de la rédaction de ce brief.

**Ce que ça change :** à surveiller d'ici le prochain passage — préparer la montée de version sur les lignes 22.x/24.x/26.x dès la publication des notes de version détaillées, sans attendre un correctif si une exploitation active venait à être signalée.

**Sources :** [nodejs.org — Wednesday, December 9, 2026 Security Releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) (officielle)

## 📅 Échéances à venir

- PLFSS 2027 : issue de la nouvelle lecture (motion de censure éventuelle, calendrier d'adoption visé par le Gouvernement avant fin décembre) — à surveiller, voir ci-dessus.
- PLF 2027 : résultat de la séance du 9 décembre au Sénat, puis suite de la navette — https://www.senat.fr/dossier-legislatif/pjlf2027.html
- 2027-01 (jour non précisé) — npm : fin de la publication directe par jeton d'accès contournant la 2FA — https://github.blog/changelog/2026-09-18-stage-only-npm-tokens-for-safer-automation/
- 2027-02-01 — AWS Lambda : blocage de la création de fonctions `nodejs20.x` et `nodejs18.x` — https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html
- 2027-02-28 — Kubernetes 1.35 : fin de vie amont (EKS 1.35 : fin du support standard le 2027-03-27) — https://kubernetes.io/releases/patch-releases/

## 🧭 Ce qu'il faut retenir

1. Le budget 2027 entre dans sa phase la plus incertaine : le Gouvernement a choisi le 49.3 sur le PLFSS plutôt qu'un vote, ce qui ouvre un risque de censure dans les prochains jours sans qu'aucune issue ne soit acquise à ce stade.
2. Le calendrier des deux textes budgétaires (PLF et PLFSS) reste donc en mouvement ; les mesures fiscales et sociales qui concernent une SAS de conseil ne peuvent pas être tenues pour définitives avant la levée de ce risque.
3. Rien d'urgent côté stack à ce jour : la publication de sécurité Node.js du 9 décembre est confirmée mais sans détail technique encore disponible — à traiter dès que les notes de version précisent CVE et versions corrigées.
