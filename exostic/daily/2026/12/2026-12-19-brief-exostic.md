---
title: "Brief Exostic — 19 décembre 2026"
date: 2026-12-19T19:20:00+01:00
type: daily
feed: exostic
category: briefing
summary: "Budget 2027 (PLF et PLFSS) définitivement adopté le 18 décembre, direction le Conseil constitutionnel avant promulgation ; TypeScript 7.1 passe en version stable le 17 décembre."
---

# Brief Exostic — 19 décembre 2026

## 💼 Marché du conseil

### PLF et PLFSS 2027 : adoption définitive actée le 18 décembre — note 9/10 🟢

Les députés ont rejeté vendredi 18 décembre les quatre dernières motions de
censure déposées par LFI, les écologistes, le PCF et le PS contre les deux
textes budgétaires (scores rapportés : 119 et 149 voix côté PLFSS, 120 et 142
voix côté PLF, sur 288 nécessaires). Le Rassemblement national, qui avait
obtenu deux concessions sur les retraites (revalorisation selon l'inflation,
garantie de ne pas rendre imposables de nouveaux retraités), n'a pas voté ces
motions. C'est le quatorzième rejet de motion depuis le 11 décembre, en
réponse à sept recours à l'article 49.3 sur les deux textes. Le PLF et le
PLFSS pour 2027 sont donc définitivement adoptés — premier budget adopté
sans loi spéciale depuis 2024. La cible de déficit public affichée est de
5 % du PIB (le Haut Conseil des finances publiques la juge atteignable mais
à risque de dérapage ; la Banque de France table plutôt sur 5,4 %).

**Confirmé :** le rejet des quatre motions le 18 décembre et l'adoption
définitive des deux textes (deux rédactions indépendantes concordantes,
datées du 18 et du 19 décembre).

**Incertain :** plusieurs groupes, dont Renaissance, ont annoncé vouloir
saisir le Conseil constitutionnel — en particulier sur des mesures à effet
rétroactif (nouvelle fiscalité 2026 des indemnités de rupture de contrat).
Aucune des sources consultées ne confirme qu'une saisine a été formellement
déposée, ni la date de promulgation, qui reste donc une échéance à
confirmer plutôt qu'un fait acquis.

**Ce que ça change :** à surveiller jusqu'à la décision du Conseil
constitutionnel et la promulgation — c'est elle, et non le vote du 18
décembre, qui fixera le millésime 2027 du barème, des cotisations et de la
TVA applicables à une SAS de conseil. Rien à faire avant cette publication
au Journal officiel.

**Sources croisées :** [ouest-france.fr, 18 décembre, 21 h 36](https://www.ouest-france.fr/economie/budget-collectivites-etat/les-ultimes-motions-de-censures-contre-le-gouvernement-rejetees-a-lassemblee-le-budget-2027-est-desormais-definitivement-adopte-ddebbe10-fb00-11f1-a606-fb5dc38b9a4b) et [echosplus.com, 19 décembre](https://echosplus.com/2026/12/19/budget-2027-les-budgets-de-letat-et-de-la-securite-sociale-definitivement-adoptes/) — deux rédactions indépendantes rapportant les mêmes scrutins avec des détails chiffrés cohérents.

## 🛠️ Stack

### TypeScript 7.1 : version stable publiée le 17 décembre — note 9/10 🟢

Microsoft a publié TypeScript 7.1 en version stable (la RC datait du 4
décembre). Principales nouveautés : les **content mappers**, un point
d'extension pour les formats intégrant du TypeScript/JavaScript (Vue,
Astro, Svelte, CSS Modules…) ; une nouvelle API du compilateur réorganisée
en plusieurs points d'entrée (`typescript/sync`, `typescript/async`,
`typescript/ast`…) ; le support des **attributs d'import dans les modules
ambiants** et des **source phase imports**, utiles pour WebAssembly ; la
cible de compilation `es2026` ; un support expérimental WebAssembly
(`wasip1`). Microsoft annonce des gains de performance mesurés sur son
propre projet de référence (mui-docs) : jusqu'à 2,2× plus rapide et environ
49 % de mémoire en moins.

**Confirmé :** la publication et le contenu du changelog (source primaire :
l'éditeur lui-même, qui fait autorité sur ses propres notes de version —
9/10 sur l'existence et le contenu annoncé).

**Incertain :** les gains de performance chiffrés (2,2×, -49 %) ne reposent
que sur le propre banc d'essai de l'éditeur, non reproduit de façon
indépendante — à ne pas prendre pour une mesure générale.

**Changement potentiellement cassant :** les vérifications sur les
paramètres de type conditionnels distributifs sont plus strictes ; du code
qui compilait auparavant peut désormais produire une erreur (l'éditeur
recommande de retirer une contrainte inutile ou d'ajouter une vérification
conditionnelle). Les définitions DOM (`lib.dom.d.ts`) ont aussi été mises à
jour.

**Ce que ça change :** à surveiller avant une montée de version sur un
projet existant — tester la compilation avec TypeScript 7.1 avant de
l'adopter, en particulier si le code utilise des types conditionnels
génériques ; rien d'urgent, TypeScript 7.0 reste supporté.

**Sources croisées :** [devblogs.microsoft.com, 17 décembre](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/) (source primaire, éditeur).

## 📅 Échéances à venir

- 2026-12-31 (au plus tard) — PLF et PLFSS 2027 : promulgation attendue après une éventuelle saisine du Conseil constitutionnel (adoption définitive actée le 18 décembre) — marché
- 2026-12-30 (environ, non confirmé) — Loi résilience (NIS2/DORA/CER) : promulgation attendue (délai usuel de 15 jours après l'adoption définitive du 15 décembre, sauf saisine du Conseil constitutionnel) — marché
- 2027-01 (jour non précisé) — npm : fin de la publication directe par jeton d'accès contournant la 2FA — sécurité

## 🧭 Ce qu'il faut retenir

- Le budget 2027 (État et Sécurité sociale) est définitivement adopté après
  une séquence de sept recours à l'article 49.3 et quatorze motions de
  censure rejetées depuis le 11 décembre ; la dernière étape avant une
  entrée en vigueur certaine est le passage, éventuel, devant le Conseil
  constitutionnel.
- TypeScript confirme un rythme de versions majeures plus soutenu qu'avant
  (7.0 en juin, 7.1 en décembre), avec cette fois une vérification de
  types resserrée à tester avant mise à jour.
- Hors ces deux points, la journée (depuis le brief du 17 décembre, le 18
  décembre n'ayant rien produit de retenable) n'a pas donné d'information
  suffisamment corroborée sur la sécurité de la stack ou les secteurs
  clients d'Exostic.
