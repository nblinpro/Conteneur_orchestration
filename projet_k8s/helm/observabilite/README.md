# helm/observabilite/ : chart Helm de la surveillance et des logs

Chart « parapluie » qui installe en une commande la surveillance (Prometheus) et la pile de logs EFK
(Elasticsearch, Fluent Bit, Kibana). Il est séparé du chart de l'application : ce sont des outils du cluster,
installés dans leur propre namespace `observabilite`.

```
observabilite/
├── Chart.yaml              déclare 2 charts officiels comme dépendances : prometheus et fluent-bit
├── Chart.lock              versions exactes des dépendances (créé par helm dependency build)
├── values.yaml             TOUS les réglages et ressources : sections elasticsearch, kibana, prometheus, fluent-bit
├── templates/              nos propres modèles
│   ├── 01-elasticsearch.yml    Elasticsearch : disque (PVC) + Deployment + Service (port 9200)
│   └── 02-kibana.yml           Kibana : Deployment + Service (port 5601)
├── kibana-objects.ndjson   dashboard « Service jobs-api » + recherche « Erreurs des services », à importer dans Kibana
└── charts/                 charts officiels téléchargés (non versionné, recréé par helm dependency build)
```

| Composant | Rôle | Vient de |
|---|---|---|
| Prometheus | collecte et stocke les métriques (API server, kubelet, cAdvisor) | dépendance `prometheus` |
| kube-state-metrics | état du cluster (pods, deployments, HPA...) | dépendance `prometheus` |
| node-exporter | ressources du nœud (CPU, RAM, disque) | dépendance `prometheus` |
| Fluent Bit | lit les logs des conteneurs dotnetgigs et les envoie à Elasticsearch | dépendance `fluent-bit` |
| Elasticsearch | stocke les logs | `templates/01-elasticsearch.yml` |
| Kibana | recherche et dashboards sur les logs | `templates/02-kibana.yml` |

Installation (README principal, section 7, étape 5). Le namespace `observabilite` est créé à l'étape 1 par
`helm/00-namespace.yml`, comme ceux de l'application et de Traefik :

```bash
helm dependency build helm/observabilite
helm upgrade --install observabilite helm/observabilite -n observabilite
kubectl wait --for=condition=Ready pod --all -n observabilite --timeout=400s
```

## Chart.yaml

Mêmes champs que le chart dotnetgigs, plus `dependencies` : `prometheus` 29.47.2 (dépôt prometheus-community)
et `fluent-bit` 0.58.3 (dépôt fluent). Les versions sont fixées pour obtenir le même résultat sur tous les clusters.
`helm dependency build` les télécharge dans `charts/` et écrit `Chart.lock`.

## values.yaml

Ce qui est sous `elasticsearch:` et `kibana:` est lu par nos modèles ; ce qui est sous `prometheus:` et `fluent-bit:`
est transmis tel quel aux charts officiels.

| Section | Clés principales |
|---|---|
| `elasticsearch` | `image` 8.15.3, `storage: 5Gi` (disque des logs), `javaOpts: -Xms512m -Xmx512m` (mémoire Java), `resources` |
| `kibana` | `image` 8.15.3 (même version qu'Elasticsearch, obligatoire), `resources` |
| `prometheus` | `server.fullnameOverride: prometheus-server` (nom du Service), `retention: 2d`, disque de 2Gi, ressources du serveur, de son conteneur `configmapReload`, de kube-state-metrics et de node-exporter ; `alertmanager` et `pushgateway` désactivés (inutiles ici) |
| `fluent-bit` | `fullnameOverride`, `resources`, et la configuration ci-dessous |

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
