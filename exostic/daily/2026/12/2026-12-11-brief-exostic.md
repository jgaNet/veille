---
title: "Brief Exostic — 11 décembre 2026"
date: 2026-12-11T20:15:00+01:00
type: daily
feed: exostic
category: briefing
summary: "Deux failles critiques officielles dans Kubernetes (kube-apiserver, kube-controller-manager) ; journée budgétaire française chargée (motions de censure rejetées, nouveaux 49.3 sur le PLFSS et le PLF 2027)."
---

# Brief Exostic — 11 décembre 2026

**Date de publication :** 11 décembre 2026, 20 h 15 (heure de Paris)
**Type : récapitulatif quotidien**

## 🔐 Sécurité

### Kubernetes : deux failles officielles CVSS 8,0 et 8,8 dans kube-apiserver et kube-controller-manager — note 9/10 🟢

**Confirmé.** Le Kubernetes Security Response Committee a publié le 8 décembre deux avis officiels (issues GitHub taguées `official-cve-feed`) :
- **CVE-2026-124275** (CVSS 8,0, kube-apiserver) : une condition de concurrence dans le rendu des colonnes d'affichage des CRD (paquet `jsonpath` de `client-go`, mot-clé `range`) peut provoquer un plantage du serveur d'API, voire une exécution de code selon l'architecture — à condition de pouvoir créer ou modifier une CRD. Le code concerné existe depuis la v1.11.
- **CVE-2026-126533** (CVSS 8,8, kube-controller-manager) : une validation insuffisante d'une `ownerReference` permet, via le garbage collector, de détourner son jeton de compte de service vers une cible contrôlée par l'attaquant (par les sous-ressources `proxy` de pods/services/nodes) — les installations kubeadm courantes sont concernées.

Versions affectées : 1.37.0–1.37.3, 1.36.0–1.36.7, 1.35.11 et antérieures (et client-go équivalent). Versions corrigées : **1.37.4, 1.36.8, 1.35.12** (client-go 0.37.4/0.36.8/0.35.12).

**Incertain.** Aucune exploitation active documentée à ce jour. Les deux failles ont été trouvées par OpenAI, créditée dans l'avis ; aucun identifiant GHSA distinct n'a été vu, seules les issues GitHub officielles.

**Ce que ça change pour Exostic — à faire avant application du correctif.** Tout cluster Kubernetes en version 1.35 à 1.37 (ou antérieure) doit prévoir la mise à jour vers les versions corrigées, en priorité si des utilisateurs non administrateurs peuvent créer des CRD ou si l'installation suit un schéma kubeadm standard. En attendant, une politique d'admission restreignant la création de CRD à risque est documentée par le projet. Pas de raison de sur-réagir en l'absence d'exploitation connue, mais la fenêtre entre divulgation et correctif mérite d'être traitée rapidement.

