# helm/observabilite/ : chart Helm de la surveillance et des logs

Chart « parapluie » qui installe en une commande la surveillance (Prometheus, avec des tableaux de bord Grafana) et la pile de logs EFK
(Elasticsearch, Fluent Bit, Kibana). Il est séparé du chart de l'application : ce sont des outils du cluster,
installés dans leur propre namespace `observabilite`.

```
observabilite/
├── Chart.yaml              déclare 3 charts officiels comme dépendances : prometheus, grafana et fluent-bit
├── Chart.lock              versions exactes des dépendances (créé par helm dependency build)
├── values.yaml             TOUS les réglages et ressources : sections elasticsearch, kibana, prometheus, grafana, fluent-bit
├── templates/              nos propres modèles
│   ├── 01-elasticsearch.yml    Elasticsearch : disque (PVC) + Deployment + Service (port 9200)
│   ├── 02-kibana.yml           Kibana : Deployment + Service (port 5601)
│   ├── 03-grafana-dashboard.yml  ConfigMap qui contient notre dashboard Grafana
│   └── 04-ingress.yml          accès HTTPS par Traefik : Grafana, Prometheus, Kibana (+ mot de passe)
├── dashboards/
│   └── dotnetgigs.json     notre dashboard Grafana « dotnetgigs : application et cluster » (page d'accueil)
├── kibana-objects.ndjson   dashboard « Service jobs-api » + recherche « Erreurs des services », à importer dans Kibana
└── charts/                 charts officiels téléchargés (non versionné, recréé par helm dependency build)
```

| Composant | Rôle | Vient de |
|---|---|---|
| Prometheus | collecte et stocke les métriques (API server, kubelet, cAdvisor) | dépendance `prometheus` |
| kube-state-metrics | état du cluster (pods, deployments, HPA...) | dépendance `prometheus` |
| node-exporter | ressources du nœud (CPU, RAM, disque) | dépendance `prometheus` |
| Grafana | tableaux de bord graphiques des métriques de Prometheus (bonus) | dépendance `grafana` |
| Fluent Bit | lit les logs des conteneurs dotnetgigs et les envoie à Elasticsearch | dépendance `fluent-bit` |
| Elasticsearch | stocke les logs | `templates/01-elasticsearch.yml` |
| Kibana | recherche et dashboards sur les logs | `templates/02-kibana.yml` |

Installation (README principal, section 7, étape 5). Le namespace `observabilite` est créé à l'étape 1 par
`helm/00-namespace.yml`, comme ceux de l'application et de Traefik. Les Secrets `observabilite-tls` (certificat)
et `observabilite-auth` (mot de passe) sont créés à l'étape 3, avant le chart :

```bash
helm dependency build helm/observabilite
helm upgrade --install observabilite helm/observabilite -n observabilite
kubectl wait --for=condition=Ready pod --all -n observabilite --timeout=400s
```

## Chart.yaml

Mêmes champs que le chart dotnetgigs, plus `dependencies` : `prometheus` 29.47.2 (dépôt prometheus-community),
`fluent-bit` 0.58.3 (dépôt fluent) et `grafana` 10.5.15 (dépôt grafana, Grafana 12.3.1). Les versions sont fixées pour obtenir le même résultat sur tous les clusters.
`helm dependency build` les télécharge dans `charts/` et écrit `Chart.lock`.

## values.yaml

Ce qui est sous `elasticsearch:` et `kibana:` est lu par nos modèles ; ce qui est sous `prometheus:`, `grafana:` et `fluent-bit:`
est transmis tel quel aux charts officiels.

