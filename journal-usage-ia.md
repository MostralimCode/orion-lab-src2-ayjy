# Journal d'Usage des Assistants IA — Livrable Projet (1 Page)

*Déclaration des assistants utilisés pendant les labs et le game day, et analyse critique de leurs apports et de leurs erreurs.*

## 1. Assistants utilisés et périmètre d'usage

| Outil / Modèle | Interface | Périmètre | Rôle confié |
|---|---|---|---|
| Claude (Anthropic) | Navigateur web (claude.ai), mode chat | Labs 1a à 4b, Game Day, rédaction | Explication des concepts, propositions de requêtes PromQL/LogQL/SQL, scripts de modification de fichiers, aide au diagnostic pendant l'incident, structuration du post-mortem |
| Orion RCA (`qwen3:1.7b`) | CLI local (`make rca`) | Lab 4b uniquement | Hypothèses de cause racine sur l'incident `XQXFBSMZHD` |

Aucun agent d'IA n'a été exécuté dans le terminal ou l'IDE pendant le game day : l'assistant a été utilisé exclusivement en chat dans le navigateur, et chaque commande a été tapée et exécutée par un membre du groupe.

## 2. Tableau de bord des interactions et détection d'erreurs

| Contexte / Question posée | Apport réel de l'assistant | Erreur, hallucination ou limite constatée | Méthode de vérification humaine |
|---|---|---|---|
| Lab 1b : `[KO] alerte_burn_rate_declenchement` | Lecture correcte du `[KO]` (référence à 0 : aucune erreur injectée) | Première hypothèse fausse (conteneurs non recréés après `make maj`), réfutée par `git diff` | `docker stats` : flagd à 336 % de CPU, injection inopérante ; redémarrage de flagd, puis CP1 validé |
| Lab 1b : suppression des marqueurs TODO | Script de nettoyage sûr | Annonce de 3 lignes à supprimer, 4 en réalité | Compteur affiché par le script et `promtool check rules` |
| Lab 3 : affichage d'une trace Tempo | Script d'extraction des spans et attributs | Erreur de syntaxe (f-string incompatible avec la version de Python) | Exécution, puis correction et relance |
| Lab 2a : audit de l'artefact Alloy | Analyse juste des deux regex (guillemets capturés, format de clé erroné) | Aucune, mais conclusion à confirmer | 5 contrôles Loki : 0 clé, 0 e-mail en clair, 0 ligne non décodée, recherche par `trace_id` |
| Game Day : rejets 429 de dev | Méthode (ligne de base, comparaison), questions discriminantes | Pistes envisagées puis écartées : traitement par lots, recherche des 429 par le champ `status_code` absent des logs | Compteurs Prometheus (0 requête batch) et lecture SQL de `team_quotas` |

## 3. Analyse critique de l'outil de diagnostic local (`make rca`)

`make rca` n'a pas été lancé pendant le game day : l'incident (429 de quota) a été diagnostiqué par les métriques et le SQL en moins de 5 minutes. L'analyse porte sur le lab 4b (dégradation réseau rag → PostgreSQL).

- **Hypothèses générées (prompt d'origine)** : H1 `postgres-link`, « durée requêtes gateway s'allonge », Q6, high ; H2 `postgres-link`, « temps actif SQL s'allonge », Q3, medium.
- **Pertinence et exactitude** : bon composant, mais causes recopiées des descriptions du catalogue et preuves contredites par les mesures (gateway stable à 1,90 s, SQL stable à 0,7 ms) : verdict `fausse` pour les deux.
- **Après ajustement du prompt** (description de `postgres-link` : « temps côté client dans le stage retrieval, à comparer au temps SQL côté serveur ») : H1 `postgres-link`, appel lent alors que le serveur reste rapide, Q8 (5 traces `/ask` de 3,7 à 4,4 s) : `juste` ; H2 `gateway` : `fausse` (composant innocent, recopie de la règle d'attribution). Résultat stable sur deux exécutions pour H1, formulation variable.
- **Ressources et temps de réponse** : 70,5 s en mode `pre_aggregated` (1 179 jetons en entrée, 79 en sortie) ; bail de suspension visible par `max_over_time(gateway_real_routing_paused[1m]) = 1`.

## 4. Bilan réflexif : forces et limites de l'IA en exploitation SRE

````text
L'assistant conversationnel a nettement accéléré la syntaxe (PromQL, LogQL, YAML, Alloy) et la production de scripts sûrs (sauvegarde, remplacement exact, refus d'écrire si le bloc est introuvable).
Ses limites apparaissent dès qu'il raisonne sans données : ses premières hypothèses (flagd, conteneurs, traitement par lots) étaient plausibles mais fausses, et seules les mesures les ont tranchées.
Le modèle local qwen3:1.7b désigne souvent le bon composant mais recopie le vocabulaire de son prompt : une cause « vraisemblable » n'est pas une cause prouvée.
La règle retenue par le groupe : toute proposition d'une IA est une hypothèse, validée uniquement par une requête de télémétrie horodatée et comparée à une valeur de référence.
Au game day, c'est cette discipline (ligne de base, observation avant levier, preuve SQL) qui a permis un rétablissement en 5 minutes.
```
