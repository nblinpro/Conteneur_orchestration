# traefik/ : contrôleur d'ingress

```
traefik/
└── traefik-values.yaml   réglages du chart officiel traefik/traefik : redirection HTTP -> HTTPS, ressources
```

Traefik est le programme qui reçoit les requêtes du navigateur et applique l'Ingress de l'application
(`helm/dotnetgigs/templates/12-ingress.yml`) : `https://dotnetgigs.local` -> Service web.

Il est installé à part, avec son propre chart officiel (README principal, section 7, étape 1) :

```bash
kubectl apply -f helm/00-namespace.yml      # crée les namespaces du projet, dont traefik
helm upgrade --install traefik traefik/traefik --version 42.4.1 -n traefik -f traefik/traefik-values.yaml
```

Pourquoi pas dans le chart de l'application : le sujet l'interdit (« pas de contrôleur d'ingress »). Sur un vrai cluster,
le contrôleur est partagé par toutes les applications et installé une seule fois ; deux contrôleurs se disputeraient
les ports 80 et 443. Le chart de l'application peut ainsi s'installer sur n'importe quel cluster qui a déjà un contrôleur.

Accès depuis le PC (README principal, section 8) : minikube tourne dans Docker sur la VM, donc on transfère les ports
web de la VM vers Traefik. Linux réserve les ports inférieurs à 1024 à root, d'où l'étape 2, à faire une seule fois :

```bash
# 1. arrêter l'ancien port-forward de Traefik (s'il tourne encore, par exemple sur 8443)
pkill -f "svc/traefik"

# 2. autoriser un utilisateur normal à ouvrir les ports à partir de 80 (permanent, même après redémarrage)
echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-ports-web.conf
sudo sysctl --system

# 3. relancer le port-forward sur les vrais ports web
kubectl port-forward --address 0.0.0.0 -n traefik svc/traefik 80:80 443:443
```

Résultat : `https://dotnetgigs.local` sans numéro de port, et `http://dotnetgigs.local` redirigé (301) vers HTTPS
grâce à la redirection définie dans `traefik-values.yaml`.
