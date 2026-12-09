# Captures de l'incident du game day (session 6XCKYRY7T5, 2026-12-03)

Période : 15:30 → 16:00 UTC (16:30 → 17:00 heure de Paris). Incident : 15:39:45 → 15:44:50 UTC.

| Fichier | Requête | Ce qu'elle montre |
|---|---|---|
| `01-429-par-equipe.png` | `sum by (team, code) (rate(gateway_requests_total{route="/v1/chat/completions"}[1m])) > 0` | 429 de dev jusqu'à 0,3 req/s, ses 200 tombent à 0 ; rh et support stables |
| `02-rejets-quota.png` | `sum by (team) (rate(gateway_quota_rejections_total[1m])) > 0` | seule l'équipe dev est rejetée |
| `03-ask-codes-clients.png` | `sum by (code) (rate(traefik_service_requests_total{service="rag@file"}[1m])) > 0` | ~0,14 req/s de 429 vus par les utilisateurs de /ask |
| `04-alerte-quota.png` | `ALERTS{alertname="OrionQuotaEquipeRejetsTicket"}` | pending ~15:40:30, firing ~15:41:30 → ~15:49 |
| `05-jetons-par-equipe.png` | `sum by (team) (rate(gateway_tokens_total[2m]))` | même consommation des 3 équipes avant 15:40 ; dev chute à ~20 jetons/s, puis revient après le levier |
| `06-latence-p95.png` | `histogram_quantile(0.95, sum by (le, backend) (rate(gateway_request_duration_seconds_bucket[2m])))` | la latence baisse : les requêtes sont refusées avant le LLM (refus, pas lenteur) |
