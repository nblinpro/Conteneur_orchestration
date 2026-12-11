# helm/ : tout ce qui est installé dans le cluster pour le projet

```
helm/
├── 00-namespace.yml       les 3 namespaces du projet (dotnetgigs, observabilite, traefik), créés AVANT les charts
├── secrets.enc.yaml       mot de passe SQL, chiffré avec SOPS (dans Git, mais illisible sans la clé age)
├── secrets.example.yaml   exemple du contenu de secrets.enc.yaml une fois déchiffré
├── dotnetgigs/            chart Helm de l'APPLICATION (web, 3 API, SQL Server, Redis, RabbitMQ)
└── observabilite/         chart Helm de la SURVEILLANCE et des LOGS (Prometheus, Grafana, Elasticsearch, Kibana, Fluent Bit)
```

Deux charts séparés : l'application d'un côté, les outils du cluster de l'autre. Chacun a son propre `values.yaml`,
qui réunit tous ses réglages (dont les ressources CPU / mémoire de chaque composant), et son propre README :
[dotnetgigs/](dotnetgigs/README.md) et [observabilite/](observabilite/README.md).

## Quand chaque élément est installé (README principal, section 4)

| Fichier / dossier | Étape | Commande |
|---|---|---|
| `00-namespace.yml` | 4.4 | `kubectl apply -f helm/00-namespace.yml` |
| Secrets des outils (`observabilite-tls`, `observabilite-auth`) | 4.6 | `kubectl create secret ...` (certificat des outils et mot de passe de Prometheus / Kibana) |
| `dotnetgigs/` + `secrets.enc.yaml` | 4.7 | `sops exec-file helm/secrets.enc.yaml 'helm upgrade --install dotnetgigs helm/dotnetgigs -n dotnetgigs -f {}'` |
| `observabilite/` | 4.8 | `helm dependency build helm/observabilite` puis `helm upgrade --install observabilite helm/observabilite -n observabilite` |

## Les fichiers

### `00-namespace.yml`

Trois objets `Namespace`, séparés par `---` : `dotnetgigs` (application), `observabilite` (surveillance et logs)
et `traefik` (contrôleur d'ingress). Chacun porte deux labels : `app` (son nom) et `role` (`application`,
`surveillance-logs`, `ingress`).

Pourquoi les namespaces ne sont pas dans les charts : les Secrets créés à la main (Docker Hub, certificat HTTPS) doivent
être rangés dans `dotnetgigs` avant `helm install`, et Helm refuse de créer un objet qui existe déjà sans lui appartenir.
Les 3 namespaces sont donc tous créés de la même façon par ce fichier, et aucune commande `helm` n'en crée
(pas de `--create-namespace`). Chaque namespace se supprime d'un coup sans toucher aux autres.

### `secrets.enc.yaml`

```yaml
sqlPassword: ENC[AES256_GCM,data:...,iv:...,tag:...,type:str]
sops:
    age: [...]          # clé publique utilisée + clé de chiffrement, elle-même chiffrée
    lastmodified: ...
    mac: ...            # empreinte : SOPS refuse de déchiffrer un fichier modifié à la main
    version: ...
```

Le nom de la clé (`sqlPassword`) reste lisible, la valeur est chiffrée en AES-256. Le bloc `sops:` est ajouté
automatiquement. Seul le détenteur de la clé privée age (`~/.config/sops/age/keys.txt`, hors du dépôt) peut le lire.
Au déploiement, `sops exec-file` le déchiffre dans un fichier temporaire, le passe à Helm à la place de `{}`, puis l'efface.
Modifier le mot de passe : `sops edit helm/secrets.enc.yaml` (README principal, étape 4.2).

### `secrets.example.yaml`

```yaml
sqlPassword: <mot de passe SQL Server>
```

Ce que contient `secrets.enc.yaml` une fois déchiffré : la seule valeur que le chart `dotnetgigs` attend en plus de son `values.yaml`.

Le contrôleur d'ingress Traefik n'a pas de chart ici : le sujet interdit de le mettre dans le chart (voir [../traefik/](../traefik/README.md)).