| Section | Clés principales |
|---|---|
| `ingress` | `domain: dotnetgigs.local` (les outils sont ses sous-domaines `grafana.`, `prometheus.`, `kibana.`), `tlsSecret: observabilite-tls`, `authSecret: observabilite-auth` |
| `elasticsearch` | `image` 8.15.3, `storage: 5Gi` (disque des logs), `javaOpts: -Xms512m -Xmx512m` (mémoire Java), `resources` |
| `kibana` | `image` 8.15.3 (même version qu'Elasticsearch, obligatoire), `resources` |
| `prometheus` | `server.fullnameOverride: prometheus-server` (nom du Service), `retention: 2d`, disque de 2Gi, ressources du serveur, de son conteneur `configmapReload`, de kube-state-metrics et de node-exporter ; `alertmanager` et `pushgateway` désactivés (inutiles ici) |
| `grafana` | `fullnameOverride: grafana`, `resources`, `persistence` désactivée ; `datasources` : Prometheus (`http://prometheus-server`) branché automatiquement ; `datasources.uid: prometheus` (identifiant fixe utilisé par notre dashboard) ; un seul dashboard, le nôtre : fournisseur `dotnetgigs`, monté depuis la ConfigMap (`dashboardsConfigMaps`), page d'accueil via `grafana.ini` ; pas de mot de passe dans le fichier (généré par le chart dans le Secret `grafana`) ; `grafana.ini server.root_url` : son adresse HTTPS |
| `fluent-bit` | `fullnameOverride`, `resources`, `testFramework` désactivé, et la configuration ci-dessous |

### Le chemin d'un log dans Fluent Bit (`fluent-bit.config`)

Fluent Bit tourne en DaemonSet (un pod par nœud) et lit les fichiers de logs du nœud.

| Bloc | Rôle |
|---|---|
| `inputs` : `tail` | lit `/var/log/containers/*_dotnetgigs_*.log` (seulement les conteneurs de l'application) ; `multiline.parser docker, cri` décode le format des fichiers de containerd ; `Tag kube.*` |
| `filters` 1 : `multiline` | recolle les lignes d'un même message .NET avec la règle `dotnet` (voir `customParsers`) |
| `filters` 2 : `lua` | appelle `clean_log` du script `dotnet.lua` |
| `filters` 3 : `kubernetes` | ajoute le nom du pod, le namespace et les labels (`kubernetes.labels.app`...) |
| `customParsers` : règle `dotnet` | une ligne qui commence par un niveau .NET (`info:`, `warn:`, `fail:`..., éventuellement entouré de codes couleur) ouvre un nouveau message ; toute autre ligne (pile d'appels, `--- End of stack trace ---`) est rattachée au message en cours. Une erreur entière reste ainsi une seule entrée. Les logs non .NET (SQL Server, Redis, RabbitMQ) passent tels quels. |
| `outputs` : `es` | envoie au Service `elasticsearch:9200`, un index par jour (`dotnetgigs-AAAA.MM.JJ`) ; `Retry_Limit no_limits` : réessaie tant qu'Elasticsearch n'est pas prêt, aucun log perdu au démarrage |
| `luaScripts` : `dotnet.lua` | enlève les codes couleur ANSI et crée le champ `level` à partir du préfixe : `info` -> INFO, `warn` -> WARNING, `fail` -> ERROR, `crit` -> CRITICAL |

## templates/

| Fichier | Points importants |
|---|---|
| `01-elasticsearch.yml` | PVC `elasticsearch-pvc` ; Deployment `replicas: 1`, `strategy: Recreate` ; initContainer `fix-permissions` (busybox, `chown 1000:1000` : donne le disque à l'utilisateur d'Elasticsearch) ; `discovery.type: single-node`, `xpack.security.enabled: false` (pas de mot de passe, accessible seulement dans le cluster) ; readiness HTTP sur `/_cluster/health` (le port s'ouvre avant la fin du démarrage) ; Service port 9200 |
| `03-grafana-dashboard.yml` | ConfigMap `grafana-dashboard-dotnetgigs` : `.Files.Get` y recopie `dashboards/dotnetgigs.json`. Grafana la monte grâce à `grafana.dashboardsConfigMaps` |
| `04-ingress.yml` | Middleware Traefik `auth-outils` (`basicAuth` lisant le Secret `observabilite-auth`, `removeHeader: true` pour ne pas transmettre le mot de passe) ; Ingress `outils-avec-mot-de-passe` : `prometheus.` -> `prometheus-server:80` et `kibana.` -> `kibana:5601`, avec l'annotation `router.middlewares: observabilite-auth-outils@kubernetescrd` ; Ingress `grafana` : `grafana.` -> `grafana:80`, sans basic auth (Grafana a sa page de connexion et refuserait l'en-tête). Les deux : entrée `websecure` seulement, `tls` avec `observabilite-tls` |
| `02-kibana.yml` | `ELASTICSEARCH_HOSTS=http://elasticsearch:9200` ; readiness HTTP sur `/api/status` (sinon Kibana est déclaré prêt trop tôt et l'import échoue en 415) ; liveness après 120 s (démarrage lent) ; Service port 5601 |

## kibana-objects.ndjson

Un objet JSON par ligne, importé avec l'API `_import` de Kibana (README principal, section 7, étape 5) :

| Objet | Contenu |
|---|---|
| index-pattern « Logs dotnetgigs » | regroupe les index `dotnetgigs-*`, champ de date `@timestamp` |
| recherche « Logs jobs-api » | `kubernetes.labels.app : "jobs-api"`, colonnes level / pod / log |
| recherche « Erreurs des services (level ERROR) » | `level : "ERROR"`, colonnes app / level / log |
| visualisation « jobs-api : logs dans le temps par niveau » | histogramme du nombre de logs par minute, une couleur par niveau |
| dashboard « Service jobs-api » | le graphique + le tableau des logs de jobs-api |

Dans Kibana : Analytics -> Dashboards -> « Service jobs-api », ou Analytics -> Discover -> Open -> « Erreurs des services ».

## Accès aux outils

Avec le port-forward de Traefik ouvert (README principal, section 8) et les noms dans le fichier hosts du PC :

| Outil | Adresse | Connexion |
|---|---|---|
| Grafana | `https://grafana.dotnetgigs.local` | `admin` + mot de passe du Secret `grafana` (commande ci-dessous) |
| Prometheus | `https://prometheus.dotnetgigs.local` | `admin` + mot de passe du Secret `observabilite-auth` |
| Kibana | `https://kibana.dotnetgigs.local` | idem |

```bash
kubectl get secret -n observabilite grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

Vérifier les Ingress : `kubectl get ingress,middleware -n observabilite`.

## Notre dashboard Grafana (`dashboards/dotnetgigs.json`)

Page d'accueil de Grafana, rafraîchie toutes les 10 secondes, toutes les requêtes portent sur Prometheus :

| Panneau | Requête PromQL (résumé) | Ce qu'il montre |
|---|---|---|
| Services arrêtés ou incomplets | Deployments avec 0 pod disponible, ou moins que demandé | passe à 1 quand SQL Server est arrêté (`--replicas=0`) |
| Pods prêts | `kube_pod_status_ready{namespace="dotnetgigs",condition="true"}` | 11 attendus (sondes readiness) |
| Pods web (HPA) | `kube_horizontalpodautoscaler_status_current_replicas` | 2, ou 3 sous charge |
| Requêtes HTTP / s | `rate(traefik_service_requests_total[5m])` | trafic du site, mesuré par Traefik |
| Erreurs HTTP 5xx | requêtes en `code=~"5.."` / toutes les requêtes, en % | erreurs serveur (ex. SQL arrêté) |
| Temps de réponse p95 | `histogram_quantile(0.95, ...traefik_service_request_duration_seconds_bucket...)` | 95 % des requêtes répondent en moins de ce temps |
| État de chaque service | `kube_deployment_status_replicas_available`, une tuile par Deployment | vert, ou rouge « ARRÊTÉ » |
| Redémarrages (1 h) | `increase(kube_pod_container_status_restarts_total[1h])` | redémarrages automatiques |
| Cibles Prometheus en panne | `count(up == 0)` | 0 = tout est UP |
| Disponibilité des services dans le temps | disponibles `>= bool 1` (frise) | la coupure de SQL Server pendant la démo |
| Requêtes / s par code, temps de réponse | métriques de Traefik (`traefik_service_*`) | 2xx / 4xx / 5xx ; p50, p95, p99 |
| Réplicas de web : HPA | actuels, souhaités, min, max | la démo de charge |
| CPU moyen par pod web et cible | CPU des pods web / nombre de pods prêts, comparé à `kube_horizontalpodautoscaler_spec_target_metric` (50m) | pourquoi l'HPA ajoute un pod |
| CPU / Mémoire par application | cAdvisor (`container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`) regroupé par application | consommation réelle |
| Mémoire utilisée / limite | working set / `kube_pod_container_resource_limits` | proximité de la limite (OOMKilled à 100 %) |
| Redémarrages par pod | `increase(...restarts_total[10m])` | quels pods redémarrent |
| CPU et mémoire du nœud, pods par namespace, API server | node-exporter, kube-state-metrics, `apiserver_request_total` | vue du cluster et du plan de contrôle |

Annotations (traits verticaux sur les graphiques) : redémarrages de pods (orange) et changements de réplicas (bleu).

Les métriques de Traefik sont déjà collectées : le chart Traefik pose les annotations `prometheus.io/scrape`
sur son pod (port 9100), et Prometheus les lit (job `kubernetes-pods`). Prometheus interroge ses cibles toutes
les minutes, d'où des fenêtres de 2 à 5 minutes dans les `rate(...)`.

Modifier le dashboard : le changer dans Grafana, puis Partager -> Exporter -> JSON, remplacer `dashboards/dotnetgigs.json`
et relancer `helm upgrade` (les modifications faites seulement dans Grafana sont perdues au redémarrage du pod).
