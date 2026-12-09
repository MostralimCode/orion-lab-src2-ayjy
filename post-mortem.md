# Rapport de Post-Mortem Blameless — Incident Orion

*Ce document suit la méthodologie d'analyse post-incident sans recherche de coupable (blameless). Il analyse les défaillances systémiques, les signaux de télémétrie et les processus de décision opérationnelle. Toutes les heures sont en UTC. Les preuves proviennent de `archive-preuves.tar.gz` (journal de session), de Prometheus et de PostgreSQL ; les captures sont dans `captures/`.*

---

## 1. Informations générales et Rôles

| Information | Valeur |
|---|---|
| **Groupe / Trinôme** | `ayjy` (dépôt `orion-lab-src2-ayjy`), groupe de quatre |
| **Code de session** | `6XCKYRY7T5` (mode GAMEDAY) |
| **Date et heure de l'incident** | 2026-12-03, début de la dégradation vers 15:39:45 UTC (premier rejet mesuré à 15:40:00) |
| **Durée totale de l'incident** | ~5 min d'impact utilisateur (15:39:45 → 15:44:50) ; ~12 min jusqu'au retour à l'état nominal des alertes (15:51) |
| **Incident Commander (IC)** | Yanis Betta |
| **Mitigator** | Yassine Belazzoug |
| **Investigator(s)** | Jibril Benhamma ; second Investigator : Assil Fehim |

---

## 2. Résumé exécutif

