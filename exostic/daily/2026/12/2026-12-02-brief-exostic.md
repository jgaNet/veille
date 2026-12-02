---
title: "Brief Exostic — 2 décembre 2026"
date: 2026-12-02T20:15:00+01:00
type: daily
feed: exostic
category: briefing
summary: "La date de la séance publique de nouvelle lecture du PLFSS 2027 est de nouveau au 8 décembre sur le dossier officiel de l'Assemblée nationale, après la correction du 1er décembre indiquant le 7 — ce champ s'est révélé instable sur quatre lectures en deux semaines, donc à reconfirmer plutôt qu'à retenir tel quel. Une publication de sécurité Node.js est annoncée pour le 9 décembre, sans détail encore. Les deux échéances du jour (fin de support standard EKS 1.34, blocage par défaut de pull_request_target) sont arrivées comme prévu, sans changement."
---

# Brief Exostic — 2 décembre 2026

**20 h 15 (heure de Paris)**

## 💼 Marché du conseil

### PLFSS 2027 : la date de la séance en nouvelle lecture oscille entre le 7 et le 8 décembre — note 6/10 🟠

**Résumé :** le dossier législatif officiel du PLFSS 2027 sur assemblee-nationale.fr, relu directement ce jour, indique à nouveau **mardi 8 décembre 2026** pour la « Discussion en séance publique » de la nouvelle lecture — l'inverse de la correction publiée hier (7 décembre). La page indique aussi 922 amendements déposés en commission (contre 921 relevés le 1er décembre), confirmant au moins que la page continue d'être mise à jour.

**Établi :** la commission des affaires sociales est bien saisie au fond depuis le 20 novembre 2026 sur le texte n° 3488 (nouvelle lecture), et les rapports de la commission mixte paritaire (désaccord du 20 novembre) ont été déposés le 26 novembre — ces étapes-là n'ont pas varié d'une lecture à l'autre.

**Incertain :** le seul champ « discussion en séance publique » a été lu successivement comme 8 décembre (18 et 30 nov.), 7 décembre (26 nov., 1er déc.), puis de nouveau 8 décembre (ce jour) — quatre lectures, deux valeurs, sans qu'aucun communiqué ou dépêche ne vienne confirmer un changement réel de calendrier entre ces dates. Il est donc plus probable qu'il s'agisse d'un champ peu fiable à cette lecture qu'une succession de reports réels. Aucune source indépendante (agenda de la séance, presse parlementaire) n'a pu être consultée pour trancher dans le temps imparti à ce passage.

**Ce que ça change pour Exostic : à surveiller.** Rien de spécifique aux SAS de conseil n'est encore arrêté dans ce texte. Ne pas fixer une date précise pour suivre l'issue de la nouvelle lecture ; retenir plutôt « première ou deuxième semaine de décembre » et revérifier via l'agenda de la semaine de séance publique de l'Assemblée nationale plutôt que via la seule page dossier, qui s'est montrée instable sur ce point précis.

**Sources croisées :**
- **Source primaire** — [Dossier législatif PLFSS 2027, Assemblée nationale](https://www.assemblee-nationale.fr/dyn/17/dossiers/PLFSS_2027) (lu directement le 2 décembre 2026)
- Voir aussi les briefs des 30 novembre et 1er décembre 2026, qui rapportaient chacun une date différente.

## 🛠️ Stack

### Node.js : une publication de sécurité annoncée pour le 9 décembre 2026 — note 8/10 🟢 (fait de l'annonce)

**Résumé :** le blog officiel de Node.js liste une publication à venir intitulée « Wednesday, December 9, 2026 Security Releases », catégorisée « Vulnerabilities ». Aucun détail (CVE, versions concernées, niveau de gravité) n'est encore publié.

**Établi :** la date de publication elle-même, annoncée par le projet Node.js sur son propre blog.

**Incertain :** tout le reste — gravité, versions touchées, nature des failles corrigées. Rien à décider avant la publication effective.

**Ce que ça change pour Exostic : à surveiller.** Prévoir de vérifier les notes de version le 9 décembre ou juste après, comme pour toute publication de sécurité Node.js ; aucune action avant que le détail soit connu.

**Sources croisées :**
- **Source primaire** — [Node.js Blog](https://nodejs.org/en/blog/) (lu directement le 2 décembre 2026)

---

Les deux échéances qui tombaient aujourd'hui sont arrivées comme annoncé, sans surprise ni changement par rapport aux derniers relevés : le support standard de Kubernetes 1.34 sur Amazon EKS se termine ce jour (bascule en support étendu facturé), et la règle GitHub Actions bloquant par défaut `pull_request_target` sur les dépôts publics sans politique d'événements entre en application. Les deux sortent du suivi des échéances. Rien d'autre de suffisamment établi et nouveau ce jour sur la sécurité ou les secteurs clients : pas de nouvel avis CERT-FR depuis le 18 novembre touchant la stack d'Exostic, pas de panne AWS significative relevée, et aucun fait structurant repéré dans les secteurs clients.

## 📅 Échéances à venir

- 2026-12-07 ou 2026-12-08 — PLFSS 2027 : séance publique en nouvelle lecture à l'Assemblée nationale (date instable, voir ci-dessus).
- 2026-12-09 — PLF 2027 : séance publique au Sénat, scrutin public annoncé sur l'ensemble du texte, 16 h 30 (calendrier qualifié de « susceptible d'être modifié à tout moment » par le Sénat lui-même).
- 2026-12-09 — Node.js : publication de sécurité annoncée, détails inconnus à ce stade.

## 🧭 Ce qu'il faut retenir

- La date de la séance de nouvelle lecture du PLFSS 2027 s'est révélée instable sur quatre lectures successives de la même page officielle (8, 8, 7, 8 décembre) : à ce stade, mieux vaut suivre l'agenda de séance de l'Assemblée nationale que ce seul champ du dossier législatif.
- Trois échéances tombent dans la même fenêtre de quelques jours début décembre (PLFSS, PLF, publication de sécurité Node.js) sans qu'aucune n'impose encore d'action concrète.
- Journée calme par ailleurs : les deux échéances techniques attendues (EKS 1.34, GitHub Actions) sont passées sans incident ni changement.
