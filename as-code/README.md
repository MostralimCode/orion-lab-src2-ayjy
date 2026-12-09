# Observabilité « As Code » — Orion (groupe ayjy)

## 1. Contenu

```text
as-code/
├── README.md
├── rules/recording-rules.yml   # SLI : ratios d'erreurs 5xx hors 429 (8m, 40s), débit, latences p95, qualité
├── rules/alerting-rules.yml    # Burn rate multi-fenêtres, latence, qualité, quota par équipe, fraîcheur worker, prédiction orion_audit
├── tests/test_rules.yml        # 5 scénarios promtool : nominal, panne 5xx, 429 exclus, worker nominal, worker figé
├── dashboards/                 # orion-gateway-red.json, orion-slo-latency-quality.json
├── alloy/config.alloy          # Pipeline de logs : labels bornés, métadonnées structurées, masquage RGPD
└── k8s/                        # ServiceMonitor (gateway) et PrometheusRule (quota, fraîcheur) commentés
```

Les règles sont celles chargées en production de lab (`config/prometheus/rules.yml`), validées par les checkpoints CP1 à CP4.

## 2. Validation

```bash
IMG=$(docker inspect -f '{{.Config.Image}}' orion-prometheus-1)
docker run --rm --entrypoint promtool -v "$PWD/as-code:/w" -w /w "$IMG" check rules rules/recording-rules.yml rules/alerting-rules.yml
docker run --rm --entrypoint promtool -v "$PWD/as-code:/w" -w /w "$IMG" test rules tests/test_rules.yml
```
Résultat : `SUCCESS: 6 rules found`, `SUCCESS: 7 rules found`, tests `SUCCESS`.

## 3. Justifications d'ingénierie

### Arbitrage 1 : Objectif de SLO recommandé pour Nordel
- **Objectif cible** : 99,5 % de requêtes `/ask` réussies (hors 5xx), sur 30 jours glissants, mesuré à l'entrée Traefik.
- **Justification** : Orion est un outil interne utilisé en heures ouvrées par trois équipes ; 99,5 % laisse ~3 h 36 d'indisponibilité équivalente par mois, ce qui protège l'usage sans imposer une astreinte 24/7 disproportionnée. Les 429 sont exclus car ils traduisent normalement une surconsommation volontairement bornée. **Le game day a montré la limite de ce choix** : un quota mal configuré produit des 429 invisibles pour ce SLI. D'où l'alerte complémentaire `OrionQuotaEquipeRejetsTicket` et la proposition d'un SLI de rejets par équipe.
- **Fenêtres d'alerte** : facteur 14,4 sur budget 0,005, soit un seuil de 7,2 %. Les fenêtres 8 min / 40 s du cours permettent de voir l'alerte sonner et s'éteindre en séance ; en production, le Google SRE Workbook recommande 1 h / 5 min (page, 14,4) et 6 h / 30 min (page, 6), complétées par 3 j / 6 h (ticket, 1). La fenêtre longue évite d'alerter sur un pic, la courte permet à l'alerte de s'éteindre vite après la réparation ; `keep_firing_for: 2m` évite le clignotement et l'absence de `for:` ne retarde pas le déclenchement. Garde de volume : au moins 10 requêtes hors 429 sur 40 s.
- **Fraîcheur du worker** : âge du dernier succès nominal en dent de scie de période ~70 s (sommet mesuré 74,4 s). Seuil 150 s (≈ 2 × sommet) et `for: 30s` : jamais atteint en marche normale, déclenchement en ~3 min en cas de blocage (lab 2b).

### Arbitrage 2 : Cardinalité des labels et flux Loki (budget 1 000 flux)
- **Labels indexés retenus** : `service` (4 valeurs), `level` (~3), `team` (support, rh, dev, vide : 4).
- **Champs relégués en structured metadata** : `trace_id`, `span_id` (une valeur par requête) et `version` (change à chaque déploiement, ne sert pas à choisir un flux). Tous les autres champs restent dans la ligne JSON, interrogeables par `| json`.
- **Respect du budget** : borne théorique 4 × 3 × 4 = 48 flux, très inférieure à 1 000 ; mesure réelle 7 à 15 flux (`/loki/api/v1/series`), validée par le contrôle `loki_budget_flux` du CP2. Mettre `trace_id` en label ouvrirait un flux par requête et saturerait le budget en quelques minutes (HTTP 429 de Loki, plus aucune ligne ingérée).

### Arbitrage 3 : Politique de masquage et confidentialité (RGPD / RH)
- **Motifs masqués à la source dans Alloy**, sur la ligne brute avant `stage.json` :
  - clés d'API : `(sk-nordel-[a-z]+-[A-Za-z0-9]+)` → `[REDACTED_API_KEY]` ;
  - adresses e-mail : `([a-zA-Z0-9_.+-]+@nordel\\.example)` → `[REDACTED_EMAIL]`.
- **Seul le groupe capturant est remplacé**, jamais les guillemets JSON : la ligne reste un JSON valide (0 ligne non décodée), contrairement à l'artefact généré par un assistant, qui capturait les guillemets et ne reconnaissait pas le format réel des clés.
- **Aucun champ sensible** (`api_key`, `user_email`) n'est extrait en label ni en métadonnée. Expressions RE2 simples, sans retour arrière coûteux (leçon de l'incident Cloudflare 2019). Rétention Loki de 24 h (`config/loki/loki.yaml`).
- **Vérification** : 0 occurrence de `sk-nordel` et de `@nordel.example` dans Loki après déploiement, 33 lignes contenant `[REDACTED_` (lab 2a), contrôle `loki_masquage_donnees_sensibles` du CP2 validé.
