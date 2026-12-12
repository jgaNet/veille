---
title: "Brief Exostic — 12 décembre 2026"
date: 2026-12-12T20:15:00+01:00
type: daily
feed: exostic
category: briefing
summary: "TypeScript 7.1 RC restaure l'API du compilateur ; accord en CMP sur la loi résilience (NIS2/DORA/REC), vote définitif attendu le 14 décembre, même jour que les échéances budgétaires déjà suivies."
---

# Brief Exostic — 12 décembre 2026

**Récapitulatif quotidien, 20 h 15 (heure de Paris)**

## 🛠️ Stack

### TypeScript 7.1 RC — retour de l'API du compilateur — note 8/10 🟢

Le 4 décembre 2026, l'équipe TypeScript (Microsoft) a publié la *release candidate* de TypeScript 7.1, huit mois après la version 7.0 qui avait introduit un compilateur natif (portage en Go, gain de vitesse revendiqué d'environ 10x) mais supprimé l'API programmatique du compilateur — dont dépendent linters, générateurs de code et bibliothèques comme ts-morph, parfois utilisées par l'outillage de frameworks TypeScript en architecture DDD/CQRS. La 7.1 RC restaure une API du compilateur remaniée et modulaire, ajoute des « content mappers » pour Vue et Svelte, et revendique jusqu'à 1,9x de gains de build et une mémoire divisée par deux par rapport à la 7.0.

**Confirmé.** La publication de la RC le 4 décembre 2026 et la restauration de l'API du compilateur — annonce officielle de Microsoft.
**Incertain.** Les chiffres de performance (1,9x, mémoire divisée par deux) reposent sur des benchmarks internes à l'éditeur, non reproduits indépendamment. La date de sortie stable n'est pas confirmée officiellement (presse spécialisée évoquant la deuxième semaine de décembre, sans source primaire).
**Ce que ça change : à surveiller.** Si un projet Exostic ou client dépend d'outils utilisant l'API du compilateur (ts-morph, certains plugins ESLint ou générateurs), la restauration de cette API lève le principal obstacle identifié lors du passage à la ligne 7.x. Attendre la version stable et vérifier la compatibilité des outils réellement utilisés avant toute migration en production ; rien d'urgent, la 7.0 reste supportée.

Sources : **primaire** — [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/) (devblogs.microsoft.com, 4 déc. 2026) ; **reprise** — [TypeScript 7.1.1 RC Released](https://www.warp2search.net/story/typescript-711-rc-released-compiler-api-returns-and-speed-soars/) (republication ntcompatible.com, chiffres non vérifiés indépendamment).

## 💼 Marché du conseil

### Loi résilience (NIS2 / DORA / REC) : accord en CMP, vote définitif le 14 décembre — note 8/10 🟢

Députés et sénateurs ont trouvé un accord en commission mixte paritaire le 10 décembre 2026 sur le projet de loi relatif à la résilience des infrastructures critiques et au renforcement de la cybersécurité (transposition des directives NIS 2 et REC et du règlement DORA, avec environ deux ans de retard — la France est poursuivie devant la Cour de justice de l'UE pour le retard sur NIS 2). Le texte élargit à environ 18 000 entités dans 18 secteurs critiques les obligations NIS 2 (ANSSI chef de file), transforme pour les opérateurs d'importance vitale (REC) le plan de sécurité en plan de résilience avec signalement d'incident sous 24 h, et introduit pour DORA un principe de proportionnalité pour les petites sociétés de financement. L'article controversé sur l'affaiblissement des messageries chiffrées, ajouté au Sénat puis supprimé par les députés en novembre, ne revient pas dans l'accord.

**Confirmé.** L'accord en CMP du 10 décembre 2026, et l'inscription à l'ordre du jour officiel de l'Assemblée nationale de l'examen des conclusions de la CMP en vote solennel le **lundi 14 décembre 2026 à 16 h**.
**Incertain.** La date exacte du vote au Sénat : la presse spécialisée l'annonce pour le lendemain (mardi 15 décembre), sans confirmation retrouvée sur une source officielle à l'heure de la rédaction. Le détail définitif de l'accord sur le point de désaccord signalé en novembre (sanctions financières visant les collectivités territoriales défaillantes au titre de NIS 2) n'a pas été rendu public dans le détail.
**Ce que ça change : à surveiller — vote le 14 (Assemblée) et vraisemblablement le 15 décembre (Sénat).** L'extension du périmètre NIS 2 peut concerner des clients d'Exostic au-delà des grandes entreprises historiquement visées (la facturation électronique et les établissements de santé sont cités parmi les ajouts). Rien à faire avant l'adoption définitive et la publication des textes d'application (décrets attendus pour préciser le périmètre exact et les délais de mise en conformité) ; ce point mérite d'être revu lors de leur parution.

Sources : **officielle** — [ordre du jour de l'Assemblée nationale (feuille verte)](https://www.assemblee-nationale.fr/dyn/static/seance/feuille-verte.pdf) ; **indépendante** — [LCP, « Cybersécurité : vers l'adoption définitive du projet de loi "cyber résilience" »](https://lcp.fr/actualites/cybersecurite-vers-l-adoption-definitive-du-projet-de-loi-cyber-resilience-446624) (10 déc. 2026) ; **indépendante** — [Dalloz actualité](https://www.dalloz-actualite.fr/flash/l-assemblee-adopte-enfin-projet-de-loi-cybersecurite) (contexte du 18 nov. 2026).

## 📅 Échéances à venir

- **2026-12-14** — PLF 2027 : poursuite de la nouvelle lecture à l'Assemblée nationale (séance 15 h), après le 49.3 du 11 décembre sur la partie recettes.
- **2026-12-14** — PLFSS 2027 : vote de deux motions de censure (séance 9 h) contre le 49.3 engagé le 11 décembre sur la partie recettes.
- **2026-12-14** (16 h) — Loi résilience (NIS2/DORA/REC) : vote solennel des conclusions de la commission mixte paritaire à l'Assemblée nationale ; vote au Sénat vraisemblablement le 15 décembre (non confirmé officiellement).
- **2027-01** (jour non précisé) — npm : fin de la publication directe par jeton d'accès contournant la 2FA.

## 🧭 Ce qu'il faut retenir

- Trois textes convergent vers le 14 décembre : nouvelle lecture du PLF, motions de censure sur le PLFSS, et vote définitif de la loi résilience (NIS2/DORA/REC) — une journée à suivre, sans qu'il y ait aujourd'hui d'action à engager.
- La restauration de l'API du compilateur dans TypeScript 7.1 RC lève, au stade de la *release candidate*, le principal frein identifié par l'écosystème d'outils depuis la réécriture native en TypeScript 7.0.