Le 3 décembre 2026 vers 15:39:45 UTC, le quota de jetons de l'équipe **dev** sur la gateway LLM d'Orion est passé de 100 000 à **1 200 jetons par fenêtre de 300 s**, soit 83 fois moins que les autres équipes. Cette limite était épuisée en quelques secondes : la gateway a rejeté en **HTTP 429** la majorité des générations de dev (jusqu'à 100 % sur une minute), et ces rejets sont remontés jusqu'aux utilisateurs de `/ask`. Les équipes support et rh n'ont pas été touchées. L'incident a été déclaré 1 min 17 s après le début, la cause prouvée par lecture de la table `team_quotas` et le service rétabli par ajustement du quota à 15:44:49, sans perte de requête au-delà.

- **Symptôme utilisateur** : réponses HTTP 429 (« quota dépassé ») sur `/ask` pour l'équipe Dev, alors que l'équipe consommait normalement.
- **SLO impacté** : aucun SLO existant ne l'a mesuré. Le SLI de disponibilité exclut par conception les 429 (burn rate resté à 0). La seule alerte déclenchée est `OrionQuotaEquipeRejetsTicket`.
- **Impact métier** : 88 générations de dev rejetées sur 232 (38 %) ; 39 réponses 429 sur 685 requêtes `/ask` (5,7 % du trafic total, entièrement concentrées sur l'équipe Dev) pendant ~5 min.

> **Rédacteur / Signature de la section** : Yanis Betta - Incident Commander

---

## 3. Chronologie des événements (Timeline)
*Cohérente avec `timeline.md` de l'archive `archive-preuves.tar.gz`.*

| Heure (UTC) | Acteur / Rôle | Événement / Action | Justification ou Preuve |
|---|---|---|---|
| `15:33:17` | IC | Ouverture de la session `6XCKYRY7T5` | Rôles : IC=Yanis, Mitigator=Yassine, Investigator=Jibril, 2nd Investigator=Assil |
| `15:33:32` | Investigator | Prédiction enregistrée | Comparaison périodique des signaux RED/USE à leurs valeurs nominales |
| `15:33:53` | Investigator | Relevé de référence (relevé local, hors console) | 100 % HTTP 200, retrieval 0,017 s, gateway simule p95 1,89 s, 0 rejet de quota |
| `~15:39:45` | Système | Déclenchement de la dégradation | Premier rejet `gateway_quota_rejections_total{team="dev"}` mesuré à 15:40:00 |
| `15:40:10` | Investigator | Écart détecté au relevé périodique (relevé local, hors console) | Apparition de 429 sur `/ask` et de 0,106 req/s de rejets de quota pour dev |
| `15:41:02` | IC | Déclaration formelle de l'incident | Rejets HTTP 429 (quota) pour l'équipe dev, visibles par les clients |
| `15:41:33` | Système | Alerte `OrionQuotaEquipeRejetsTicket` en firing | Rejets de quota pour l'équipe dev |
| `15:42:38` | Investigator | Observation 1 : dev rejetée sans surconsommation | `sum by (team, route, code) (rate(gateway_requests_total[2m])) > 0` |
| `15:44:31` | Investigator | Observation 2 : preuve décisive en base | `SELECT team, token_limit, tokens_used, window_seconds FROM team_quotas;` → dev = 1200 |
| `15:44:49` | Mitigator | Levier : ajustement du quota de jetons par équipe | Justifié par les observations 1 et 2 |
| `15:44:50` | Système | Dernier rejet de quota | Plus aucun 429 ensuite |
| `15:47:24` | Investigator | Observation 3 : rétablissement constaté | `token_limit` dev = 100000, 0 rejet sur 45 s, `/ask` 100 % HTTP 200 |
| `15:48:15` | IC | Déclaration de la cause racine | Requête SQL sur `team_quotas` |
| `15:51:13` | Système | `OrionQuotaEquipeRejetsTicket` redevenue inactive | Fenêtre glissante de l'alerte vidée |
| `15:51:47` | IC | Clôture de l'incident (bilan saisi dans la console) | Levier, SLI revenu au nominal, alerte inactive |
| `15:51:59` | IC | Export de l'archive | `orion-incident-export-20261203-155159Z.tar.gz` |

**Indicateurs** : MTTD ≈ 1 min 17 s (15:39:45 → 15:41:02) ; délai d'identification de la cause ≈ 4 min 46 s ; MTTR ≈ 5 min 05 s (15:39:45 → 15:44:50). Aucun indice consulté, un seul levier exécuté.

> **Rédacteur / Signature de la section** : Yanis Betta - Incident Commander

---

## 4. Signaux d'observabilité et démarche d'investigation

- **Méthode appliquée** : relevé de référence pris dès l'ouverture, puis comparaison automatique toutes les 2 min (script `snap.sh` + `diff.py`, seuil d'écart 50 %), sans attendre les alertes. **RED** sur les services orientés requêtes (Traefik, rag, gateway : débit, erreurs par code, durée p95) et **USE** sur les ressources (pool SQL, PostgreSQL, et le **quota de jetons** traité comme une ressource : utilisation = `tokens_used / token_limit`, saturation = rejets, erreurs = 429). Les variations récurrentes (file d'attente 0/1, dent de scie du worker, débit Ollama très faible) ont été identifiées comme du bruit grâce à la ligne de base.
- **Signaux explorés** :
  1. *Métriques (Prometheus)* : `sum by (code) (rate(traefik_service_requests_total{service="rag@file"}[1m]))` a montré l'apparition des 429 côté client ; `sum by (team, route, code) (rate(gateway_requests_total[2m]))` a isolé l'équipe dev et la route `/v1/chat/completions` (60 % de 429), les embeddings de dev restant à 100 % de 200, donc le worker, qui utilise la clé dev, n'était pas touché ; `sum by (team) (rate(gateway_tokens_total[2m] offset 10m))` a montré que dev consommait avant l'incident autant que support et rh (219 contre 203 et 191 jetons/s) : **pas de surconsommation**. La piste d'un traitement par lots (`/v1/batch/completions`) a été écartée (0 requête sur 20 min).
  2. *Journaux (Loki)* : la recherche des rejets dans les logs de la gateway (`{service="gateway", team="dev"} |~ "(?i)quota|429"`) n'a rien renvoyé : **la gateway ne journalise pas ses refus de quota**, ce qui constitue une lacune d'observabilité (voir §8).
  3. *Base de données (SQL)* : l'activité `pg_stat_user_tables_seq_scan{relname="team_quotas"}` relevée dans la ligne de base indiquait que les quotas sont lus en base à chaque requête ; la lecture de la table a fourni la preuve directe.
  4. *Latence (RED, Duration)* : `histogram_quantile(0.95, sum by (le, backend) (rate(gateway_request_duration_seconds_bucket[2m])))` a **baissé** pendant la panne (ollama 1,95 → 1,05-1,5 s ; simule 1,82 → ~1,7 s) : les requêtes de dev étant refusées avant le LLM, la charge des backends diminuait. Preuve qu'il s'agissait d'un refus et non d'une lenteur (`captures/06-latence-p95.png`).
  5. *Traces (Tempo)* : non nécessaires ici, la panne ne portant pas sur une latence mais sur une décision de la gateway, visible directement dans ses compteurs.

> **Rédacteur / Signature de la section** : Jibril Benhamma - Investigator

---

## 5. Actions de mitigation d'urgence et limites

- **Action de mitigation appliquée** : « Ajustement d'un paramètre de configuration → Quota de jetons par équipe » (15:44:49), précédée de deux observations documentées. Le mode dégradé et le délestage ont été écartés : ils n'auraient pas levé le rejet du quota et auraient dégradé les autres équipes.
- **Délai d'efficacité constaté** : immédiat. Dernier rejet à 15:44:50 (1 s après le levier) ; `token_limit` de dev relu à 100 000 à 15:45:31 ; 0 rejet sur 45 s et `/ask` à 100 % de HTTP 200 à 15:46:32 ; alerte retombée à 15:51:13 (vidage de sa fenêtre glissante).
- **Limites et effets de bord** :
  - le levier corrige la **valeur**, pas le **processus** qui l'a modifiée : rien n'empêche la même dérive de se reproduire tant que les quotas sont modifiables directement en base sans revue ni audit ;
  - rétablir 100 000 suppose que cette valeur est la bonne : en cas de vraie surconsommation de dev, relever le quota aurait reporté la charge sur le LLM partagé au détriment de support et rh. C'est la preuve d'absence de surconsommation (§4) qui a justifié ce levier ;
  - pendant ~5 min, les utilisateurs dev ont reçu des 429 sans message explicatif : aucune bascule automatique n'existait.

> **Rédacteur / Signature de la section** : Yassine Belazzoug - Mitigator

---

## 6. Cause racine prouvée par la télémétrie

- **Composant défaillant** : gateway LLM d'Orion, configuration des quotas par équipe (table `team_quotas` de PostgreSQL lue par la gateway).
- **Mécanisme de la panne** : le paramètre `token_limit` de l'équipe dev a été abaissé de 100 000 à 1 200 jetons par fenêtre de 300 s. Une génération consommant ~1 100 à 1 200 jetons (prompt augmenté inclus), la fenêtre était épuisée dès la première ou deuxième requête ; la gateway rejetait ensuite toutes les générations de dev en HTTP 429 jusqu'à l'ouverture de la fenêtre suivante. Les embeddings, peu coûteux, passaient encore, ce qui explique que le worker n'ait pas été affecté.
- **Requête de preuve irréfutable** :
  ````sql
  SELECT team, token_limit, tokens_used, window_seconds FROM team_quotas;
  ````
- **Résultat observé / Extrait** (15:43:57 UTC, observation 2 du journal) :
  ````text
    team   | token_limit | tokens_used | window_seconds |         window_start
  ---------+-------------+-------------+----------------+-------------------------------
   dev     |        1200 |        1700 |            300 | 2026-12-03 15:43:50.078299+00
   rh      |      100000 |       43452 |            300 | 2026-12-03 15:39:23.789638+00
   support |      100000 |       41439 |            300 | 2026-12-03 15:39:28.577764+00
  ````
  Corroboré par Prometheus : `sum by (team, route, code) (rate(gateway_requests_total[2m])) > 0` → dev `/v1/chat/completions` 429 = 0,12 req/s contre 0,08 en 200 à 15:40:42 ; support et rh sans aucun 429. Après le levier (15:45:31) : `token_limit` de dev = 100000.

> **Rédacteur / Signature de la section** : Assil Fehim - Second Investigator

---

## 7. Impact sur l'Error Budget

- **SLO de référence** : 99,5 % de requêtes `/ask` réussies sur 30 jours, hors rejets de quota (HTTP 429), mesuré à l'entrée Traefik.
- **Budget d'erreurs total sur 30 jours** : au débit observé (~0,6 req/s), ~1 555 000 requêtes par mois, soit un budget de 0,5 % ≈ **7 776 requêtes en échec**.
- **Budget d'erreurs consommé par l'incident** :
  - au sens strict du SLI : **0 %**, puisque les 429 en sont exclus (`job:traefik_errors:ratio_rate8m` resté à 0 sur toute la session) ;
  - en impact réel pour l'utilisateur : 39 réponses 429 sur `/ask`, soit 39 / 7 776 ≈ **0,5 % du budget mensuel** ; et 88 générations perdues pour l'équipe dev. Rapporté au trafic de dev seule (~1/3 du total), l'impact sur cette équipe est d'environ 1,5 % de son budget.
- **Conséquence pour le cycle de déploiement** : le budget global n'impose pas de gel des déploiements. En revanche, l'incident révèle un **angle mort du SLI** : exclure les 429 est légitime quand ils reflètent une surconsommation, mais pas quand ils résultent d'une limite mal configurée. Décision : priorité aux actions de détection du §8 (SLI par équipe, contrôle de dérive des quotas) avant toute nouvelle évolution de la gateway.

> **Rédacteur / Signature de la section** : Yassine Belazzoug - Mitigator

---

## 8. Plan d'actions correctives et préventives (Blameless)

| Action | Type (Prévention / Détection / Mitigation) | Priorité | Responsable proposé |
|---|---|---|---|
| Gérer `team_quotas` « as code » (migrations versionnées, modification par revue de code uniquement) et journaliser toute modification (trigger d'audit : qui, quand, ancienne et nouvelle valeur) | Prévention | P1 | Équipe Plateforme |
| Exposer `token_limit` par équipe en métrique et alerter quand une limite s'écarte de sa valeur de référence (contrôle « ce qui devrait être » contre « ce qui est ») | Détection | P1 | Équipe SRE |
| Ajouter un SLI par équipe incluant les 429 : ratio de rejets de quota sur les requêtes de chaque équipe, alerte si > 5 % sans hausse de consommation de l'équipe | Détection | P1 | Équipe SRE |
| Faire journaliser chaque refus de quota par la gateway en `WARN` (équipe, limite, consommation, fenêtre), avec `trace_id` en métadonnée structurée | Détection | P2 | Équipe Dev Orion |
| Renvoyer aux utilisateurs un 429 explicite (en-tête `Retry-After`, message indiquant le quota) | Mitigation | P2 | Équipe Dev Orion |
| Rédiger le runbook « 429 de quota » : vérifier la consommation par équipe (offset 10m), lire `team_quotas`, comparer à la référence, ajuster | Documentation | P3 | Équipe Support |

> **Rédacteur / Signature de la section** : Yanis Betta - Incident Commander

---

## 9. Transposition sur Kubernetes

````text
La gateway et rag tourneraient en Deployments du namespace orion ; un ServiceMonitor du Prometheus Operator découvrirait dynamiquement chaque pod de la gateway.
Les quotas seraient un ConfigMap (ou une CRD) versionné dans Git et appliqué par GitOps : une modification hors revue serait détectée comme dérive et annulée.
Une PrometheusRule déclarerait OrionQuotaEquipeRejetsTicket et le SLI de rejets par équipe ; les labels namespace et pod relieraient alertes, logs et traces.
Les probes liveness/readiness ne verraient rien (les pods restent sains) : la détection reposerait sur les métriques métier, d'où l'importance des règles ci-dessus.
La mitigation consisterait à revenir à la version Git du ConfigMap (rollback déclaratif), sans intervention manuelle en base ni redémarrage de pod.
````

- **Manifestes associés** : `as-code/k8s/service-monitor.yaml` (collecte des métriques de la gateway, source de `gateway_quota_rejections_total{team}`) et `as-code/k8s/prometheus-rule.yaml` (alertes `OrionQuotaEquipeRejetsTicket`, qui a détecté cet incident, et `OrionWorkerFraicheurIndexationTicket`).

> **Rédacteur / Signature de la section** : Assil Fehim - Second Investigator