**Sources**
- **Source primaire** — [Issue officielle CVE-2026-124275](https://github.com/kubernetes/kubernetes/issues/144789), [Issue officielle CVE-2026-126533](https://github.com/kubernetes/kubernetes/issues/144790) (Kubernetes Security Response Committee)
- **Reprise technique** — [ComputingForGeeks](https://computingforgeeks.com/kubernetes-cve-2026-124275-126533-check-patch/), [CyberSecurityNews](https://cybersecuritynews.com/two-kubernetes-vulnerabilities/amp/)

## 💼 Marché du conseil

### Budget 2027 : les deux premières motions de censure sur le PLFSS rejetées, nouveaux 49.3 sur le PLFSS et le PLF — note 7/10 🟢

**Confirmé.** Ce vendredi 11 décembre, séance chargée à l'Assemblée nationale (confirmée par la page officielle de l'Assemblée nationale) :
- 9h–12h : les deux motions de censure déposées après le 49.3 du 8 décembre sur l'article liminaire et la 1ère partie du PLFSS 2027 ont été **rejetées** (motion LFI/communistes/écologistes à 125 voix, motion socialiste à 172 voix — 289 nécessaires ; scrutins n° 10419 et 10420 selon la page officielle de l'Assemblée).
- 12h02 : le Premier ministre a engagé un **nouveau 49.3** sur la partie 2 (recettes) du PLFSS 2027. Deux nouvelles motions de censure ont aussitôt été déposées (Écologistes/LFI/communistes à 13h07, et une motion socialiste de Boris Vallaud) ; leur examen est fixé au **lundi 14 décembre, 9h**, selon la page officielle de l'Assemblée.
- 16h36 : un **49.3** a aussi été engagé sur la partie recettes du **PLF 2027** (budget de l'État), dont la nouvelle lecture se poursuit le 14 décembre à 15h.

**Incertain.** Les décomptes de voix (125/172) et les horaires précis proviennent du fil en direct de l'AFP (repris par Europe1) ; la page officielle des scrutins de l'Assemblée ne donnait pas encore le détail chiffré au moment de la rédaction. L'adoption définitive des deux textes n'est pas acquise : elle dépend des motions de censure du 14 décembre, pour lesquelles le RN a indiqué ne pas avoir « de raison de censurer », ce qui resterait à confirmer ce jour-là. Des mesures fiscales évoquées (revalorisation des retraites à l'inflation, abattement de 10 % plafonné à 1 000 €/foyer, surtaxe de 700 M€ sur les grandes entreprises) restent au stade d'amendements, non votées définitivement.

**Ce que ça change pour Exostic — à surveiller d'ici le 14 décembre.** Rien à décider avant l'adoption définitive des deux textes : les dispositions fiscales et sociales applicables à une SAS de conseil et à son dirigeant (IS, cotisations, seuils) ne sont pas stabilisées tant que les motions de censure du 14 décembre n'ont pas tranché. Mérite une vérification une fois le texte définitivement adopté et publié, auprès de l'expert-comptable pour toute application concrète — pas de conseil fiscal personnalisé ici.

**Sources**
- **Source primaire** — [Page officielle Assemblée nationale — motions de censure PLFSS](https://www.assemblee-nationale.fr/dyn/actualites-accueil-hub/examen-de-2-motions-de-censure-apres-engagement-de-la-responsabilite-du-gouvernement-49-al.3-sur-l-article-liminaire-et-la-1ere-partie-du-projet), [Page officielle Assemblée nationale — PLF 2027 nouvelle lecture](https://www.assemblee-nationale.fr/dyn/actualites-accueil-hub/projet-de-loi-de-finances-pour-2027-examen-en-nouvelle-lecture)
- **Indépendante (presse, AFP)** — [Europe1 — budget de l'État 2027, 49.3 sur les recettes](https://www.europe1.fr/politique/en-direct-budget-de-letat-2027-sebastien-lecornu-declenche-a-nouveau-le-493-sur-la-partie-recettes-1255907)

## 📅 Échéances à venir

- **14 décembre 2026** — Vote des deux motions de censure contre le 49.3 du PLFSS (partie recettes) ; poursuite en parallèle de la nouvelle lecture du PLF 2027 à l'Assemblée (séance 15h) — voir ci-dessus.
- **Janvier 2027 (date non précisée)** — npm : fin de la publication directe par jeton d'accès contournant la 2FA (annoncée par GitHub, « targeting January 2027 »).

## 🧭 Ce qu'il faut retenir

Deux failles critiques touchant des composants centraux de Kubernetes (serveur d'API et contrôleur de garbage collection) viennent d'être officiellement documentées et corrigées : à traiter avant exploitation, sans précipitation puisqu'aucune n'est connue à ce jour. Côté budget, la séquence du 11 décembre (motions rejetées, deux nouveaux 49.3) ne change rien de concret tant que les textes ne sont pas définitivement adoptés — ce qui se jouera le 14 décembre et les jours suivants.
