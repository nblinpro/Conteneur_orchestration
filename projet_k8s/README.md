# Projet Kubernetes : dotnetgigs

Groupe : Nicolas Blin, Nolan DERUELLE (voir [AUTHORS.TXT](AUTHORS.TXT)). Sujet : [projet.md](projet.md).

Déploiement sur Kubernetes (minikube) de l'application **dotnetgigs** fournie par l'enseignant :
un site web, 3 API REST, une base SQL Server, un Redis et un RabbitMQ.
L'application est installée avec un chart Helm, exposée en HTTPS par un Ingress (contrôleur Traefik),
surveillée par Prometheus (avec des tableaux de bord Grafana), et ses logs sont centralisés dans une pile EFK (Elasticsearch, Fluent Bit, Kibana).

![Architecture](docs/architecture.png)

## Sommaire

1. [Contenu du dossier](#1-contenu-du-dossier)
2. [Les applications](#2-les-applications)
3. [Où est traitée chaque partie du sujet](#3-où-est-traitée-chaque-partie-du-sujet)
4. [Prérequis](#4-prérequis)
5. [Builder et publier les images](#5-builder-et-publier-les-images)
6. [Mots de passe et chiffrement (SOPS)](#6-mots-de-passe-et-chiffrement-sops)
7. [Déployer sur un cluster vierge](#7-déployer-sur-un-cluster-vierge)
8. [Accéder aux applications](#8-accéder-aux-applications)
9. [Vérifier l'état du cluster](#9-vérifier-létat-du-cluster)
10. [Supprimer et relancer la stack](#10-supprimer-et-relancer-la-stack)
11. [Démonstrations](#11-démonstrations)
12. [Choix techniques](#12-choix-techniques)

## 1. Contenu du dossier

```
projet_k8s/
├── appscore/                       code des applications + Dockerfile fournis par l'enseignant
├── helm/
│   ├── 00-namespace.yml            les 3 namespaces : dotnetgigs, observabilite, traefik (étape 1)
│   ├── secrets.enc.yaml            mot de passe SQL, chiffré avec SOPS (section 6)
│   ├── secrets.example.yaml        exemple du contenu une fois déchiffré
│   ├── observabilite/              chart Helm de la surveillance et des logs (installé à part)
│   │   ├── Chart.yaml              dépendances : charts officiels prometheus, grafana et fluent-bit
│   │   ├── Chart.lock              versions exactes des dépendances (créé par helm dependency build)
│   │   ├── values.yaml             TOUS les réglages et ressources : Prometheus, Grafana, Elasticsearch, Kibana, Fluent Bit
│   │   ├── templates/
│   │   │   ├── 01-elasticsearch.yml    stockage des logs (PVC + Deployment + Service)
│   │   │   ├── 02-kibana.yml           interface de recherche et dashboards
│   │   │   ├── 03-grafana-dashboard.yml  ConfigMap de notre dashboard Grafana
│   │   │   └── 04-ingress.yml          accès HTTPS à Grafana, Prometheus et Kibana (+ mot de passe Traefik)
│   │   ├── dashboards/dotnetgigs.json  notre dashboard Grafana (page d'accueil de Grafana)
│   │   └── kibana-objects.ndjson   dashboard + recherche d'erreurs à importer dans Kibana
│   └── dotnetgigs/                 chart Helm de l'application
│       ├── Chart.yaml              nom et version du chart
│       ├── values.yaml             valeurs modifiables : image, domaine, réplicas, ressources
│       └── templates/              un fichier numéroté par élément (même découpage que k8s/wordpress)
│           ├── 01-secret.yml           mot de passe SQL et chaînes de connexion
│           ├── 02-storage.yml          disque persistant de SQL Server (PVC)
│           ├── 03-sql-data.yml         SQL Server        (Deployment + Service)
│           ├── 04-user-data.yml        Redis             (Deployment + Service)
│           ├── 05-rabbitmq.yml         RabbitMQ          (Deployment + Service)
│           ├── 06-jobs-api.yml         API offres        (Deployment + Service)
│           ├── 07-applicants-api.yml   API candidats     (Deployment + Service)
│           ├── 08-identity-api.yml     API identité      (Deployment + Service)
│           ├── 09-web.yml              site web          (Deployment + Service)
│           ├── 10-hpa.yml              autoscaling de web
│           ├── 11-networkpolicies.yml  pare-feu entre les pods
│           ├── 12-ingress.yml          entrée HTTPS du site
│           └── 13-rbac.yml             compte à droits limités pour jobs-api
├── traefik/traefik-values.yaml     réglages du contrôleur d'ingress Traefik (installé hors du chart)
├── scripts/load-generator.yml      pod qui génère de la charge (démo de l'HPA)
├── docs/
│   ├── architecture.png            schéma d'architecture (source modifiable : architecture.svg)
│   ├── SOURCES.md                  sources et documentation officielle utilisées
│   └── soutenance.pptx             diapo de la soutenance
├── .sops.yaml                      configuration de SOPS (clé publique de chiffrement)
├── age-keys.example.txt            exemple du format de la clé privée age (fausse clé)
├── AUTHORS.TXT                     membres du groupe et responsabilités
├── README.md                       ce fichier
└── projet.md                       sujet
```

Non versionnés (`.gitignore`) : `certs/` (certificat et sa clé privée, créés à l'étape 3) et `helm/observabilite/charts/`
(charts officiels téléchargés par `helm dependency build`).

Chaque dossier (`appscore/`, `helm/`, `helm/dotnetgigs/`, `helm/observabilite/`, `traefik/`, `scripts/`, `docs/`)
contient un petit `README.md` qui détaille sa structure.

## 2. Les applications

| Application | Rôle | Image | Adresse dans le cluster | Pods |
|---|---|---|---|---|
| web | le site | `nicoter04/dotnetgigs_bd:web` | `web:80` (et de l'extérieur via l'Ingress) | 2 → 3 (HPA) |
| jobs-api | API des offres d'emploi | `nicoter04/dotnetgigs_bd:jobs-api` | `jobs-api:80` | 2 |
| applicants-api | API des candidats | `nicoter04/dotnetgigs_bd:applicants-api` | `applicants-api:80` | 2 |
| identity-api | API d'authentification | `nicoter04/dotnetgigs_bd:identity-api` | `identity-api:80` | 2 |
| sql-data | base SQL Server | `nicoter04/dotnetgigs_bd:sql-data` | `sql-data:1433` | 1 (disque persistant) |
| user-data | Redis (utilisateurs) | `redis:7-alpine` | `user-data:6379` | 1 |
| rabbitmq | bus de messages entre les API | `rabbitmq:3-management` | `rabbitmq:5672` | 1 |

Les noms `jobs.api`, `user.data`... du docker-compose deviennent `jobs-api`, `user-data`... :
le point est interdit dans un nom de Service Kubernetes. Les adresses des API dans le code de web sont donc
remplacées par des variables d'environnement (`ApiSettings__JobsApiUrl=http://jobs-api`...).

Namespaces (tous créés par `helm/00-namespace.yml`) : `dotnetgigs` (application), `traefik` (contrôleur d'ingress), `observabilite` (Prometheus, Grafana et EFK).

## 3. Où est traitée chaque partie du sujet

| Partie du sujet | Fichier(s) | En bref |
|---|---|---|
| Conteneur | `appscore/*/Dockerfile` | images poussées dans le repo privé Docker Hub `nicoter04/dotnetgigs_bd` |
| Hébergement | `templates/03` à `09` | un Deployment + un Service par application, labels `app` et `tier` |
| Seul web ouvert à l'extérieur | `templates/12-ingress.yml` | tous les Services sont internes (ClusterIP), l'Ingress expose uniquement web |
| Ressources (requests / limits) | `values.yaml` (section `resources`) | valeurs du sujet réunies au même endroit ; CPU, mémoire et disque (`ephemeral-storage`) |
| Redémarrage automatique | `livenessProbe` + Deployment | un conteneur qui ne répond plus est redémarré |
| Affinités | `affinity:` dans `06` à `09` | web → API ; jobs-api / applicants-api → sql-data ; identity-api → user-data |
| Scalabilité | `templates/10-hpa.yml` | web passe de 2 à 3 pods quand le CPU monte |
| Sondes | `readinessProbe` / `livenessProbe` | dans chaque Deployment |
| Métriques | `helm/observabilite/` (section `prometheus`) | Prometheus + kube-state-metrics + node-exporter + metrics-server ; tableaux de bord Grafana (section `grafana`, bonus) |
| HTTPS | `templates/12-ingress.yml` + `traefik/traefik-values.yaml` ; `observabilite/templates/04-ingress.yml` | contrôleur Traefik, certificats auto-signés, HTTP redirigé vers HTTPS ; le site et les outils (Grafana, Prometheus, Kibana) ne sont joignables qu'en HTTPS |
| ServiceAccount + RBAC | `templates/13-rbac.yml` | jobs-api ne peut que lire les ConfigMaps |
| NetworkPolicy | `templates/11-networkpolicies.yml` | seules les API parlent à SQL ; seul web parle à identity-api |
| Logs (EFK) | `helm/observabilite/` | Fluent Bit → Elasticsearch → Kibana (dashboard + recherche d'erreurs) |
| Déploiement automatisé | `helm/dotnetgigs/` | toute l'application en une commande, sans contrôleur d'ingress |
| Mots de passe | `helm/secrets.enc.yaml` | mot de passe SQL chiffré avec SOPS + age (section 6) |

## 4. Prérequis

- Une machine ou VM Linux : 6 CPU, 15 Go de RAM, 50 Go de disque conseillés.
- Docker, minikube, kubectl (ou `minikube kubectl --`), Helm 3 ou plus.
- Un compte Docker Hub avec le repo privé `dotnetgigs_bd`, et `docker login -u nicoter04` fait sur la machine.
- **sops** et **age**, pour déchiffrer le mot de passe SQL (binaires officiels, sans droits root) :

```bash
mkdir -p ~/.local/bin
curl -Lo ~/.local/bin/sops https://github.com/getsops/sops/releases/download/v3.13.3/sops-v3.13.3.linux.amd64
chmod +x ~/.local/bin/sops
curl -L https://github.com/FiloSottile/age/releases/download/v1.3.2/age-v1.3.2-linux-amd64.tar.gz | tar xz -C /tmp
cp /tmp/age/age /tmp/age/age-keygen ~/.local/bin/
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc    # ~/.local/bin dans le PATH de tous les terminaux
source ~/.bashrc
sops --version ; age --version
```

Si un terminal répond `Command 'sops' not found` alors que sops est installé, c'est que `~/.local/bin` n'est pas dans son PATH :
lancer `source ~/.bashrc` (ou ouvrir un nouveau terminal), ou appeler sops par son chemin complet : `~/.local/bin/sops`.

- **La clé privée age** dans `~/.config/sops/age/keys.txt` (transmise à part, jamais dans Git : voir section 6).

Toutes les commandes suivantes se lancent depuis le dossier `projet_k8s`.

## 5. Builder et publier les images

Les Dockerfile fournis sont utilisés tels quels. Le contexte de build est `appscore/` (comme dans le docker-compose d'origine), sauf pour SQL Server.

```bash
cd appscore
docker build -f Web/Dockerfile                    -t nicoter04/dotnetgigs_bd:web .
docker build -f Services/Jobs.Api/Dockerfile       -t nicoter04/dotnetgigs_bd:jobs-api .
docker build -f Services/Applicants.Api/Dockerfile -t nicoter04/dotnetgigs_bd:applicants-api .
docker build -f Services/Identity.Api/Dockerfile   -t nicoter04/dotnetgigs_bd:identity-api .
docker build -t nicoter04/dotnetgigs_bd:sql-data ./Database

docker login -u nicoter04
docker push nicoter04/dotnetgigs_bd:web
docker push nicoter04/dotnetgigs_bd:jobs-api
docker push nicoter04/dotnetgigs_bd:applicants-api
docker push nicoter04/dotnetgigs_bd:identity-api
docker push nicoter04/dotnetgigs_bd:sql-data
cd ..
```

Docker Hub gratuit n'autorise qu'un seul repo privé : les 5 images sont dans le même repo, avec un tag différent.

## 6. Mots de passe et chiffrement (SOPS)

| Secret | Où il est | Dans Git ? |
|---|---|---|
| Mot de passe SQL Server | `helm/secrets.enc.yaml`, **chiffré** avec SOPS + age | oui, chiffré |
| Identifiants Docker Hub | Secret `dockerhub-secret`, créé à la main depuis `~/.docker/config.json` (section 7, étape 2) | non |
| Clé privée du certificat HTTPS | dossier `certs/` + Secret `dotnetgigs-tls` (section 7, étape 3) | non (`.gitignore`) |
| Clé privée du certificat des outils | dossier `certs/` + Secret `observabilite-tls` (section 7, étape 3) | non (`.gitignore`) |
| Mot de passe de Prometheus et Kibana | Secret `observabilite-auth`, créé à la main (section 7, étape 3) | non |
| Mot de passe de Grafana | Secret `grafana`, généré au hasard par le chart | non |
| Clé privée age (déchiffrement) | `~/.config/sops/age/keys.txt` | **non, jamais** |

Créer (ou recréer) la clé age et le fichier chiffré :

```bash
# 1. Supprimer l'ancienne clé et en créer une nouvelle
cd ../
rm ~/.config/sops/age/keys.txt
age-keygen -o ~/.config/sops/age/keys.txt
chmod 600 ~/.config/sops/age/keys.txt

# 2. Mettre la nouvelle clé publique dans .sops.yaml
PUB=$(grep "public key" ~/.config/sops/age/keys.txt | awk '{print $4}')
sed -i "s/age: .*/age: $PUB/" .sops.yaml
grep "age:" .sops.yaml

# 3. Recréer le fichier chiffré avec la nouvelle clé
printf 'sqlPassword: Pass@word\n' > helm/secrets.enc.yaml
sops encrypt -i helm/secrets.enc.yaml

# 4. Vérifier
head -1 helm/secrets.enc.yaml           # => sqlPassword: ENC[AES256_GCM,...]
sops decrypt helm/secrets.enc.yaml      # => sqlPassword: Pass@word
```

## 7. Déployer sur un cluster vierge

Toutes les commandes se lancent depuis le dossier `projet_k8s/`.

### Étape 0 : préparer le cluster (une seule fois)

```bash
minikube start --cpus=4 --memory=11g --disk-size=40g
minikube addons enable metrics-server
helm repo add traefik https://traefik.github.io/charts
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add fluent https://fluent.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

`minikube start` crée le cluster (4 CPU, 11 Go de RAM, 40 Go de disque). metrics-server mesure le CPU des pods (utilisé par l'HPA
et `kubectl top`). Les `helm repo add` enregistrent les dépôts des charts officiels (Traefik, Prometheus, Fluent Bit, Grafana).
Sur un cluster qui tourne déjà, cette étape est inutile.

### Étape 1 : namespaces + Traefik

```bash
kubectl apply -f helm/00-namespace.yml
helm upgrade --install traefik traefik/traefik --version 42.4.1 -n traefik -f traefik/traefik-values.yaml
kubectl rollout status deploy/traefik -n traefik --timeout=180s
```

`helm/00-namespace.yml` crée les 3 namespaces du projet, de la même façon et avec leurs labels : `dotnetgigs` (application),
`observabilite` (surveillance et logs) et `traefik` (contrôleur d'ingress). Ils sont créés avant les charts, car les Secrets
des étapes 2 et 3 doivent être rangés dans `dotnetgigs` avant l'installation ; aucune commande `helm` ne crée de namespace.
Traefik est le contrôleur d'ingress : il est installé à part, hors du chart de l'application (exigence du sujet).
`kubectl rollout status` attend que le pod Traefik soit prêt.

### Étape 2 : accès au dépôt privé

```bash
kubectl create secret generic dockerhub-secret -n dotnetgigs --from-file=.dockerconfigjson=$HOME/.docker/config.json --type=kubernetes.io/dockerconfigjson
```

Le Secret `dockerhub-secret` reprend les identifiants enregistrés par `docker login` : il n'est pas dans le chart pour ne pas mettre de mot de passe dans Git.

### Étape 3 : certificat HTTPS auto-signé

```bash
mkdir -p certs
openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout certs/tls.key -out certs/tls.crt -subj "/CN=dotnetgigs.local" -addext "subjectAltName=DNS:dotnetgigs.local"
kubectl create secret tls dotnetgigs-tls -n dotnetgigs --cert=certs/tls.crt --key=certs/tls.key
```

`openssl` crée la clé privée (`tls.key`) et le certificat (`tls.crt`), valable 365 jours pour `dotnetgigs.local` ;
`kubectl create secret tls` les range dans le Secret `dotnetgigs-tls` utilisé par l'Ingress.
Le dossier `certs/` n'est pas envoyé sur Git (il contient la clé privée).

**Si `certs/` existe déjà** (relance de la stack en gardant le même certificat) : ne pas lancer `mkdir` ni `openssl`,
seulement la dernière commande :

```bash
kubectl create secret tls dotnetgigs-tls -n dotnetgigs --cert=certs/tls.crt --key=certs/tls.key
```

**Certificat et mot de passe des outils** (Grafana, Prometheus, Kibana, accessibles eux aussi en HTTPS) :

```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout certs/observabilite.key -out certs/observabilite.crt -subj "/CN=grafana.dotnetgigs.local" -addext "subjectAltName=DNS:grafana.dotnetgigs.local,DNS:prometheus.dotnetgigs.local,DNS:kibana.dotnetgigs.local"
kubectl create secret tls observabilite-tls -n observabilite --cert=certs/observabilite.crt --key=certs/observabilite.key

read -s -p "Mot de passe pour Prometheus et Kibana : " MDP; echo
kubectl create secret generic observabilite-auth -n observabilite --type=kubernetes.io/basic-auth --from-literal=username=admin --from-literal=password="$MDP"
unset MDP
```

Un second certificat auto-signé, pour les 3 adresses des outils, rangé dans le Secret `observabilite-tls` (namespace
`observabilite`) ; le certificat du site n'est pas modifié. Si `certs/observabilite.crt` existe déjà, ne pas relancer `openssl`.
`read -s` demande le mot de passe sans l'afficher ni l'écrire dans l'historique du terminal ; le Secret `observabilite-auth`
(utilisateur `admin`) est lu par Traefik, qui demande ce mot de passe avant d'ouvrir Prometheus ou Kibana
(ces deux outils n'ont pas de connexion à eux). Grafana garde sa propre page de connexion.

### Étape 4 : l'application (chart Helm)

```bash
sops exec-file helm/secrets.enc.yaml 'helm upgrade --install dotnetgigs helm/dotnetgigs -n dotnetgigs -f {}'
kubectl get pods -n dotnetgigs -w        # attendre 11 pods en 1/1 Running, puis Ctrl+C
```

`sops exec-file` déchiffre `helm/secrets.enc.yaml` dans un fichier temporaire, remplace `{}` par son chemin, lance `helm`, puis efface le fichier.
Sans ce fichier, Helm s'arrête avec le message « sqlPassword manquant ».
Si le terminal répond `Command 'sops' not found` : `source ~/.bashrc` (voir section 4).

Attendre que les 11 pods soient en `1/1 Running` (2 à 3 minutes), puis quitter avec `Ctrl+C`.
Quelques redémarrages des API au début sont normaux : elles plantent tant que SQL Server et RabbitMQ ne sont pas prêts, puis Kubernetes les relance automatiquement.

### Étape 5 : surveillance et logs (chart observabilite)

```bash
helm dependency build helm/observabilite
helm upgrade --install observabilite helm/observabilite -n observabilite
kubectl wait --for=condition=Ready pod --all -n observabilite --timeout=400s
```

`helm dependency build` télécharge les 3 charts officiels déclarés dans `helm/observabilite/Chart.yaml` (prometheus, fluent-bit et grafana),
aux versions exactes de `Chart.lock`. Une seule commande installe ensuite Prometheus (+ kube-state-metrics et node-exporter), Grafana,
Elasticsearch, Kibana et Fluent Bit.
Leurs réglages et ressources sont tous dans `helm/observabilite/values.yaml`.

Puis l'import du dashboard Kibana :

```bash
kubectl port-forward -n observabilite svc/kibana 5601:5601 &
sleep 3
curl -X POST "http://localhost:5601/api/saved_objects/_import?overwrite=true" -H "kbn-xsrf: true" --form file=@helm/observabilite/kibana-objects.ndjson
kill %1
```

Le port-forward est lancé en arrière-plan (`&`), `sleep 3` lui laisse le temps de s'ouvrir, `curl` envoie le fichier
à l'API d'import de Kibana, puis `kill %1` arrête le port-forward.
La réponse doit contenir `"successCount":5,"success":true`.
Si le port 5601 est déjà pris par un autre port-forward (`address already in use`), l'import passe quand même par celui-ci ;
vérifier ensuite avec `jobs` qu'il reste un port-forward vers Kibana pour l'étape suivante.

## 8. Accéder aux applications

minikube tourne dans Docker sur la VM : son adresse (`192.168.49.2`) n'est joignable que depuis la VM.
On ouvre donc un port-forward vers Traefik, qui écoute sur toutes les adresses de la VM. Tout passe ensuite par
Traefik en HTTPS : le site **et** les outils (Grafana, Prometheus, Kibana), chacun avec son nom.

**Une seule fois sur la VM : autoriser les ports web 80 et 443.** Linux réserve les ports inférieurs à 1024 à root.
Ce réglage autorise l'utilisateur normal à les ouvrir ; il est permanent (il reste après un redémarrage) :

```bash
echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-ports-web.conf
sudo sysctl --system
```

Si le pare-feu `ufw` est actif sur la VM et que la page ne charge pas depuis le PC : `sudo ufw allow 80,443/tcp`.

**À chaque lancement : un seul terminal.**

```bash
kubectl port-forward --address 0.0.0.0 -n traefik svc/traefik 80:80 443:443
```

`--address 0.0.0.0` : le port-forward écoute sur toutes les adresses de la VM, donc il est joignable depuis le PC.
Tout passe par les vrais ports web : pas de numéro de port dans l'adresse, et `http://` est redirigé vers `https://` par Traefik.
Pour arrêter un ancien port-forward encore ouvert (par exemple sur 8443) : `pkill -f "svc/traefik"`.

| Outil | Adresse depuis le PC | Connexion |
|---|---|---|
| Site | `https://dotnetgigs.local` (`http://` est redirigé vers HTTPS) | aucune |
| Grafana | `https://grafana.dotnetgigs.local` | page de connexion de Grafana : `admin` + mot de passe ci-dessous |
| Prometheus | `https://prometheus.dotnetgigs.local` | fenêtre du navigateur : `admin` + mot de passe choisi à l'étape 3 |
| Kibana | `https://kibana.dotnetgigs.local` | même mot de passe que Prometheus |

Dans notre environnement, l'IP de la VM est `192.168.80.136`. Ajouter dans le fichier hosts du PC
(`C:\Windows\System32\drivers\etc\hosts` sous Windows, à ouvrir en administrateur ; `/etc/hosts` sous Linux) :

```
<IP de la VM>   dotnetgigs.local grafana.dotnetgigs.local prometheus.dotnetgigs.local kibana.dotnetgigs.local
```

Les certificats sont auto-signés : le navigateur affiche une alerte (une fois pour le site, une fois pour les outils),
cliquer sur « Avancé » puis « Continuer ».

Prometheus, Grafana et Kibana restent des Services `ClusterIP` : la seule entrée depuis l'extérieur est Traefik, en HTTPS.
En cas de problème avec l'Ingress, un accès de secours direct reste possible (en HTTP, sans mot de passe, à arrêter ensuite) :
`kubectl port-forward --address 0.0.0.0 -n observabilite svc/grafana 3000:80` (de même `svc/prometheus-server 9090:80`, `svc/kibana 5601:5601`).

Mot de passe de Grafana : il n'est écrit nulle part dans Git, le chart en génère un aléatoire dans le Secret `grafana` :

```bash
kubectl get secret -n observabilite grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

## 9. Vérifier l'état du cluster

```bash
kubectl get pods -A                                             # tous les pods (tout doit être Running)
kubectl get pods,svc,ingress,hpa,networkpolicy -n dotnetgigs    # l'application
kubectl top pods -n dotnetgigs                                  # CPU / mémoire de chaque pod
kubectl describe pod -n dotnetgigs -l app=web                   # détail d'un pod (sondes, événements)
kubectl logs -n dotnetgigs deploy/jobs-api --tail=20            # logs d'une application
helm list -A                                                    # ce qui est installé avec Helm

# RBAC : jobs-api-sa peut lire les ConfigMaps mais pas les Secrets
kubectl auth can-i get configmaps -n dotnetgigs --as=system:serviceaccount:dotnetgigs:jobs-api-sa   # yes
kubectl auth can-i list secrets   -n dotnetgigs --as=system:serviceaccount:dotnetgigs:jobs-api-sa   # no

# Logs bien arrivés dans Elasticsearch (visiter le site avant) : docs.count > 0
kubectl exec -n observabilite deploy/elasticsearch -c elasticsearch -- curl -s 'localhost:9200/_cat/indices/dotnetgigs-*?v'
```

**Prometheus** : menu Status → Target health (tout doit être `UP`), puis onglet Query :

| Ce qu'on regarde | Requête |
|---|---|
| Pods en marche (état du cluster, kube-state-metrics) | `sum by (namespace) (kube_pod_status_phase{phase="Running"})` |
| CPU de chaque pod (cAdvisor) | `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="dotnetgigs",container!=""}[2m]))` |
| Mémoire libre du nœud (node-exporter) | `node_memory_MemAvailable_bytes / 1e9` |
| Plan de contrôle (requêtes à l'API Kubernetes) | `sum(rate(apiserver_request_total[2m]))` |
| Réplicas de l'HPA | `kube_horizontalpodautoscaler_status_current_replicas{namespace="dotnetgigs"}` |

**Grafana** : la page d'accueil est **notre dashboard « dotnetgigs : application et cluster »**
(`helm/observabilite/dashboards/dotnetgigs.json`), qui se rafraîchit toutes les 10 secondes :

| Partie | Panneaux |
|---|---|
| Vue d'ensemble | services arrêtés ou incomplets, pods prêts (11 attendus), pods web de l'HPA, requêtes HTTP / s, part d'erreurs 5xx, temps de réponse p95 ; une tuile par service (verte, ou rouge « ARRÊTÉ ») ; redémarrages sur 1 h ; cibles Prometheus en panne |
| Disponibilité et trafic HTTP | frise de disponibilité de chaque service ; requêtes / s par code HTTP (2xx vert, 4xx orange, 5xx rouge) ; temps de réponse p50 / p95 / p99. Le trafic vient des métriques de Traefik |
| Montée en charge (HPA) | réplicas de web (actuels, souhaités, min, max) ; CPU moyen par pod web comparé à la cible de 50m de l'HPA |
| Ressources | CPU et mémoire par application ; mémoire utilisée / limite de chaque pod ; redémarrages par pod |
| Cluster | CPU et mémoire du nœud ; pods en marche par namespace ; requêtes à l'API Kubernetes (plan de contrôle) |

Les redémarrages de pods (marque orange) et les changements de réplicas (marque bleue, ex. `kubectl scale` ou l'HPA)
apparaissent en traits verticaux sur tous les graphiques.

Pendant les démonstrations (section 11) :
- **arrêt de SQL Server** : la tuile `sql-data` passe au rouge « ARRÊTÉ », « Services arrêtés ou incomplets » passe à 1,
  la frise montre la coupure et des erreurs 5xx apparaissent dès qu'on recharge le site ;
- **charge** : le CPU moyen de web dépasse la ligne rouge de 50m, et les réplicas de web passent de 2 à 3.
C'est le seul dashboard de Grafana : il est créé par le chart à chaque démarrage (Dashboards -> dossier « dotnetgigs »).

**Kibana** :
- Dashboards → « Service jobs-api » : les logs de jobs-api dans le temps, par niveau.
- Discover → Open → « Erreurs des services (level ERROR) » : les erreurs de toutes les applications.

## 10. Supprimer et relancer la stack

### Appliquer une modification (sans rien supprimer)

Après une modification d'un chart (valeurs, modèles, dashboard...), relancer seulement le chart concerné.
Helm ne recrée que ce qui a changé ; les données (SQL, logs) sont conservées.

```bash
sops exec-file helm/secrets.enc.yaml 'helm upgrade --install dotnetgigs helm/dotnetgigs -n dotnetgigs -f {}'   # l'application
helm upgrade --install observabilite helm/observabilite -n observabilite                                        # surveillance et logs
helm history dotnetgigs -n dotnetgigs                                                                            # révisions (retour arrière : helm rollback)
```

### Tout supprimer et repartir d'un cluster vierge

```bash
pkill -f port-forward          # arrête les port-forward encore ouverts
minikube delete                # supprime tout le cluster : application, Traefik, Prometheus, Grafana, EFK, volumes
rm -rf certs                   # facultatif : seulement pour regénérer le certificat (sinon le garder, étape 3)
```

Restent en place : les images sur Docker Hub, le `docker login`, la clé age et les fichiers du projet.
Pour relancer : refaire la section 7 dans l'ordre (étapes 0 à 5), puis la section 8.

### Supprimer et relancer seulement l'application (sans recréer le cluster)

Traefik, Prometheus, Grafana et EFK restent en place ; les données SQL sont effacées (le disque est supprimé avec le namespace).

```bash
helm uninstall dotnetgigs -n dotnetgigs
kubectl delete namespace dotnetgigs
```

Pour relancer : recréer le namespace (`kubectl apply -f helm/00-namespace.yml`), puis refaire les étapes 2, 3 et 4 de la section 7.

### Tout redéployer de zéro (supprimer toute la stack sans supprimer le cluster)

Le cluster, metrics-server, le certificat (`certs/`), la clé age et le `docker login` restent en place.
Les données SQL et les logs sont effacés (leurs disques sont supprimés avec les namespaces).

```bash
pkill -f port-forward
helm uninstall dotnetgigs -n dotnetgigs
helm uninstall observabilite -n observabilite
helm uninstall traefik -n traefik
kubectl delete namespace dotnetgigs observabilite traefik
```

Pour relancer avec Helm, de zéro, en gardant le même certificat (section 7 sans l'étape 0 ni `openssl`) :

```bash
# Étape 1 : namespaces + Traefik
kubectl apply -f helm/00-namespace.yml
helm upgrade --install traefik traefik/traefik --version 42.4.1 -n traefik -f traefik/traefik-values.yaml
kubectl rollout status deploy/traefik -n traefik --timeout=180s

# Étape 2 : accès au dépôt privé
kubectl create secret generic dockerhub-secret -n dotnetgigs --from-file=.dockerconfigjson=$HOME/.docker/config.json --type=kubernetes.io/dockerconfigjson

# Étape 3 : certificats (déjà dans certs/, on les range seulement dans les Secrets) + mot de passe des outils
kubectl create secret tls dotnetgigs-tls -n dotnetgigs --cert=certs/tls.crt --key=certs/tls.key
# (certificat des outils : créé seulement s'il n'existe pas encore)
[ -f certs/observabilite.crt ] || openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout certs/observabilite.key -out certs/observabilite.crt -subj "/CN=grafana.dotnetgigs.local" -addext "subjectAltName=DNS:grafana.dotnetgigs.local,DNS:prometheus.dotnetgigs.local,DNS:kibana.dotnetgigs.local"
kubectl create secret tls observabilite-tls -n observabilite --cert=certs/observabilite.crt --key=certs/observabilite.key
read -s -p "Mot de passe pour Prometheus et Kibana : " MDP; echo
kubectl create secret generic observabilite-auth -n observabilite --type=kubernetes.io/basic-auth --from-literal=username=admin --from-literal=password="$MDP"
unset MDP

# Étape 4 : l'application
sops exec-file helm/secrets.enc.yaml 'helm upgrade --install dotnetgigs helm/dotnetgigs -n dotnetgigs -f {}'
kubectl get pods -n dotnetgigs -w        # attendre 11 pods en 1/1 Running, puis Ctrl+C

# Étape 5 : surveillance et logs
helm dependency build helm/observabilite
helm upgrade --install observabilite helm/observabilite -n observabilite
kubectl wait --for=condition=Ready pod --all -n observabilite --timeout=400s

# Import Kibana
kubectl port-forward -n observabilite svc/kibana 5601:5601 &
sleep 3
curl -X POST "http://localhost:5601/api/saved_objects/_import?overwrite=true" -H "kbn-xsrf: true" --form file=@helm/observabilite/kibana-objects.ndjson
kill %1
```

Puis l'accès (section 8), un seul terminal ; le réglage `sysctl` est déjà fait et reste après un redémarrage :

```bash
kubectl port-forward --address 0.0.0.0 -n traefik svc/traefik 80:80 443:443
```

Le mot de passe de Grafana change à chaque réinstallation :

```bash
kubectl get secret -n observabilite grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

| Outil | Adresse depuis le PC | Connexion |
|---|---|---|
| Site | `https://dotnetgigs.local` | aucune |
| Grafana | `https://grafana.dotnetgigs.local` | `admin` + mot de passe ci-dessus (s'ouvre sur le dashboard dotnetgigs) |
| Prometheus | `https://prometheus.dotnetgigs.local` | `admin` + mot de passe choisi à l'étape 3 |
| Kibana | `https://kibana.dotnetgigs.local` | même mot de passe que Prometheus |

Les 4 noms pointent vers l'IP de la VM (`192.168.80.136`) dans le fichier hosts du PC (section 8).

## 11. Démonstrations

**HPA** (2 terminaux) :

```bash
kubectl get hpa -n dotnetgigs -w                  # terminal 1 : on regarde
kubectl apply -f scripts/load-generator.yml       # terminal 2 : on lance la charge
kubectl delete -f scripts/load-generator.yml      # on arrête la charge
```

Après environ 1 minute, web passe de 2 à 3 pods. Il redescend à 2 environ 10/15 minutes après l'arrêt.

**Redémarrage automatique** : `kubectl delete pod -n dotnetgigs -l app=jobs-api` → les pods sont recréés tout de suite.

**HTTPS** : `http://dotnetgigs.local` est redirigé (301) vers `https://dotnetgigs.local` (port-forward 80/443 de la section 8).
Depuis le PC : `curl -I http://dotnetgigs.local` répond `301 Moved Permanently` avec `Location: https://dotnetgigs.local/`.

**NetworkPolicy** : un pod de test ne peut pas joindre SQL Server (seules les API le peuvent) :

```bash
kubectl run test --rm -it --image=busybox:1.36 -n dotnetgigs -- nc -zv -w 3 sql-data 1433
# => Connection timed out
```

**Erreurs dans Kibana** : on provoque une panne en arrêtant SQL Server, puis on retrouve les erreurs dans Kibana.

1. Arrêter SQL Server :

   ```bash
   kubectl scale deploy/sql-data -n dotnetgigs --replicas=0
   ```

2. Ouvrir `https://dotnetgigs.local` et recharger la page 2 ou 3 fois : le site affiche une erreur
   (la page peut mettre quelques secondes à répondre, les API attendent SQL Server avant d'abandonner).
3. Attendre environ 30 secondes (le temps que Fluent Bit envoie les logs à Elasticsearch), puis dans Kibana :
   - menu de gauche **Analytics → Discover** ;
   - en haut à droite **Open** → **« Erreurs des services (level ERROR) »** (ne pas taper ce nom dans la barre
     de recherche : c'est une recherche sauvegardée, elle remplit seule la barre avec `level : "ERROR"`) ;
   - période en haut à droite : **Last 15 minutes**, puis **Refresh** ;
   - cliquer sur la flèche ↗ d'une ligne pour lire l'erreur complète (message et pile d'appels).

   On remonte toute la chaîne de la panne :
   - **jobs-api** : `SqlException: A network-related or instance-specific error occurred while establishing a connection to SQL Server`
     (il n'arrive plus à joindre la base) ;
   - **web** : `ArgumentNullException ... Views/Home/Index.cshtml:line 2` (il ne reçoit pas la liste des offres et la page plante).

   Pour un seul service, compléter la barre de recherche : `level : "ERROR" and kubernetes.labels.app : "jobs-api"`.
   Le dashboard **« Service jobs-api »** montre aussi ces erreurs : barres `ERROR` à côté des barres `INFO`.

4. Remettre SQL Server en route et attendre qu'il soit prêt (`1/1 Running`, 30 à 60 secondes), puis `Ctrl+C` :

   ```bash
   kubectl scale deploy/sql-data -n dotnetgigs --replicas=1
   kubectl get pods -n dotnetgigs -l app=sql-data -w
   ```

   Les données sont conservées (disque persistant). Recharger le site pour vérifier qu'il refonctionne.

**Helm** : changer une valeur puis revenir en arrière.

```bash
sops exec-file helm/secrets.enc.yaml 'helm upgrade dotnetgigs helm/dotnetgigs -n dotnetgigs -f {} --set apiReplicas=1'
helm history dotnetgigs -n dotnetgigs
helm rollback dotnetgigs 1 -n dotnetgigs
```

## 12. Choix techniques

### Ingress : Traefik + HTTPS

| Point | Choix | Raison |
|---|---|---|
| Exposition | tous les Services en `ClusterIP`, un seul Ingress vers `web` | un seul point d'entrée ; API, base, Redis et RabbitMQ restent invisibles de l'extérieur |
| Contrôleur | **Traefik** (chart officiel), `ingressClassName: traefik` | même contrôleur que notre TP WordPress ; installé hors du chart, comme demandé |
| HTTPS | bloc `tls:` + Secret `dotnetgigs-tls` (certificat auto-signé) | exigence du sujet ; le Secret est créé à la main car il contient la clé privée |
| HTTP | redirection sur l'entrée `web` de Traefik (`traefik-values.yaml`) | toute requête HTTP est redirigée (301) vers HTTPS |
| Entrée du site | annotation `router.entrypoints: websecure` | le site n'est servi que sur l'entrée HTTPS |
| Nom de domaine | `dotnetgigs.local` (valeur `host` de `values.yaml`) | modifiable à l'installation pour un autre cluster |
| Outils d'administration | 2 Ingress HTTPS dans le chart `observabilite` : `grafana.`, `prometheus.` et `kibana.dotnetgigs.local` | le sujet demande un accès extérieur uniquement en HTTPS : les outils passent eux aussi par Traefik, au lieu de port-forward en HTTP |
| Mot de passe des outils | Middleware Traefik `basicAuth` devant Prometheus et Kibana (Secret `observabilite-auth`) | ces deux outils n'ont pas de connexion à eux ; Grafana garde sa propre page de connexion |

Écartés : un Service `NodePort`/`LoadBalancer` sur web (pas de HTTPS centralisé) ; un Middleware sur le site (inutile :
un seul chemin `/`, pas de mot de passe demandé aux visiteurs) ; le certificat dans le chart (la clé privée serait dans Git) ;
les outils en port-forward HTTP (non chiffré, et Prometheus / Kibana ouverts à tout le réseau de la VM sans mot de passe).

### NetworkPolicies : protéger les pods sensibles

Sans NetworkPolicy, tous les pods peuvent se parler. Dès qu'une NetworkPolicy sélectionne un pod, ce pod n'accepte plus
que le trafic entrant qu'elle autorise.

| Règle | Pods protégés | Seuls autorisés | Port |
|---|---|---|---|
| `sql-data-from-api` | `app: sql-data` | `app: jobs-api`, `app: applicants-api` | 1433 |
| `identity-api-from-web` | `app: identity-api` | `app: web` | 80 |

Ce sont les deux exemples du sujet, écrits avec le label `app` déjà présent sur chaque pod. Le modèle « tout bloquer
puis ouvrir » du TP WordPress demanderait au moins 6 règles ici (une par flux) : nous avons gardé 2 règles lisibles et suffisantes.
Le plugin réseau de minikube (kindnet) applique bien ces règles.

### Ressources centralisées dans values.yaml

Les requests / limits de toutes les applications sont dans la section `resources` de `values.yaml` :
les valeurs du sujet se vérifient au même endroit, et chaque Deployment les recopie avec `toYaml .Values.resources.<app>`.
Elles se modifient sans toucher aux modèles, par exemple `--set resources.web.limits.memory=3000Mi`.

### Surveillance et logs : un chart « observabilite » séparé

Prometheus, Grafana, Elasticsearch, Kibana et Fluent Bit sont regroupés dans un chart parapluie (`helm/observabilite/`) :
les charts officiels `prometheus`, `grafana` et `fluent-bit` y sont déclarés comme dépendances, Elasticsearch et Kibana sont
des modèles à nous. Toutes leurs ressources sont donc réglées dans **un seul** `values.yaml`.

Ce chart reste séparé de celui de l'application : la surveillance est un outil du cluster, installé à part
(« Prometheus installé au préalable » dans le sujet). On peut réinstaller ou supprimer l'application sans toucher
à la surveillance. Le sujet n'impose pas de ressources pour ces outils : nos valeurs respectent la règle générale
(requests et limits sur chaque pod, y compris les petits conteneurs annexes).

Grafana est un bonus (le sujet demande Prometheus) : Prometheus collecte et stocke les métriques, Grafana les affiche
en tableaux de bord. Il est configuré entièrement dans `values.yaml` (source de données Prometheus et notre dashboard,
monté depuis une ConfigMap), sans disque ni mot de passe dans Git.

Les trois interfaces (Grafana, Prometheus, Kibana) sont publiées par Traefik en HTTPS (`templates/04-ingress.yml`),
comme le site : leurs Services restent en `ClusterIP`. Prometheus et Kibana, qui n'ont pas d'authentification,
sont protégés par un Middleware Traefik `basicAuth` ; Grafana a déjà sa propre page de connexion.

Tout étant installé en même temps, Fluent Bit peut démarrer avant Elasticsearch : il réessaie alors sans limite
(`Retry_Limit no_limits`) au lieu de perdre les premiers logs. Les sondes readiness d'Elasticsearch et de Kibana
testent leur API HTTP, pour que `kubectl wait` attende qu'ils soient vraiment prêts.

### Stockage

Seul SQL Server a un disque persistant (`02-storage.yml`, 2Gi) : ses bases doivent survivre au redémarrage du pod.
web et les API sont sans état (leurs données sont dans SQL ou Redis), ce qui permet de les multiplier et de les scaler.
Elasticsearch et Prometheus ont chacun leur propre disque.
