# docs/ : documentation du projet

```
docs/
├── architecture.png   schéma d'architecture (image affichée dans le README principal)
├── architecture.svg   source du schéma, modifiable dans un éditeur de texte ou Inkscape
├── SOURCES.md         sources et documentation officielle utilisées, par thème
└── soutenance.pptx    diapo de la soutenance (importable dans Google Slides)
```

| Fichier | Contenu |
|---|---|
| `architecture.png` / `.svg` | Le schéma demandé par le sujet : les microservices et leurs dépendances, les Services Kubernetes, l'Ingress, la base de données, le bus de messages, les namespaces (`dotnetgigs`, `observabilite`, `traefik`) et les flux réseau (externe en HTTPS, interne autorisé par les NetworkPolicies). Le SVG est la source (format texte), le PNG sa version image. |
| `SOURCES.md` | Les liens vers la documentation officielle utilisée pour chaque partie (Kubernetes, Helm, Traefik, Prometheus, Fluent Bit, Elastic, SOPS, age), classés par thème. |
| `soutenance.pptx` | Le diapo de la soutenance (17 slides) : la demande du projet, le cahier des charges et ses ressources, pourquoi Kubernetes plutôt que Docker seul, les technologies, le schéma, le dépôt, puis Helm, sécurité (avec les preuves NetworkPolicy et RBAC), surveillance, logs, démo, difficultés. Les notes de l'orateur sont sous chaque slide. Pour Google Slides : Drive -> Nouveau -> Importer un fichier, puis « Ouvrir avec Google Slides ». |

Regénérer le PNG après une modification du SVG (avec Docker, sans rien installer) :

```bash
cd docs
docker run --rm -v "$PWD":/w -w /w alpine:3.20 sh -c "apk add -q --no-cache rsvg-convert font-dejavu && rsvg-convert -w 1800 architecture.svg -o architecture.png && chown $(id -u):$(id -g) architecture.png"
```
