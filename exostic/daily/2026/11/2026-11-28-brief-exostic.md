---
title: "Brief Exostic — 28 novembre 2026"
date: 2026-11-28T20:15:00+01:00
type: daily
feed: exostic
category: briefing
summary: "Rappel d'échéance : fin du support standard d'Amazon EKS 1.34 dans 4 jours, bascule automatique en support étendu facturé. Rien d'autre de retenable sur la stack, le marché du conseil ou les secteurs clients depuis le brief du 26 novembre."
---

# Brief Exostic — 28 novembre 2026

**Date de publication :** 28 novembre 2026, 20 h 15 (heure de Paris)

## 🛠️ Stack

### Amazon EKS 1.34 : fin du support standard dans 4 jours (2 décembre) — note 9/10 🟢

**Établi :** la documentation officielle AWS confirme que le support standard de Kubernetes 1.34 sur EKS se termine le **2 décembre 2026** (UTC+0). Passé cette date, les clusters basculent **automatiquement** en support étendu, facturé **0,60 $ par cluster et par heure** (0,10 $ de frais de support standard + 0,50 $ de supplément), sans action requise ni confirmation préalable. Le support étendu lui-même se termine le 2 décembre 2027 ; un cluster non mis à jour au-delà de cette date est migré d'office vers la plus ancienne version encore sous support étendu, sans préavis d'AWS.

**Incertain :** rien — la date et le tarif sont documentés directement par AWS (page EKS Kubernetes versions et page de tarification EKS), lus à la source primaire ce jour.

**Ce que ça change :** à surveiller / à faire avant le 2 décembre 2026. Pour tout cluster EKS encore en 1.34, vérifier la version active (`kubectl version` / console EKS) et planifier la montée vers 1.35 ou une version plus récente si l'on veut éviter la facturation supplémentaire ; pas d'urgence technique — le cluster continue de fonctionner normalement en support étendu — mais un coût qui démarre silencieusement si rien n'est fait.

**Sources croisées :**
- Source primaire — [Amazon EKS Kubernetes versions](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) (lu directement, 28 novembre 2026)
- Source primaire — [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/) (lu directement, 28 novembre 2026)

Cette échéance figurait déjà dans `exostic/state/echeances.md` depuis son amorçage (20 septembre 2026) ; elle n'avait plus été resignalée depuis et tombe maintenant dans la fenêtre des 30 jours — d'où ce rappel avant son expiration.

---

Rien d'autre de suffisamment établi et nouveau depuis le brief du 26 novembre sur la sécurité, le marché du conseil (le calendrier PLFSS 2027 / loi résilience / PLF 2027 suit son cours sans évolution rapportée) ou les secteurs clients.

## 📅 Échéances à venir

- 2026-12-02 — PLFSS 2027 : nouvelle lecture à l'Assemblée nationale (commission des affaires sociales dès le 30 novembre, séance publique annoncée à partir du 7 décembre), après échec de la commission mixte paritaire du 26 novembre.
- 2026-12-02 — GitHub Actions : application de la règle par défaut bloquant `pull_request_target` sur les dépôts publics sans politique d'événements (déjà signalée le 8 novembre).
- 2026-12-02 — Amazon EKS 1.34 : fin du support standard, bascule en support étendu facturé 0,60 $/cluster/heure (signalée ci-dessus).
- 2026-12-09 — PLF 2027 : séance publique au Sénat, scrutin public annoncé sur l'ensemble du texte, 16 h 30 (calendrier qualifié de « susceptible d'être modifié à tout moment » par le Sénat lui-même).

## 🧭 Ce qu'il faut retenir

Décembre regroupe plusieurs échéances de nature très différente qui tombent à quelques jours d'intervalle : une bascule technique silencieuse (EKS), une règle de sécurité CI/CD (GitHub Actions), et deux textes budgétaires encore en discussion (PLFSS, PLF) dont le calendrier reste, par nature, sujet à report.