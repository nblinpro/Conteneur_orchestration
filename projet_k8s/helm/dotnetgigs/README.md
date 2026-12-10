# helm/dotnetgigs/ : chart Helm de l'application

Crée toute l'application dotnetgigs en une commande (pods, Deployments, Services, Ingress...),
sans le contrôleur d'ingress, comme l'exige le sujet.

```
dotnetgigs/
├── Chart.yaml        nom et version du chart
├── values.yaml       valeurs modifiables : image, domaine, nombre de pods des API,
│                     mot de passe SQL (vide : vient de ../secrets.enc.yaml), ressources de chaque application
└── templates/        un fichier numéroté par élément (même découpage que le TP k8s/wordpress)
    ├── 01-secret.yml             Secret : mot de passe SQL et chaînes de connexion des API
    ├── 02-storage.yml            PersistentVolumeClaim : disque persistant de SQL Server (2Gi)
    ├── 03-sql-data.yml           SQL Server        : Deployment + Service (port 1433)
    ├── 04-user-data.yml          Redis             : Deployment + Service (port 6379)
    ├── 05-rabbitmq.yml           RabbitMQ          : Deployment + Service (port 5672)
    ├── 06-jobs-api.yml           API offres        : Deployment + Service (port 80), ServiceAccount dédié
    ├── 07-applicants-api.yml     API candidats     : Deployment + Service (port 80)
    ├── 08-identity-api.yml       API identité      : Deployment + Service (port 80)
    ├── 09-web.yml                site web          : Deployment + Service (port 80)
    ├── 10-hpa.yml                HorizontalPodAutoscaler : web de 2 à 3 pods selon le CPU
    ├── 11-networkpolicies.yml    NetworkPolicies : seules les API joignent SQL, seul web joint identity-api
    ├── 12-ingress.yml            Ingress HTTPS : dotnetgigs.local -> Service web (contrôleur Traefik)
    └── 13-rbac.yml               ServiceAccount + Role + RoleBinding : jobs-api ne peut que lire les ConfigMaps
```

Installation (README principal, section 7, étape 4), après les namespaces et les Secrets des étapes 1 à 3 :

```bash
sops exec-file helm/secrets.enc.yaml 'helm upgrade --install dotnetgigs helm/dotnetgigs -n dotnetgigs -f {}'
```

## Chart.yaml

