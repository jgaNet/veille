---
title: "Brief Exostic — 10 décembre 2026"
date: 2026-12-10T20:15:00+01:00
type: daily
feed: exostic
category: briefing
summary: "Sécurité : les CVE de la publication Node.js du 9 décembre sont désormais détaillés (17 corrections, 4 notées HIGH). Marché : le Sénat adopte le PLF 2027, la commission mixte paritaire échoue le jour même, nouvelle lecture à l'Assemblée."
---

# Brief Exostic — 10 décembre 2026

**Date de publication :** 10 décembre 2026, 20 h 15 (heure de Paris)

## 🔐 Sécurité

### Node.js : les CVE de la publication de sécurité du 9 décembre sont désormais détaillés — 8/10 🟢

La publication de sécurité annoncée la veille (lignes 22.x/24.x/26.x) liste
désormais 17 corrections. Versions corrigées : v22.24.0, v24.24.0, v26.15.0.
Quatre failles notées **High**, communes aux trois lignes : un
use-after-free HTTP/2 déclenchable par un `RST_STREAM` combiné à
`respondWithFD()` (crash distant) ; un contournement TLS où `authorized:
true` reste vrai après une renégociation vers un certificat non autorisé ;
un contournement de la vérification des IP du certificat via un littéral
IPv6 entre crochets ; un déni de service dans le module crypto déclenché par
une clé PEM contenant certains en-têtes. Les autres corrections sont notées
**Medium** ou **Low** (fuite d'identifiants dans un message d'erreur proxy,
plusieurs contournements de vérification TLS plus spécifiques, une
condition de course dans le modèle de permissions).

**Établi :** la liste des identifiants CVE, les versions touchées et
corrigées, lues directement dans le billet officiel de sécurité
nodejs.org — source primaire et éditeur.

**Incertain :** ces identifiants n'ont pas été recoupés aujourd'hui dans la
base NVD/cve.org ni dans un avis CERT-FR séparé ; la note est plafonnée en
conséquence tant que ce recoupement indépendant n'est pas fait.

**Ce que ça change :** à faire — tout projet sur les lignes 22, 24 ou 26
devrait planifier la montée vers v22.24.0 / v24.24.0 / v26.15.0,
prioritairement là où les connexions TLS sortantes valident des certificats
clients ou des pairs (les deux failles TLS High touchent directement cette
logique).

**Sources croisées :** nodejs.org (billet officiel du 9 décembre, primaire) ;
pas de confirmation indépendante vérifiée à ce passage.

## 💼 Marché du conseil

### PLF 2027 : adopté par le Sénat, la commission mixte paritaire échoue le jour même — 9/10 🟢

Le Sénat a adopté le texte du projet de loi de finances pour 2027 (texte
n° 40) le 9 décembre 2026, au terme de la discussion en séance ouverte le
20 novembre. La commission mixte paritaire, réunie le jour même, a constaté
un désaccord (rapport n° 262, résultat n° 263) ; le texte est transmis à
l'Assemblée nationale pour une nouvelle lecture, dont la date n'est pas
encore connue.

**Établi :** l'adoption par le Sénat, l'échec de la CMP et la transmission
pour nouvelle lecture, lus directement sur le dossier législatif officiel du
Sénat.

**Incertain :** le détail du scrutin (voix pour/contre) n'a pas pu être
retrouvé à ce passage ; la date de la nouvelle lecture à l'Assemblée n'est
pas encore fixée.

**Ce que ça change :** à surveiller — le calendrier budgétaire se poursuit
sans rupture de service à ce stade ; rien à faire dans l'immédiat pour une
SAS de conseil, mais le texte définitif (taux, seuils, dispositifs
applicables en 2027) reste ouvert tant que l'Assemblée n'a pas statué en
nouvelle lecture, en parallèle du PLFSS 2027 toujours sous la menace d'une
motion de censure (voir échéances).

**Sources croisées :** senat.fr/dossier-legislatif/pjlf2027.html (primaire,
officielle).

## 📅 Échéances à venir

- PLFSS 2027 : motion de censure annoncée par LFI après l'engagement de
  l'article 49.3 en nouvelle lecture (8 décembre) ; délai constitutionnel de
  48 h, date de vote toujours non officiellement fixée à ce passage.
- PLF 2027 : nouvelle lecture à l'Assemblée nationale après l'échec de la
  CMP (9 décembre) ; date non encore connue.
- npm : fin annoncée de la publication directe par jeton d'accès
  contournant la 2FA, ciblée pour janvier 2027 (jour non précisé par
  l'éditeur).

## 🧭 Ce qu'il faut retenir

Le calendrier budgétaire 2027 (PLF et PLFSS) reste incertain à dix jours de
la fin d'année civile, entre nouvelle lecture et menace de motion de
censure — une situation à suivre plutôt qu'une alerte en soi tant qu'aucun
texte n'est définitivement adopté ou rejeté. Côté stack, la publication de
sécurité Node.js du 9 décembre confirme un niveau de gravité réel (quatre
failles High sur la couche TLS/HTTP2) qui justifie une mise à jour
planifiée plutôt qu'urgente, en l'absence de preuve d'exploitation active.
