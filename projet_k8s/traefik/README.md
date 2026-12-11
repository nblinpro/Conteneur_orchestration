# traefik/ : contrôleur d'ingress

```
traefik/
└── traefik-values.yaml   réglages du chart officiel traefik/traefik : redirection HTTP -> HTTPS, ressources
```

Traefik est le programme qui reçoit les requêtes du navigateur et applique les Ingress du projet :

| Adresse | Ingress | Service |
|---|---|---|
| `https://dotnetgigs.local` | `helm/dotnetgigs/templates/12-ingress.yml` | web |
| `https://grafana.dotnetgigs.local` | `helm/observabilite/templates/04-ingress.yml` | grafana |
| `https://prometheus.dotnetgigs.local` | idem, avec le Middleware `basicAuth` (mot de passe) | prometheus-server |
| `https://kibana.dotnetgigs.local` | idem, avec le Middleware `basicAuth` | kibana |

C'est la seule porte d'entrée du cluster : tous les autres Services restent en `ClusterIP`.
Le Middleware (objet `Middleware` de Traefik, CRD installée avec son chart) ajoute la demande de mot de passe.

## traefik-values.yaml

```yaml
ports:
  web:
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
          permanent: true
resources:
  requests: { cpu: 100m, memory: 64Mi }
  limits:   { cpu: 500m, memory: 256Mi }
```

| Élément | Rôle |
|---|---|
| `ports.web` | l'entrée HTTP de Traefik (port 80 du Service) ; `websecure` est l'entrée HTTPS (port 443) |
| `redirections.entryPoint.to: websecure` | toute requête HTTP est renvoyée vers l'entrée HTTPS |
| `scheme: https`, `permanent: true` | l'adresse de redirection commence par `https://`, avec le code 308 (redirection permanente : comme 301, mais le navigateur garde la même méthode, GET ou POST) |
| `resources` | limites du pod Traefik (le sujet en demande sur chaque pod) |

Les ports eux-mêmes (80/443 du Service, 8000/8443 dans le pod) sont les valeurs par défaut du chart officiel.

## Installation

Le namespace `traefik` est créé par `helm/00-namespace.yml` (README principal, étape 4.4) :

```bash
kubectl apply -f helm/00-namespace.yml
helm upgrade --install traefik traefik/traefik --version 42.4.1 -n traefik -f traefik/traefik-values.yaml
kubectl rollout status deploy/traefik -n traefik --timeout=180s
```

Pourquoi pas dans le chart de l'application : le sujet l'interdit (« pas de contrôleur d'ingress »). Sur un vrai cluster,
le contrôleur est partagé par toutes les applications et installé une seule fois ; deux contrôleurs se disputeraient
les ports 80 et 443. Le chart de l'application peut ainsi s'installer sur n'importe quel cluster qui a déjà un contrôleur.

## Accès depuis le PC (README principal, étape 4.9)

```
PC ──► VM :80 / :443 ──► port-forward ──► Service traefik :80 / :443 ──► pod Traefik ──► Ingress ──► Service web
```

minikube tourne dans Docker sur la VM : son adresse n'est joignable que depuis la VM, et le Service `traefik`
(type LoadBalancer) reste en `<pending>` sans fournisseur cloud. Un port-forward transfère donc les ports web de la VM
vers Traefik. Linux réserve les ports inférieurs à 1024 à root ; à faire une seule fois (réglage permanent) :

```bash
echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-ports-web.conf
sudo sysctl --system
```

Puis, à chaque lancement :

```bash
kubectl port-forward --address 0.0.0.0 -n traefik svc/traefik 80:80 443:443
```

Résultat : `https://dotnetgigs.local` sans numéro de port, et `http://dotnetgigs.local` redirigé (308) vers HTTPS
grâce à la redirection de `traefik-values.yaml`. Sur AKS, le Service obtiendrait une IP publique sur 80/443,
sans port-forward ni changement du chart.
