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
4. [Installer le projet de zéro](#4-installer-le-projet-de-zéro) : prérequis, images, SOPS, cluster, certificats, charts, accès
5. [Relancer la stack](#5-relancer-la-stack) : après un redémarrage, après une modification, redéployer de zéro
6. [Vérifier le cluster](#6-vérifier-le-cluster) : commandes de vérification, composant par composant
7. [Tests et démonstrations](#7-tests-et-démonstrations) : HPA, arrêt d'un service, redémarrage automatique, sécurité, Helm
8. [Choix techniques](#8-choix-techniques)

Toutes les commandes se lancent depuis le dossier `projet_k8s/`, sur la VM.

## 1. Contenu du dossier

```
projet_k8s/
├── appscore/                       code des applications + Dockerfile fournis par l'enseignant
├── helm/
│   ├── 00-namespace.yml            les 3 namespaces : dotnetgigs, observabilite, traefik (étape 4.4)
│   ├── secrets.enc.yaml            mot de passe SQL, chiffré avec SOPS (étape 4.2)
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

Non versionnés (`.gitignore`) : `certs/` (certificats et leurs clés privées, créés à l'étape 4.6) et `helm/observabilite/charts/`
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
| Mots de passe | `helm/secrets.enc.yaml` | mot de passe SQL chiffré avec SOPS + age (étape 4.2) |

## 4. Installer le projet de zéro

Ordre des étapes : 4.1 et 4.2 une seule fois par machine, 4.3 une fois par cluster, puis 4.4 à 4.9 dans l'ordre.

| Étape | Ce qu'elle fait |
|---|---|
| 4.1 | prérequis : outils, ports web 80/443, fichier hosts du PC |
| 4.2 | images Docker (build + push) et mot de passe SQL chiffré (SOPS) |
| 4.3 | création du cluster minikube et des dépôts Helm |
| 4.4 | namespaces + contrôleur d'ingress Traefik |
| 4.5 | Secret d'accès au Docker Hub privé |
| 4.6 | certificats HTTPS (site et outils) + mot de passe de Prometheus et Kibana |
| 4.7 | l'application (chart `dotnetgigs`) |
| 4.8 | surveillance et logs (chart `observabilite`) + import Kibana |
| 4.9 | accès depuis le PC |

### 4.1 Prérequis (une seule fois)

- Une machine ou VM Linux : 6 CPU, 15 Go de RAM, 50 Go de disque conseillés.
- Docker, minikube, kubectl (ou `minikube kubectl --`), Helm 3 ou plus, openssl.
- Un compte Docker Hub avec le repo privé `dotnetgigs_bd`, et `docker login -u nicoter04` fait sur la machine.
- **sops** et **age**, pour chiffrer et déchiffrer le mot de passe SQL (binaires officiels, sans droits root) :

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

Si un terminal répond `Command 'sops' not found` alors que sops est installé : `source ~/.bashrc` (ou ouvrir un nouveau terminal).

- **Ports web 80 et 443 sur la VM.** Linux réserve les ports inférieurs à 1024 à root ; ce réglage permanent autorise
  l'utilisateur normal à les ouvrir avec `kubectl port-forward` (section 4.9) :

```bash
echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-ports-web.conf
sudo sysctl --system
```

  Si le pare-feu `ufw` est actif sur la VM : `sudo ufw allow 80,443/tcp`.

- **Fichier hosts du PC** (`C:\Windows\System32\drivers\etc\hosts` sous Windows, à ouvrir en administrateur ;
  `/etc/hosts` sous Linux) : les 4 noms pointent vers l'IP de la VM (chez nous `192.168.80.136`) :

```
192.168.80.136   dotnetgigs.local grafana.dotnetgigs.local prometheus.dotnetgigs.local kibana.dotnetgigs.local
```

### 4.2 Images Docker et mot de passe SQL (une seule fois)

**Builder et publier les images.** Les Dockerfile fournis sont utilisés tels quels. Le contexte de build est `appscore/`
(comme dans le docker-compose d'origine), sauf pour SQL Server.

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

**Mot de passe SQL chiffré (SOPS + age).** Le mot de passe SQL est dans Git, mais chiffré : `helm/secrets.enc.yaml`.
Il faut la clé privée age dans `~/.config/sops/age/keys.txt` pour le déchiffrer (transmise à part, **jamais dans Git**).
Si on a reçu la clé, la copier à cet endroit et passer à l'étape 4.3. Sinon, créer une nouvelle clé et rechiffrer :

```bash
# 1. Créer une clé age (remplace l'ancienne si elle existe)
mkdir -p ~/.config/sops/age
age-keygen -o ~/.config/sops/age/keys.txt
chmod 600 ~/.config/sops/age/keys.txt

# 2. Mettre la nouvelle clé publique dans .sops.yaml (dossier projet_k8s)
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

### 4.3 Créer le cluster (une fois par cluster)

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

### 4.4 Namespaces + Traefik

```bash
kubectl apply -f helm/00-namespace.yml
helm upgrade --install traefik traefik/traefik --version 42.4.1 -n traefik -f traefik/traefik-values.yaml
kubectl rollout status deploy/traefik -n traefik --timeout=180s
```

`helm/00-namespace.yml` crée les 3 namespaces du projet avec leurs labels : `dotnetgigs` (application),
`observabilite` (surveillance et logs) et `traefik` (contrôleur d'ingress). Ils sont créés avant les charts, car les Secrets
des étapes 4.5 et 4.6 doivent y être rangés avant l'installation ; aucune commande `helm` ne crée de namespace.
Traefik est le contrôleur d'ingress : il est installé à part, hors du chart de l'application (exigence du sujet).

### 4.5 Accès au Docker Hub privé

```bash
kubectl create secret generic dockerhub-secret -n dotnetgigs --from-file=.dockerconfigjson=$HOME/.docker/config.json --type=kubernetes.io/dockerconfigjson
```

Le Secret `dockerhub-secret` reprend les identifiants enregistrés par `docker login` : il n'est pas dans le chart pour ne pas mettre de mot de passe dans Git.

### 4.6 Certificats HTTPS et mot de passe des outils

**Générer les deux certificats auto-signés** (à faire une seule fois : ils sont gardés dans `certs/`, valables 365 jours) :

```bash
mkdir -p certs

# Certificat du site : dotnetgigs.local
openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout certs/tls.key -out certs/tls.crt -subj "/CN=dotnetgigs.local" -addext "subjectAltName=DNS:dotnetgigs.local"

# Certificat des outils : grafana., prometheus. et kibana.dotnetgigs.local
openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout certs/observabilite.key -out certs/observabilite.crt -subj "/CN=grafana.dotnetgigs.local" -addext "subjectAltName=DNS:grafana.dotnetgigs.local,DNS:prometheus.dotnetgigs.local,DNS:kibana.dotnetgigs.local"

# Vérifier : noms couverts et dates de validité
openssl x509 -in certs/tls.crt -noout -subject -dates -ext subjectAltName
openssl x509 -in certs/observabilite.crt -noout -subject -dates -ext subjectAltName
```

| Option d'openssl | Rôle |
|---|---|
| `req -x509` | crée directement un certificat auto-signé (pas de demande à une autorité) |
| `-nodes` | la clé privée n'est pas protégée par un mot de passe (Traefik doit pouvoir la lire) |
| `-newkey rsa:2048` | crée une nouvelle clé privée RSA de 2048 bits |
| `-days 365` | valable un an |
| `-keyout` / `-out` | fichier de la clé privée / fichier du certificat |
| `-subj "/CN=..."` | nom principal du certificat |
| `-addext "subjectAltName=..."` | noms acceptés par les navigateurs (obligatoire aujourd'hui) |

Le dossier `certs/` n'est **pas** envoyé sur Git (`.gitignore`) : il contient les clés privées.

**Ranger les certificats dans des Secrets** (à refaire à chaque nouveau cluster ou namespace) :

```bash
kubectl create secret tls dotnetgigs-tls    -n dotnetgigs    --cert=certs/tls.crt           --key=certs/tls.key
kubectl create secret tls observabilite-tls -n observabilite --cert=certs/observabilite.crt --key=certs/observabilite.key
```

`dotnetgigs-tls` est utilisé par l'Ingress du site, `observabilite-tls` par les Ingress des outils.

**Mot de passe de Prometheus et Kibana** (ces deux outils n'ont pas de page de connexion : Traefik demande ce mot de passe) :

```bash
read -s -p "Mot de passe pour Prometheus et Kibana : " MDP; echo
kubectl create secret generic observabilite-auth -n observabilite --type=kubernetes.io/basic-auth --from-literal=username=admin --from-literal=password="$MDP"
unset MDP
```

`read -s` demande le mot de passe sans l'afficher ni l'écrire dans l'historique du terminal. Utilisateur : `admin`.
Grafana a sa propre page de connexion et son propre mot de passe (étape 4.9).

### 4.7 L'application (chart dotnetgigs)

```bash
sops exec-file helm/secrets.enc.yaml 'helm upgrade --install dotnetgigs helm/dotnetgigs -n dotnetgigs -f {}'
kubectl get pods -n dotnetgigs -w        # attendre 11 pods en 1/1 Running, puis Ctrl+C
```

`sops exec-file` déchiffre `helm/secrets.enc.yaml` dans un fichier temporaire, remplace `{}` par son chemin, lance `helm`, puis efface le fichier.
Sans ce fichier, Helm s'arrête avec le message « sqlPassword manquant ».

Attendre que les 11 pods soient en `1/1 Running` (2 à 3 minutes), puis quitter avec `Ctrl+C`.
Quelques redémarrages des API au début sont normaux : elles plantent tant que SQL Server et RabbitMQ ne sont pas prêts,
puis Kubernetes les relance automatiquement.

### 4.8 Surveillance et logs (chart observabilite)

```bash
helm dependency build helm/observabilite
helm upgrade --install observabilite helm/observabilite -n observabilite
kubectl wait --for=condition=Ready pod --all -n observabilite --timeout=400s
```

`helm dependency build` télécharge les 3 charts officiels déclarés dans `helm/observabilite/Chart.yaml` (prometheus, fluent-bit et grafana),
aux versions exactes de `Chart.lock`. Une seule commande installe ensuite Prometheus (+ kube-state-metrics et node-exporter), Grafana,
Elasticsearch, Kibana, Fluent Bit et les Ingress HTTPS des outils. Leurs réglages et ressources sont tous dans `helm/observabilite/values.yaml`.

Puis l'import du dashboard et de la recherche d'erreurs Kibana :

```bash
kubectl port-forward -n observabilite svc/kibana 5601:5601 &
sleep 3
curl -X POST "http://localhost:5601/api/saved_objects/_import?overwrite=true" -H "kbn-xsrf: true" --form file=@helm/observabilite/kibana-objects.ndjson
kill %1
```

Le port-forward est lancé en arrière-plan (`&`) le temps de l'import, puis arrêté (`kill %1`).
La réponse doit contenir `"successCount":5,"success":true`.

### 4.9 Accéder aux applications

minikube tourne dans Docker sur la VM : son adresse (`192.168.49.2`) n'est joignable que depuis la VM.
Un seul port-forward vers Traefik, qui écoute sur toutes les adresses de la VM, suffit : le site **et** les outils
passent par Traefik en HTTPS, chacun avec son nom. À laisser ouvert dans un terminal :

```bash
kubectl port-forward --address 0.0.0.0 -n traefik svc/traefik 80:80 443:443
```

Mot de passe de Grafana (généré au hasard par le chart, il change à chaque réinstallation du chart `observabilite`) :

```bash
kubectl get secret -n observabilite grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

| Outil | Adresse depuis le PC | Connexion |
|---|---|---|
| Site | `https://dotnetgigs.local` (`http://` est redirigé vers HTTPS) | aucune |
| Grafana | `https://grafana.dotnetgigs.local` | page de Grafana : `admin` + mot de passe ci-dessus |
| Prometheus | `https://prometheus.dotnetgigs.local` | fenêtre du navigateur : `admin` + mot de passe choisi à l'étape 4.6 |
| Kibana | `https://kibana.dotnetgigs.local` | même mot de passe que Prometheus |

Les certificats sont auto-signés : le navigateur affiche une alerte (une fois pour le site, une fois pour les outils),
cliquer sur « Avancé » puis « Continuer ».

Accès de secours si l'Ingress des outils ne répond pas (en HTTP, sans mot de passe : à arrêter ensuite) :
`kubectl port-forward --address 0.0.0.0 -n observabilite svc/grafana 3000:80` (de même `svc/prometheus-server 9090:80`
et `svc/kibana 5601:5601`).

| Secret | Où il est | Dans Git ? |
|---|---|---|
| Mot de passe SQL Server | `helm/secrets.enc.yaml`, **chiffré** avec SOPS + age | oui, chiffré |
| Clé privée age (déchiffrement) | `~/.config/sops/age/keys.txt` | **non, jamais** |
| Identifiants Docker Hub | Secret `dockerhub-secret` (étape 4.5) | non |
| Clés privées des certificats | dossier `certs/` + Secrets `dotnetgigs-tls` et `observabilite-tls` (étape 4.6) | non (`.gitignore`) |
| Mot de passe de Prometheus et Kibana | Secret `observabilite-auth` (étape 4.6) | non |
| Mot de passe de Grafana | Secret `grafana`, généré au hasard par le chart | non |

## 5. Relancer la stack

### Après un redémarrage de la VM (rien n'est supprimé)

Le cluster minikube est arrêté avec la VM, mais tout ce qui est installé reste en place (pods, Secrets, disques).

```bash
minikube start                       # redémarre le cluster existant, avec ses réglages
kubectl get pods -A                  # attendre que tout soit Running (2 à 5 minutes, EFK est le plus long)
kubectl port-forward --address 0.0.0.0 -n traefik svc/traefik 80:80 443:443
```

Pour arrêter proprement le cluster avant d'éteindre la VM : `minikube stop`.

### Appliquer une modification (sans rien supprimer)

Après une modification d'un chart (valeurs, modèles, dashboard...), relancer seulement le chart concerné.
Helm ne recrée que ce qui a changé ; les données (SQL, logs) sont conservées.

```bash
sops exec-file helm/secrets.enc.yaml 'helm upgrade --install dotnetgigs helm/dotnetgigs -n dotnetgigs -f {}'   # l'application
helm upgrade --install observabilite helm/observabilite -n observabilite                                        # surveillance et logs
helm history dotnetgigs -n dotnetgigs                                                                            # révisions (retour arrière : helm rollback)
```

Si `helm/observabilite/Chart.yaml` a changé (nouvelle dépendance ou version) : `helm dependency update helm/observabilite` avant l'upgrade.

### Tout redéployer de zéro, en gardant le cluster et les certificats

Supprime toute la stack (les 3 releases Helm et les 3 namespaces). Le cluster, metrics-server, `certs/`, la clé age
et le `docker login` restent en place. Les données SQL et les logs sont effacés (leurs disques partent avec les namespaces).

```bash
pkill -f "kubectl.*port-forward"
helm uninstall dotnetgigs -n dotnetgigs
helm uninstall observabilite -n observabilite
helm uninstall traefik -n traefik
kubectl delete namespace dotnetgigs observabilite traefik
```

Puis relancer (section 4 sans 4.1 à 4.3 ni `openssl`) :

```bash
# 4.4 Namespaces + Traefik
kubectl apply -f helm/00-namespace.yml
helm upgrade --install traefik traefik/traefik --version 42.4.1 -n traefik -f traefik/traefik-values.yaml
kubectl rollout status deploy/traefik -n traefik --timeout=180s

# 4.5 Docker Hub
kubectl create secret generic dockerhub-secret -n dotnetgigs --from-file=.dockerconfigjson=$HOME/.docker/config.json --type=kubernetes.io/dockerconfigjson

# 4.6 Certificats (déjà dans certs/) et mot de passe des outils
kubectl create secret tls dotnetgigs-tls    -n dotnetgigs    --cert=certs/tls.crt           --key=certs/tls.key
kubectl create secret tls observabilite-tls -n observabilite --cert=certs/observabilite.crt --key=certs/observabilite.key
read -s -p "Mot de passe pour Prometheus et Kibana : " MDP; echo
kubectl create secret generic observabilite-auth -n observabilite --type=kubernetes.io/basic-auth --from-literal=username=admin --from-literal=password="$MDP"
unset MDP

# 4.7 Application
sops exec-file helm/secrets.enc.yaml 'helm upgrade --install dotnetgigs helm/dotnetgigs -n dotnetgigs -f {}'
kubectl get pods -n dotnetgigs -w        # attendre 11 pods en 1/1 Running, puis Ctrl+C

# 4.8 Surveillance et logs + import Kibana
helm dependency build helm/observabilite
helm upgrade --install observabilite helm/observabilite -n observabilite
kubectl wait --for=condition=Ready pod --all -n observabilite --timeout=400s
kubectl port-forward -n observabilite svc/kibana 5601:5601 &
sleep 3
curl -X POST "http://localhost:5601/api/saved_objects/_import?overwrite=true" -H "kbn-xsrf: true" --form file=@helm/observabilite/kibana-objects.ndjson
kill %1

# 4.9 Accès (terminal à laisser ouvert) + nouveau mot de passe de Grafana
kubectl get secret -n observabilite grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
kubectl port-forward --address 0.0.0.0 -n traefik svc/traefik 80:80 443:443
```

Si un certificat a expiré (après 365 jours) ou si `certs/` a été supprimé : refaire la génération de l'étape 4.6.

### Supprimer et relancer seulement l'application

Traefik et les outils restent en place ; les données SQL sont effacées (le disque est supprimé avec le namespace).

```bash
helm uninstall dotnetgigs -n dotnetgigs
kubectl delete namespace dotnetgigs
```

Pour relancer : `kubectl apply -f helm/00-namespace.yml`, puis l'étape 4.5, la ligne `dotnetgigs-tls` de 4.6, et 4.7.

### Tout supprimer, cluster compris

```bash
pkill -f "kubectl.*port-forward"   # arrête les port-forward encore ouverts
minikube delete                    # supprime le cluster : application, Traefik, outils, disques
rm -rf certs                       # facultatif : seulement pour regénérer les certificats
```

Restent en place : les images sur Docker Hub, le `docker login`, la clé age et les fichiers du projet.
Pour relancer : section 4 à partir de l'étape 4.3.

## 6. Vérifier le cluster

### Vue d'ensemble

```bash
kubectl get nodes                                               # le nœud minikube : Ready
kubectl get pods -A                                             # tous les pods (tout doit être Running)
kubectl get pods -n dotnetgigs -o wide                          # les 11 pods de l'application (READY 1/1)
kubectl get pods -n dotnetgigs --show-labels                    # leurs labels (app, tier)
kubectl get deploy,svc,ingress,hpa,networkpolicy -n dotnetgigs  # objets de l'application
kubectl get pvc -A                                              # disques : SQL Server, Elasticsearch, Prometheus (Bound)
kubectl get ingress -A                                          # les 3 Ingress : site, outils avec mot de passe, Grafana
kubectl get secret -n dotnetgigs; kubectl get secret -n observabilite   # Secrets créés à la main et par les charts
helm list -A                                                    # releases Helm : traefik, dotnetgigs, observabilite
```

### Ressources, sondes, événements, logs

```bash
kubectl top nodes                                               # CPU / mémoire du nœud (metrics-server)
kubectl top pods -n dotnetgigs                                  # CPU / mémoire de chaque pod
kubectl describe pod -n dotnetgigs -l app=web                   # requests/limits, sondes, affinité, événements
kubectl get events -n dotnetgigs --sort-by=.lastTimestamp | tail -20   # derniers événements (redémarrages, échecs de sonde)
kubectl logs -n dotnetgigs deploy/jobs-api --tail=20            # logs d'une application
kubectl logs -n dotnetgigs deploy/jobs-api --previous           # logs du conteneur précédent (après un redémarrage)
kubectl get deploy web -n dotnetgigs -o jsonpath='{.spec.template.spec.containers[0].resources}'; echo   # ressources de web
```

### Composant par composant

| Composant | Commande | Résultat attendu |
|---|---|---|
| Traefik | `kubectl get pods,svc -n traefik` | pod `1/1 Running` ; Service `LoadBalancer` (EXTERNAL-IP reste `<pending>` sur minikube, normal : on passe par le port-forward) |
| Redirection HTTP | `curl -I --resolve dotnetgigs.local:80:127.0.0.1 http://dotnetgigs.local` | `308 Permanent Redirect`, `Location: https://dotnetgigs.local/` |
| Site en HTTPS | `curl -sk -o /dev/null -w "%{http_code}\n" --resolve dotnetgigs.local:443:127.0.0.1 https://dotnetgigs.local` | `200` |
| Certificat servi | `curl -vk --resolve dotnetgigs.local:443:127.0.0.1 https://dotnetgigs.local 2>&1 \| grep subject` | `CN=dotnetgigs.local` |
| Mot de passe des outils | `curl -sk -o /dev/null -w "%{http_code}\n" --resolve prometheus.dotnetgigs.local:443:127.0.0.1 https://prometheus.dotnetgigs.local/` | `401` sans mot de passe ; `200` en ajoutant `-u admin` |
| Grafana | `curl -sk --resolve grafana.dotnetgigs.local:443:127.0.0.1 https://grafana.dotnetgigs.local/api/health` | `"database": "ok"` |
| metrics-server | `kubectl top pods -n dotnetgigs` | des valeurs CPU / mémoire (sinon l'HPA ne marche pas) |
| HPA | `kubectl get hpa -n dotnetgigs` | `web-hpa`, cible `cpu: xm/50m`, MINPODS 2, MAXPODS 3 |
| SQL Server | `kubectl exec -n dotnetgigs deploy/jobs-api -- getent hosts sql-data` | l'IP du Service sql-data (le DNS interne marche) |
| Prometheus | `https://prometheus.dotnetgigs.local` → Status → Target health | toutes les cibles `UP` |
| Fluent Bit | `kubectl logs -n observabilite ds/fluent-bit --tail=5` | pas d'erreur de connexion à Elasticsearch |
| Elasticsearch | `kubectl exec -n observabilite deploy/elasticsearch -c elasticsearch -- curl -s 'localhost:9200/_cat/indices/dotnetgigs-*?v'` | un index `dotnetgigs-AAAA.MM.JJ`, `docs.count` > 0 |
| Kibana | `https://kibana.dotnetgigs.local` → Discover | les logs de l'application arrivent |

Les commandes `curl --resolve ...:127.0.0.1` se lancent sur la VM, port-forward de Traefik ouvert : elles testent
le vrai chemin (Traefik, Ingress, Service, pod) sans toucher au fichier hosts.

### Prometheus : requêtes utiles (onglet Query)

| Ce qu'on regarde | Requête |
|---|---|
| Pods en marche (état du cluster, kube-state-metrics) | `sum by (namespace) (kube_pod_status_phase{phase="Running"})` |
| CPU de chaque pod (cAdvisor) | `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="dotnetgigs",container!=""}[2m]))` |
| Mémoire libre du nœud (node-exporter) | `node_memory_MemAvailable_bytes / 1e9` |
| Plan de contrôle (requêtes à l'API Kubernetes) | `sum(rate(apiserver_request_total[2m]))` |
| Réplicas de l'HPA | `kube_horizontalpodautoscaler_status_current_replicas{namespace="dotnetgigs"}` |
| Requêtes HTTP du site, par code (Traefik) | `sum by (code) (rate(traefik_service_requests_total[5m]))` |

### Grafana : notre dashboard

La page d'accueil est **notre dashboard « dotnetgigs : application et cluster »**
(`helm/observabilite/dashboards/dotnetgigs.json`), qui se rafraîchit toutes les 10 secondes :

| Partie | Panneaux |
|---|---|
| Vue d'ensemble | services arrêtés ou incomplets, pods prêts (11 attendus), pods web de l'HPA, requêtes HTTP / s, part d'erreurs 5xx, temps de réponse p95 ; une tuile par service (verte, ou rouge « ARRÊTÉ ») ; redémarrages sur 1 h ; cibles Prometheus en panne |
| Disponibilité et trafic HTTP | frise de disponibilité de chaque service ; requêtes / s par code HTTP (2xx vert, 4xx orange, 5xx rouge) ; temps de réponse p50 / p95 / p99. Le trafic vient des métriques de Traefik |
| Montée en charge (HPA) | réplicas de web (actuels, souhaités, min, max) ; CPU moyen par pod web comparé à la cible de 50m de l'HPA |
| Ressources | CPU et mémoire par application ; mémoire utilisée / limite de chaque pod ; redémarrages par pod |
| Cluster | CPU et mémoire du nœud ; pods en marche par namespace ; requêtes à l'API Kubernetes (plan de contrôle) |

Les redémarrages de pods (marque orange) et les changements de réplicas (marque bleue, ex. `kubectl scale` ou l'HPA)
apparaissent en traits verticaux sur tous les graphiques. C'est le seul dashboard de Grafana : il est recréé par le chart
à chaque démarrage (Dashboards → dossier « dotnetgigs »).

### Kibana

- Analytics → Dashboards → « Service jobs-api » : les logs de jobs-api dans le temps, par niveau.
- Analytics → Discover → Open → « Erreurs des services (level ERROR) » : les erreurs de toutes les applications.

## 7. Tests et démonstrations

Pour chaque test : ce qu'on lance, ce qu'on regarde, puis comment revenir à l'état normal.
Avoir Grafana ouvert pendant les tests : chaque action y est visible.

### Test 1 : montée en charge (HPA)

```bash
kubectl get hpa -n dotnetgigs -w                  # terminal 1 : on regarde (Ctrl+C pour quitter)
kubectl get pods -n dotnetgigs -l app=web -w      # terminal 2 (facultatif) : le 3e pod web apparaît
kubectl apply -f scripts/load-generator.yml       # terminal 3 : on lance la charge
```

Le pod `load-generator` envoie des requêtes en boucle au site, en passant par Traefik. Après environ 1 minute,
la colonne TARGETS dépasse `50m` et web passe de 2 à 3 pods (maximum fixé par l'HPA).
Dans Grafana : le CPU moyen de web dépasse la ligne rouge de 50m, les réplicas passent à 3, et les requêtes HTTP / s montent.

Arrêter la charge :

```bash
kubectl delete -f scripts/load-generator.yml
```

web redescend à 2 pods environ 5 à 10 minutes après (l'HPA attend que le CPU reste bas avant de retirer un pod).

### Test 2 : arrêt d'un service (SQL Server) et erreurs dans Kibana

1. Arrêter SQL Server et le regarder disparaître :

   ```bash
   kubectl scale deploy/sql-data -n dotnetgigs --replicas=0
   kubectl get pods -n dotnetgigs -l app=sql-data      # No resources found
   kubectl get deploy sql-data -n dotnetgigs           # READY 0/0
   ```

2. Ouvrir `https://dotnetgigs.local` et recharger la page 2 ou 3 fois : le site affiche une erreur
   (la page peut mettre quelques secondes à répondre, les API attendent SQL Server avant d'abandonner).
3. Dans **Grafana** : la tuile `sql-data` passe au rouge « ARRÊTÉ », « Services arrêtés ou incomplets » passe à 1,
   la frise de disponibilité montre la coupure, et des erreurs 5xx apparaissent.
4. Attendre environ 30 secondes (le temps que Fluent Bit envoie les logs à Elasticsearch), puis dans **Kibana** :
   - menu de gauche **Analytics → Discover** ;
   - en haut à droite **Open** → **« Erreurs des services (level ERROR) »** (ne pas taper ce nom dans la barre
     de recherche : c'est une recherche sauvegardée, elle remplit seule la barre avec `level : "ERROR"`) ;
   - période en haut à droite : **Last 15 minutes**, puis **Refresh** ;
   - cliquer sur la flèche ↗ d'une ligne pour lire l'erreur complète (message et pile d'appels).

   On remonte toute la chaîne de la panne :
   - **jobs-api** : `SqlException: A network-related or instance-specific error occurred while establishing a connection to SQL Server`
     (il n'arrive plus à joindre la base) ;
   - **web** : `ArgumentNullException ... Views/Home/Index.cshtml:line 2` (il ne reçoit pas la liste des offres et la page plante).

   Pour un seul service : `level : "ERROR" and kubernetes.labels.app : "jobs-api"`.
   Le dashboard **« Service jobs-api »** montre aussi ces erreurs : barres `ERROR` à côté des barres `INFO`.
5. Remettre SQL Server en route et attendre qu'il soit prêt (`1/1 Running`, 30 à 60 secondes), puis `Ctrl+C` :

   ```bash
   kubectl scale deploy/sql-data -n dotnetgigs --replicas=1
   kubectl get pods -n dotnetgigs -l app=sql-data -w
   ```

   Les données sont conservées (disque persistant). Recharger le site : il refonctionne, la tuile repasse au vert.

On peut faire le même test avec un autre service, par exemple `rabbitmq` ou `user-data` (Redis).

### Test 3 : redémarrage automatique

```bash
kubectl delete pod -n dotnetgigs -l app=jobs-api   # supprime les 2 pods de jobs-api
kubectl get pods -n dotnetgigs -l app=jobs-api -w  # le Deployment en recrée 2 tout de suite (nouveaux noms)
```

Le Deployment garde toujours le nombre de pods demandé. Le site continue de répondre pendant ce temps grâce au second
pod tant qu'on ne supprime qu'un pod à la fois (`kubectl delete pod <nom d'un seul pod>`).
Les sondes liveness redémarrent aussi un conteneur qui ne répond plus : colonne RESTARTS de `kubectl get pods`,
et `kubectl describe pod` montre `Liveness probe failed` dans les événements.

### Test 4 : NetworkPolicy

Un pod de test ne peut pas joindre SQL Server (seules les API le peuvent) :

```bash
kubectl run test --rm -it --image=busybox:1.36 -n dotnetgigs -- nc -zv -w 3 sql-data 1433
# => sql-data (10.x.x.x:1433): Connection timed out
```

Le nom `sql-data` est bien résolu (l'IP s'affiche), mais la connexion est bloquée. Les API, elles, y accèdent : le site affiche les offres.

### Test 5 : RBAC

```bash
kubectl auth can-i get configmaps -n dotnetgigs --as=system:serviceaccount:dotnetgigs:jobs-api-sa   # yes
kubectl auth can-i list secrets   -n dotnetgigs --as=system:serviceaccount:dotnetgigs:jobs-api-sa   # no
kubectl get pod -n dotnetgigs -l app=jobs-api -o jsonpath='{.items[0].spec.serviceAccountName}'; echo   # jobs-api-sa
```

### Test 6 : HTTPS et mot de passe des outils

- `http://dotnetgigs.local` dans le navigateur bascule tout seul en `https://` (redirection permanente 308 de Traefik).
- Depuis le PC : `curl -I http://dotnetgigs.local` → `308 Permanent Redirect`, `Location: https://dotnetgigs.local/`.
- `https://prometheus.dotnetgigs.local` demande un utilisateur et un mot de passe ; « Annuler » → `401 Unauthorized`.
- Les commandes `curl` de la section 6 (« Composant par composant ») font les mêmes vérifications depuis la VM.

### Test 7 : SOPS (mot de passe chiffré)

```bash
head -1 helm/secrets.enc.yaml                       # sqlPassword: ENC[AES256_GCM,...] : illisible dans Git
sops decrypt helm/secrets.enc.yaml                  # en clair, seulement avec la clé age
kubectl get secret -n dotnetgigs -o name            # le Secret créé par le chart à partir de ce fichier
```

### Test 8 : Helm (modifier puis revenir en arrière)

```bash
sops exec-file helm/secrets.enc.yaml 'helm upgrade dotnetgigs helm/dotnetgigs -n dotnetgigs -f {} --set apiReplicas=1'
kubectl get pods -n dotnetgigs                      # chaque API n'a plus qu'un pod
helm history dotnetgigs -n dotnetgigs               # une révision de plus
helm rollback dotnetgigs -n dotnetgigs              # retour à la révision précédente (2 pods par API)
```

## 8. Choix techniques

### Ingress : Traefik + HTTPS

| Point | Choix | Raison |
|---|---|---|
| Exposition | tous les Services en `ClusterIP`, un seul Ingress vers `web` | un seul point d'entrée ; API, base, Redis et RabbitMQ restent invisibles de l'extérieur |
| Contrôleur | **Traefik** (chart officiel), `ingressClassName: traefik` | même contrôleur que notre TP WordPress ; installé hors du chart, comme demandé |
| HTTPS | bloc `tls:` + Secret `dotnetgigs-tls` (certificat auto-signé) | exigence du sujet ; le Secret est créé à la main car il contient la clé privée |
| HTTP | redirection sur l'entrée `web` de Traefik (`traefik-values.yaml`) | toute requête HTTP est redirigée (308, redirection permanente) vers HTTPS |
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
