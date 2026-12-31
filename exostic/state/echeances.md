# Échéances suivies — flux exostic

Dates qui engagent : fins de support, entrées en application de textes, dates
limites nouvelles, votes attendus sur un texte suivi. Chaque passage regarde
si l'une d'elles a bougé, la signale une fois lorsqu'elle approche (environ
30 jours avant) et la retire une fois passée. Voir `exostic/CONSIGNES.md`, § 8.

Seules figurent ici des dates tirées d'une source officielle, avec le lien.
40 lignes au plus, classées par date croissante.
Format : `- AAAA-MM-JJ — échéance — [nature] — état (confirmé / projet / reporté) — source officielle — chemin de l'alerte`

- 2027-02-01 — AWS Lambda : blocage de la création de fonctions `nodejs20.x` et `nodejs18.x` (runtimes dépréciés ; blocage de la mise à jour le 2027-03-03) — [stack] — confirmé (dates modifiables par AWS) — https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html — exostic/alerts/2026/09/2026-09-22-01-32-aws-app-mesh-fin-de-support-30-septembre.md
- 2027-02-28 (cible, non confirmée) — npm : fin de la publication directe par jeton d'accès contournant la 2FA, date désormais précisée (remplace le « janvier 2027 » imprécis signalé le 2026-12-22) ; restent la publication directe en 2FA, le « trusted publishing » (OIDC depuis une CI) et le « staged publishing » (jeton bypass-2FA limité, version soumise à l'approbation d'un mainteneur en 2FA) — [securite] — projet (date cible selon le changelog officiel GitHub du 14 décembre 2026, qualifiée de « targeting », peut encore bouger) ; signalée le 2026-12-26 — https://github.blog/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/ — exostic/daily/2026/12/2026-12-26-brief-exostic.md
- 2027-02-28 — Kubernetes 1.35 : fin de vie côté projet amont (EKS 1.35 : fin du support standard le 2027-03-27) — [stack] — confirmé — https://kubernetes.io/releases/patch-releases/ — exostic/alerts/2026/09/2026-09-20-11-00-kubernetes-1-34-fin-de-vie-node-26-lts.md
- 2027-04-30 — Node.js 22 : fin de vie — [stack] — confirmé — https://github.com/nodejs/Release — exostic/alerts/2026/09/2026-09-20-11-00-kubernetes-1-34-fin-de-vie-node-26-lts.md
- 2027-04-30 — AWS Lambda : dépréciation du runtime `nodejs22.x` (blocage de la création le 2027-06-01, de la mise à jour le 2027-07-01) — [stack] — confirmé (dates modifiables par AWS) — https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html — exostic/alerts/2026/09/2026-09-22-01-32-aws-app-mesh-fin-de-support-30-septembre.md
- 2027-06-28 — Kubernetes 1.36 : fin de vie côté projet amont (EKS 1.36 : fin du support standard le 2027-08-02) — [stack] — confirmé — https://kubernetes.io/releases/patch-releases/ — exostic/alerts/2026/09/2026-09-20-11-00-kubernetes-1-34-fin-de-vie-node-26-lts.md
- 2027-09-01 — Facturation électronique : émission et e-reporting obligatoires pour les PME et micro-entreprises — [marche] — confirmé (date légale en vigueur, modifiable par une loi de finances) — https://www.economie.gouv.fr/tout-savoir-sur-la-facturation-electronique-pour-les-entreprises — exostic/alerts/2026/09/2026-09-20-11-05-facturation-electronique-reception-obligatoire.md
- 2027-10-28 — Kubernetes 1.37 : fin de vie côté projet amont — [stack] — confirmé — https://kubernetes.io/releases/patch-releases/ — exostic/alerts/2026/09/2026-09-20-11-00-kubernetes-1-34-fin-de-vie-node-26-lts.md
- 2027-12-02 — AI Act : application des obligations des systèmes à haut risque de l'annexe III (dont emploi et recrutement), après report par l'omnibus numérique sur l'IA — [marche] — confirmé — https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai — aucune alerte (amorçage du 2026-09-20)
- 2027-12-11 — Cyber Resilience Act : pleine application (exigences essentielles, conformité, marquage CE ; signalement étendu aux « stewards » de logiciels libres) — [marche] — confirmé — https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act — exostic/alerts/2026/09/2026-09-20-10-55-cra-signalement-vulnerabilites-24h.md
- 2028-02-28 — Kubernetes 1.38 : fin de vie côté projet amont (entrée en maintenance le 2027-12-28) — [stack] — confirmé — https://kubernetes.io/releases/patch-releases/ — exostic/daily/2026/12/2026-12-29-brief-exostic.md
- 2028-04-30 — Node.js 24 : fin de vie — [stack] — confirmé — https://github.com/nodejs/Release — exostic/alerts/2026/09/2026-09-20-11-00-kubernetes-1-34-fin-de-vie-node-26-lts.md
- 2028-08-02 — AI Act : application des obligations des systèmes à haut risque de l'annexe I (produits réglementés) — [marche] — confirmé — https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai — aucune alerte (amorçage du 2026-09-20)