`apiVersion: v2` (format Helm 3), `name: dotnetgigs`, `type: application`, `version: 1.0.0` (version du chart,
à augmenter quand on modifie les modèles), `appVersion: "1.0"` (version de l'application, pour information).

## values.yaml

| Clé | Valeur | Lue par | Rôle |
|---|---|---|---|
| `image` | `nicoter04/dotnetgigs_bd` | 03, 06, 07, 08, 09 | dépôt Docker Hub privé ; chaque modèle ajoute son tag (`:web`, `:jobs-api`...) |
| `host` | `dotnetgigs.local` | 12 | domaine du site (doit correspondre au certificat et au fichier hosts du PC) |
| `apiReplicas` | `2` | 06, 07, 08 | nombre de pods par API : si un pod tombe, l'autre répond |
| `sqlPassword` | `""` | 01 | volontairement vide : la vraie valeur vient de `../secrets.enc.yaml` (SOPS) |
| `resources.<app>` | 7 blocs | 03 à 09 | `requests` (réservé, sert à choisir le nœud) et `limits` (maximum) en CPU, mémoire et disque temporaire |

Les ressources de web, des 3 API et les requests de user-data sont celles du sujet ; celles de sql-data (2 Go minimum
pour SQL Server) et de rabbitmq sont choisies par nous. Unités : `1` = un cœur, `500m` = un demi-cœur,
`4m` = 4 millièmes de cœur ; `Mi`/`Gi` = mébioctets/gibioctets. Au-delà de sa limite mémoire, un pod est tué puis redémarré ;
au-delà de sa limite CPU, il est bridé.

Changer une valeur sans modifier le fichier : `--set host=monsite.local` ajouté à la commande d'installation.

## templates/

Helm remplace les `{{ .Values.xxx }}` par les valeurs, puis crée les objets dans le cluster. Syntaxe utilisée :
`{{ .Release.Namespace }}` (namespace donné avec `-n`), `toYaml ... | nindent 10` (recopie un bloc de `values.yaml`
décalé de 10 espaces), `required "message"` (arrête l'installation si la valeur manque).

### Ce que tous les Deployments ont en commun (03 à 09)

| Élément | Rôle |
|---|---|
| `labels: app: <nom>` (+ `tier`) | étiquette qui relie le Deployment, ses pods et son Service ; `tier` = couche (`frontend`, `backend`, `data`, `messaging`) |
| `selector.matchLabels` | le Deployment gère les pods qui portent ce label, et en recrée un si un pod tombe (redémarrage automatique) |
| `imagePullSecrets: dockerhub-secret` | identifiants pour télécharger une image du dépôt privé (pas pour Redis et RabbitMQ, images publiques) |
| `env` | variables d'environnement reprises du `docker-compose.yml` ; les `__` remplacent les niveaux de `appsettings.json` (.NET) |
| `resources` | recopie le bloc de `values.yaml` |
| `readinessProbe` | test TCP du port : tant qu'il échoue, le pod ne reçoit pas de trafic |
| `livenessProbe` | même test : s'il échoue plusieurs fois, le conteneur est redémarré (délai initial pour laisser l'appli démarrer) |
| Service (après `---`) | type ClusterIP par défaut : adresse joignable seulement dans le cluster, sous le nom du Service (`http://jobs-api`) |

Les affinités sont en mode `preferredDuringSchedulingIgnoredDuringExecution` : Kubernetes essaie de placer le pod
sur le même nœud (`topologyKey: kubernetes.io/hostname`) que les pods visés, sans l'empêcher de démarrer si c'est impossible.

### Fichier par fichier

| Fichier | Points importants |
|---|---|
| `01-secret.yml` | `$password := required ...` : refuse d'installer sans mot de passe. `stringData` : `SA_PASSWORD`, `JOBS_CONNECTION` et `APPLICANTS_CONNECTION` (`Server=sql-data;User=sa;Password=...;Database=...`). Les Deployments les lisent avec `secretKeyRef`, le mot de passe n'y apparaît jamais. |
| `02-storage.yml` | PVC `sql-data-pvc` : 2Gi, `ReadWriteOnce` (un seul nœud à la fois). minikube crée le disque automatiquement (StorageClass `standard`). |
| `03-sql-data.yml` | `replicas: 1` et `strategy: Recreate` : l'ancien pod est arrêté avant le nouveau (jamais 2 SQL Server sur le même disque). `ACCEPT_EULA=Y`, `SA_PASSWORD` depuis le Secret. Disque monté sur `/var/opt/mssql`. Sondes sur 1433 (liveness après 60 s, SQL Server démarre lentement). |
| `04-user-data.yml` | Redis (`redis:7-alpine`), port 6379. Nommé `user-data` car le point de `user.data` est interdit dans un nom Kubernetes. |
| `05-rabbitmq.yml` | RabbitMQ (`rabbitmq:3-management`), port 5672. Liveness après 60 s : sans ce délai, il serait redémarré en boucle pendant son démarrage. |
| `06-jobs-api.yml` | `serviceAccountName: jobs-api-sa` (RBAC). Affinité vers `sql-data` (poids 100). `ConnectionString` depuis le Secret, `HostRabbitmq=rabbitmq`. `replicas: {{ .Values.apiReplicas }}`. |
| `07-applicants-api.yml` | Comme jobs-api, avec `APPLICANTS_CONNECTION` et sans ServiceAccount dédié. |
| `08-identity-api.yml` | Affinité vers `user-data`. `RedisHost=user-data:6379`. Pas de base SQL. |
| `09-web.yml` | Pas de `replicas` : c'est l'HPA qui fixe le nombre de pods (sinon chaque `helm upgrade` l'écraserait). Affinité vers jobs-api et applicants-api (poids 50 chacun). `ApiSettings__JobsApiUrl=http://jobs-api`, `ApiSettings__IdentityApiUrl=http://identity-api`. |
| `10-hpa.yml` | `scaleTargetRef` : le Deployment web. `minReplicas: 2`, `maxReplicas: 3`. Métrique CPU en `AverageValue: 50m` : la request de web n'est que de 4m, un seuil en pourcentage serait atteint tout de suite. |
| `11-networkpolicies.yml` | `sql-data-from-api` : seuls les pods `jobs-api` et `applicants-api` entrent sur le port 1433. `identity-api-from-web` : seul `web` entre sur le port 80. Dès qu'une NetworkPolicy vise un pod, tout le reste du trafic entrant est refusé. |
| `12-ingress.yml` | `ingressClassName: traefik` ; annotation `router.entrypoints: websecure` (HTTPS uniquement) ; `tls.secretName: dotnetgigs-tls` (certificat de l'étape 3) ; `host: dotnetgigs.local`, chemin `/` -> Service `web:80`. |
| `13-rbac.yml` | ServiceAccount `jobs-api-sa` (identité du pod) ; Role `jobs-api-role` : `get` et `list` sur les `configmaps`, rien d'autre ; RoleBinding qui donne ce Role à ce compte. |

Voir ce que Helm génère, sans rien installer :

```bash
helm template dotnetgigs helm/dotnetgigs -n dotnetgigs --set sqlPassword=test
```

Il n'y a pas de README dans `templates/` : Helm traite chaque fichier de ce dossier comme un manifeste Kubernetes.
