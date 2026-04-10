# AutoEmprunt Médéric — Gestion Automatisée des Emprunts d'Ordinateurs
![Badge](https://img.shields.io/badge/Status-Production-green) ![Stack](https://img.shields.io/badge/Stack-Airtable%20%2B%20N8N-blue) ![Trigger](https://img.shields.io/badge/Trigger-Webhook-purple) ![Version](https://img.shields.io/badge/Version-1.1-lightgrey)

Workflow N8N qui automatise 100% du cycle d'emprunt d'ordinateurs portables — vérification du stock, validation/refus automatique, mail de réponse et invitation Outlook Calendar. Zéro intervention manuelle.

---

## 🎯 Problème & Solution

**Problème :** Chaque demande d'emprunt nécessitait ~10 min d'intervention manuelle — vérification visuelle dans Airtable, mail de réponse rédigé à la main, création d'événement Outlook. Avec un parc de 17 ordis et une centaine de demandes, le risque de sur-réservation était réel.  
**Solution :** Workflow N8N déclenché par Webhook — calcule le stock disponible en temps réel, valide ou refuse automatiquement, notifie l'emprunteur et crée l'invitation calendrier.  
**Impact :** ~10 min de traitement → ~5 secondes. Risque de sur-réservation éliminé. ~17 heures admin récupérées par an.

---

## 🚀 Architecture du workflow

```
Formulaire Airtable soumis
        ↓
Auto. Airtable → mail admin + appel Webhook N8N
        ↓
[N8N] Get a record → récupère la nouvelle demande
        ↓
[N8N] Search records → demandes validées sur ce créneau
        ↓
[N8N] Code JS → calcule stock dispo vs quantité demandée
        ↓
[N8N] If (est_disponible ?)
       ↓                    ↓
     true                 false
       ↓                    ↓
  Update Airtable      Update Airtable
  Autorisation = ✓     Refus = ✓
       ↓                    ↓
  Send Email           Send Email
  Confirmation         Refus
       ↓
  HTTP Request → Microsoft Graph API
  Invitation Outlook (emprunteur + admin)
```

---

## 🛠 Tech Stack

| Composant | Outil | Raison choisie |
|---|---|---|
| Collecte | Airtable Formulaire | Interface simple pour le personnel non-technique |
| Base de données | Airtable | Source de vérité unique — stock + historique |
| Déclenchement | Airtable Automation + Webhook | Pont natif entre Airtable et N8N |
| Orchestration | N8N Cloud v2.13+ | Logique métier, nœuds Microsoft natifs |
| Calcul stock | Nœud Code (JavaScript) | Souplesse — somme des quantités, pas des lignes |
| Routage | Nœud If | Décision binaire disponible / non disponible |
| Notifications | Microsoft Outlook (N8N) | Mail confirmation ou refus à l'emprunteur |
| Calendrier | Microsoft Graph API | Invitation multi-participants — nœud natif limité |

---

## ⚙️ Logique métier — ce qui compte vraiment

**Le calcul de stock ne compte pas les lignes — il somme les quantités.**

```javascript
const nbOrdisOccupes = conflitsValides.reduce((total, item) => {
  return total + (item.json["Nombre d'ordinateur et chargeur"] || 0);
}, 0);
```

**La condition de validation compare deux variables — pas une variable à zéro.**

```javascript
const est_disponible = nbDispo >= nbDemandes;
// 4 dispo, demande de 5 → false. Un simple "> 0" aurait validé à tort.
```

**Seules les demandes avec `Autorisation = true` consomment du stock.**

---

## 🔍 PM Insights & Arbitrages Clés

**Arbitrage 1 — Automatisation 100% vs validation semi-manuelle**  
L'option semi-manuelle aurait conservé un "clic de validation" par l'admin pour garder un contrôle humain. Écarté : le calcul de disponibilité est binaire et objectif — il n'y a aucun jugement humain à apporter. La validation automatique est plus rapide et plus fiable. L'admin reprend la main uniquement sur des cas hors-système (matériel en panne, demande urgente hors créneau).

**Arbitrage 2 — Agent IA écarté**  
Un agent LLM avait été envisagé pour rédiger le résumé admin avant validation. Écarté pour trois raisons : données déjà structurées (pas besoin d'interprétation), résultat prévisible (le mail de confirmation est toujours le même), coût et latence injustifiés pour une mise en forme de variables fixes. Un nœud Set suffit.

**Arbitrage 3 — Microsoft Graph API vs nœud Outlook natif**  
Le nœud "Create Event" natif de N8N est suffisant pour créer un événement solo. Mais il ne supporte pas le champ `Attendees` — impossible d'inviter plusieurs participants. Solution : appel direct à `https://graph.microsoft.com/v1.0/me/events` via HTTP Request. Plus verbeux mais 100% fonctionnel et documenté par Microsoft.

**Arbitrage 4 — Stock en dur vs stock Airtable**  
Stocker le stock de 17 directement dans le code est risqué si le parc évolue — une modification oblige à entrer dans N8N. Acceptable en V1 car l'admin est le seul à changer ce chiffre et le fait rarement. En V2, le stock sera dans un champ Airtable dédié — modifiable sans toucher au workflow.

---

## ⚠️ Difficultés Rencontrées & Leçons PM

**Défi 1 : Compter les lignes vs sommer les quantités** — Premier algo basé sur `conflits.length`. Une demande de 3 ordis comptait pour 1. Stock sous-estimé, sur-réservation possible. *Leçon : modéliser la donnée métier réelle, pas son proxy.*

**Défi 2 : Condition de validation incomplète** — `nb_dispo > 0` ne suffisait pas. 4 ordis dispo face à une demande de 5 passait en `true`. *Leçon : la condition doit comparer les deux variables — stock disponible ET quantité demandée.*

**Défi 3 : Limitation du nœud Outlook natif N8N** — Le nœud "Create Event" ne supporte pas les Attendees. Contournement via appel direct à l'API Microsoft Graph. *Leçon : toujours tester les capacités réelles d'un nœud avant de l'intégrer dans l'archi.*

**Défi 4 : Risque de double notification** — Les automatisations Airtable existantes devaient être désactivées avant d'activer N8N. *Leçon : cartographier tous les déclencheurs existants avant de brancher un nouveau système.*

**Key Takeaway :** La logique métier représente 20% du workflow — les 80% restants, c'est de la gestion des cas limites et des contraintes d'outils.

---

## 📈 Résultats & Métriques

| Métrique | Avant | Après |
|---|---|---|
| Temps de traitement par demande | ~10 min | ~5 secondes |
| Heures admin récupérées/an | — | ~17 heures (100 demandes × 10 min) |
| Risque de sur-réservation | Possible | Éliminé |
| Intervention admin (cas nominal) | Systématique | Zéro |
| Disponibilité traitement | Heures bureau | 24h/24 |

---

## ✅ Critères d'Acceptation (Pass/Fail)

| Critère | Condition | Statut |
|---------|-----------|--------|
| Validation standard | 3 ordis demandés, 10 disponibles → confirmation + invitation calendrier | PASS |
| Refus stock insuffisant | 5 ordis demandés, 4 disponibles → refus automatique | PASS |
| Calcul par quantités | 2 demandes de 3 ordis = 6 occupés (pas 2) | PASS |
| Zéro double notification | Automatisations Airtable désactivées → 1 seul mail reçu | PASS |
| Invitation multi-participants | Emprunteur + admin dans l'invitation | PASS |
| Simultanéité | 2 demandes simultanées → 1 validée, 1 refusée | PASS |
| Error Trigger | Panne N8N → mail admin automatique | À TESTER (V2 — P0) |
| Stock dynamique Airtable | Changement stock Airtable → calcul mis à jour sans toucher au code | À TESTER (V2 — P1) |

---

## 🗺 Roadmap V2

- **P0** — Error Trigger : mail admin si le workflow plante silencieusement *(prioritaire)*
- **P1** — Stock stocké dans Airtable (champ dédié) plutôt qu'en dur dans le code
- **P2** — Gestion des annulations : libération automatique du stock + suppression event Outlook
- **P3** — Tableau de bord Airtable : taux d'occupation du parc en temps réel

---

## 👨‍💼 Compétences PM Démontrées

- **Vision → Exécution :** Problème métier identifié → architecture → workflow en production. Logique de calcul modélisée avant le code.
- **Arbitrages documentés :** Automatisation 100% vs semi-manuelle, IA écartée, Graph API vs nœud natif — chaque décision argumentée.
- **Détection des risques systémiques :** Double notification, sur-réservation, limitation nœud natif — identifiés et résolus avant mise en production.
- **Impact business mesuré :** ~17 heures admin récupérées par an, risque de sur-réservation éliminé sur 100% des cas.
- **Outils :** Airtable, N8N Cloud, Microsoft Graph API, JavaScript.

---

## 🔒 Conformité & Sécurité

- Données traitées (nom, email, créneaux) — personnel interne CFA Médéric uniquement
- Aucune donnée transmise à un LLM externe
- Authentification Outlook via OAuth2 — aucune clé exposée dans le code
- Un seul système écrit dans Airtable à la fois — automatisations natives désactivées

---

*CFA Médéric — Usage interne. Yanisse KEMEL, Product Manager IA.*
