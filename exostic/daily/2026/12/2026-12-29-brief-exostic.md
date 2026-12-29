---
title: "Brief Exostic — 29 décembre 2026"
date: 2026-12-29T20:15:00+01:00
type: daily
feed: exostic
category: briefing
summary: "Kubernetes 1.38 publié (GA) ; mise en garde officielle contre un faux canal de divulgation de vulnérabilités (sorona.xyz) pour Kubernetes et etcd. PLF/PLFSS 2027 et loi résilience toujours sans décision."
---

# Brief Exostic — 29 décembre 2026

**Date de publication :** 29 décembre 2026, 20 h 15 (heure de Paris)

## 🛠️ Stack

### Kubernetes 1.38 « The Lotus of the Heart » publié — note 9/10 🟢

Version mineure passée en disponibilité générale le 16 décembre 2026 (troisième et dernière version majeure de l'année pour le projet).

**Établi :** passent en stable le redimensionnement des ressources d'un pod sans redémarrage (CPU/mémoire), le budget de ressources au niveau du pod, le partitionnement de périphériques à la demande (dont le partage de GPU via le MIG Nvidia), les conditions de liaison de périphériques, la transition de SPDY vers WebSockets pour les connexions du serveur API, et `kubectl` kuberc. nftables devient le backend par défaut de kube-proxy.

**Incertain :** le calendrier précis d'entrée en maintenance/fin de vie de 1.38 n'est donné que par la page officielle des patch releases (maintenance à partir du 28 décembre 2027, fin de vie le 28 février 2028) ; aucune source indépendante ne le confirme séparément, mais c'est un fait documentaire directement vérifiable sur le dépôt du projet.

**Ce que ça change :** rien à faire dans l'immédiat — aucune migration n'est requise, et les nouvelles fonctionnalités stables (redimensionnement de pod, partage de GPU) sont à évaluer au cas par cas pour des clusters qui en tireraient parti. À surveiller : le passage de nftables en backend par défaut de kube-proxy peut modifier le comportement réseau de clusters remis à niveau sans configuration explicite.

**Sources :**
- **Source primaire** — [Kubernetes v1.38: The Lotus of the Heart](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/) ; [calendrier des versions](https://kubernetes.io/releases/patch-releases/)
- **Indépendante** — [Kubernetes 1.38 advances resource optimization and cluster networking (Network World)](https://www.networkworld.com/article/4262598/kubernetes-1-38-advances-resource-optimization-and-cluster-networking.html)
- **Indépendante** — [Kubernetes 1.38 Makes Pod Resource Resizing, GPU Partitioning Stable (LinuxIAC)](https://linuxiac.com/kubernetes-1-38-makes-pod-resource-resizing-gpu-partitioning-stable/)

## 🔐 Sécurité

### Mise en garde officielle contre un faux canal de divulgation de vulnérabilités Kubernetes/etcd — note 8/10 🟢

Le comité de sécurité du projet Kubernetes (Security Response Committee), seul organisme habilité (CNA) à attribuer des CVE pour Kubernetes et etcd, a publié le 15 décembre un communiqué signalant qu'un site, sorona.xyz, se présentait depuis le 10 décembre comme un canal officiel de divulgation de vulnérabilités pour ces deux projets et proposait une prime (bug bounty) pour leur signalement.

**Établi :** il ne s'agit pas d'une faille technique dans Kubernetes ou etcd, mais d'un tiers non autorisé qui tente de capter des rapports de sécurité. Les canaux officiels restent : par e-mail au Security Response Committee ou via HackerOne pour Kubernetes, par le formulaire de signalement GitHub pour etcd.

**Incertain :** le communiqué ne précise pas si sorona.xyz a retiré ses pages depuis la mise en demeure, ni l'identité derrière ce site, ni si des rapports de vulnérabilités réelles y ont déjà été déposés.

**Ce que ça change :** rien à faire pour la plupart des équipes — aucune vulnérabilité confirmée n'est en cause. À surveiller pour quiconque signale ou suit des failles Kubernetes/etcd : ignorer sorona.xyz et n'utiliser que les canaux officiels listés ci-dessus.

**Sources :**
- **Source primaire** — [Joint Statement on sorona.xyz and Vulnerability Disclosures (kubernetes.io)](https://kubernetes.io/blog/2026/12/15/sorona-statement/)

## 📅 Échéances à venir

- 2026-12-30 (environ, non confirmé) — Loi résilience (NIS2/DORA/CER) : promulgation attendue (délai usuel de 15 jours après l'adoption définitive par le Sénat le 15 décembre), toujours non confirmée par un texte officiel ; aucune saisine du Conseil constitutionnel contre ce texte ne figure sur conseil-constitutionnel.fr au 29 décembre.
- 2026-12-31 (au plus tard) — PLF et PLFSS 2027 : décision du Conseil constitutionnel toujours attendue (dossiers 2026-919 DC et 2026-918 DC classés « affaires en instance » sur conseil-constitutionnel.fr au 29 décembre, aucune décision publiée), promulgation suspendue jusque-là.

## 🧭 Ce qu'il faut retenir

- Kubernetes publie sa troisième version majeure de l'année dans les délais habituels, avec un accent sur la gestion fine des ressources (redimensionnement de pod, partage de GPU) plutôt que sur des changements cassants — aucune urgence de migration.
- Le projet Kubernetes doit aussi défendre l'intégrité de son propre processus de divulgation de vulnérabilités face à un faux canal commercial, rappel utile que la provenance d'un programme de bug bounty mérite d'être vérifiée avant d'y soumettre quoi que ce soit.
- Les deux grandes échéances législatives françaises (loi résilience, PLF/PLFSS 2027) restent suspendues à une décision du Conseil constitutionnel attendue d'ici le 31 décembre, sans mouvement constaté depuis le point hebdomadaire du 28 décembre.
