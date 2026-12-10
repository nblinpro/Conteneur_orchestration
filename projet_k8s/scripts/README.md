# scripts/ : outils de test

```
scripts/
└── load-generator.yml   pod qui génère de la charge pour démontrer l'HPA
```

Le sujet demande de « démontrer (même de manière simple avec un outil de charge) que les replicas augmentent
lorsque la charge augmente ». Ce pod envoie en continu des requêtes HTTPS au site, en passant par Traefik
comme un vrai visiteur : le CPU des pods web monte, et l'HPA passe de 2 à 3 pods.

## load-generator.yml

| Élément | Rôle |
|---|---|
| `kind: Pod`, `namespace: dotnetgigs` | un pod seul, sans Deployment : il n'est pas recréé quand on le supprime |
| `restartPolicy: Never` | s'il s'arrête, il n'est pas relancé |
| `image: curlimages/curl:8.11.1` | petite image qui ne contient que `curl` |
| `for i in $(seq 1 20)` ... `&` | lance 20 boucles en parallèle |
| `while true; do curl ... done` | chaque boucle envoie des requêtes sans s'arrêter |
| `curl -sk -o /dev/null` | silencieux, accepte le certificat auto-signé, jette la réponse |
| `-H "Host: dotnetgigs.local"` | indique le domaine, pour que Traefik applique l'Ingress du site |
| `https://traefik.traefik.svc.cluster.local/` | nom DNS interne du Service Traefik (`<service>.<namespace>.svc.cluster.local`) |
| `wait` | le pod tourne tant que ses boucles tournent, donc jusqu'à sa suppression |
| `resources` | même un pod de test a ses requests et limits |

## Utilisation

```bash
kubectl get hpa -n dotnetgigs -w                  # terminal 1 : on regarde les réplicas
kubectl apply -f scripts/load-generator.yml       # terminal 2 : on lance la charge
kubectl delete -f scripts/load-generator.yml      # on arrête la charge (web redescend à 2 pods ~5 min après)
```

Après environ 1 minute, la colonne `REPLICAS` de l'HPA passe de 2 à 3. Ce pod ne fait pas partie de l'application
(il n'est pas dans le chart). Le supprimer après la démo : tant qu'il tourne, web reste à 3 pods.
