# Ateliers Docker

Rendu individuel des deux ateliers Docker (Virtualisation et introduction au Cloud, Licence 3).

- **Image publiée sur Docker Hub :** https://hub.docker.com/r/rimameddeb/monapp (tags `1.1` et `1.2`)

## Contenu du dépôt

| Dossier | Contenu |
|---|---|
| `app/` | Atelier 1 : application web Flask, `Dockerfile` et `.dockerignore` |
| `ping/` | Atelier 1 : différence entre `ENTRYPOINT` et `CMD` |
| `couches/` | Atelier 1 : taille des couches, `COPY` et `ADD` |
| `go/` | Atelier 1 : image simple et image multi-stage |
| `compteur/` | Atelier 2 : `monapp` avec son compteur dans Redis |
| `site/` | Atelier 2 : page web servie par nginx (bind mount) |
| `captures/` | Captures des résultats |

## Prérequis

Docker doit être démarré. Les commandes ont été testées dans PowerShell sous Windows. Sous Linux, remplacer `curl.exe` par `curl`.

Chaque partie se lance depuis la racine du dépôt.

---

# Atelier 1 : construire et publier ses images

## 1. `app` : l'application web

Construire et lancer :

```powershell
cd app
docker build -t monapp:1.2 .
docker run -d --name web1 -p 8080:5000 monapp:1.2
curl.exe http://localhost:8080
docker rm -f web1
cd ..
```

Première version, au début de l'atelier (le message et le numéro de version ont changé ensuite) :

![Application lancée](captures/app.png)

`EXPOSE` n'ouvre aucun port. Sans l'option `-p`, l'application n'est pas joignable depuis le poste :

![Échec sans -p](captures/expose.png)

### Cache

`requirements.txt` est copié et installé avant le reste du code. Quand seul `app.py` change, l'étape `pip install` reste en cache :

![pip install en CACHED](captures/cache.png)

Le fichier `.dockerignore` évite d'envoyer dans l'image des fichiers inutiles ou sensibles, comme `.git` ou `.env`.

### Test de santé et utilisateur

L'application tourne avec l'utilisateur `appuser` et non `root`. Le `HEALTHCHECK` appelle `/health` toutes les 5 secondes. Après 3 échecs, le conteneur devient `unhealthy`. Docker signale la panne mais ne redémarre pas le conteneur.

```powershell
cd app
docker build -t monapp:1.2 .
docker run -d --name sante -p 8080:5000 monapp:1.2
docker exec sante whoami
docker ps --filter name=sante
docker exec sante touch /tmp/panne
# attendre environ 20 secondes
docker ps --filter name=sante
docker rm -f sante
cd ..
```

![healthy puis unhealthy](captures/sante.png)

### Durée de vie des fichiers

Un fichier créé dans un conteneur reste après `stop` puis `start`, mais il disparaît avec le conteneur. L'image, elle, ne change pas.

![docker diff et note.txt](captures/copy-on-write.png)

## 2. `ping` : `ENTRYPOINT` et `CMD`

```powershell
cd ping
docker build -t monping .
docker run --rm monping
docker run --rm monping 8.8.8.8
docker run --rm --entrypoint echo monping salut
```

| Commande | Ce que le conteneur exécute |
|---|---|
| `docker run --rm monping` | `ping -c 3 127.0.0.1` |
| `docker run --rm monping 8.8.8.8` | `ping -c 3 8.8.8.8` (`CMD` remplacé) |
| `docker run --rm --entrypoint echo monping salut` | `echo salut` (`ENTRYPOINT` remplacé) |

![Tests de ping](captures/ping.png)

`Dockerfile.cmd` contient seulement un `CMD`. Toute la commande est alors remplacée :

```powershell
docker build -f Dockerfile.cmd -t monping:cmd .
docker run --rm monping:cmd echo salut
cd ..
```

![Test avec CMD seul](captures/ping-cmd.png)

## 3. `couches` : taille des images

```powershell
cd couches
docker build -f Dockerfile.trois -t couches:trois .
docker build -f Dockerfile.un -t couches:un .
docker images couches
docker run --rm couches:un
```

| Image | Taille sur le disque |
|---|---|
| `couches:trois` (3 `RUN`) | 165 Mo |
| `couches:un` (1 seul `RUN`) | 130 Mo |

Dans `couches:trois`, la liste des paquets est supprimée dans une couche différente de celle qui l'a ajoutée : elle est cachée, mais elle prend toujours de la place.

![Tailles des images](captures/couches.png)

`COPY` copie l'archive telle quelle, alors que `ADD` l'extrait automatiquement :

```powershell
docker build -f Dockerfile.add -t couches:add .
docker run --rm couches:add
cd ..
```

![COPY et ADD](captures/add.png)

## 4. `go` : le multi-stage

```powershell
cd go
docker build -f Dockerfile.simple -t hello:simple .
docker build -t hello:multi .
docker images hello
docker run -d --name go1 -p 8083:8080 hello:multi
curl.exe http://localhost:8083
docker exec go1 sh
docker rm -f go1
cd ..
```

| Image | Taille sur le disque |
|---|---|
| `hello:simple` | 1,31 Go |
| `hello:multi` | 11 Mo |

`hello:multi` contient seulement le programme compilé. `docker exec go1 sh` échoue, car il n'y a pas de shell dans une image construite à partir de `scratch`.

![Comparaison des images Go](captures/go.png)

## 5. Publication sur Docker Hub

Construire et publier :

```powershell
cd app
docker login
docker build -t rimameddeb/monapp:1.2 .
docker push rimameddeb/monapp:1.2
cd ..
```

Lancer l'image publiée, sans avoir besoin du code :

```powershell
docker run -d --name hub -p 8082:5000 rimameddeb/monapp:1.2
curl.exe http://localhost:8082
docker rm -f hub
```

Test fait avec le tag `1.1`, après avoir supprimé l'image du poste :

![Image téléchargée depuis Docker Hub](captures/dockerhub.png)

---

# Atelier 2 : stockage et réseaux

## 1. Compteur dans un volume (version 2.0)

Dans cette première version, le compteur était écrit dans `/data/compteur.txt`, sur un volume nommé `compteur`. Le conteneur a été supprimé puis recréé, et le compteur est passé de 2 à 3 :

![Le compteur continue](captures/volume.png)

Un second conteneur branché sur le même volume continue le même compteur (visite n° 4). La fin de la capture montre aussi le bind mount en lecture seule :

![Volume partagé et lecture seule](captures/volume-partage.png)

Le dossier `compteur/` contient la version finale, la 3.0, décrite dans la partie 4.

## 2. Bind mount avec nginx

```powershell
docker run -d --name site -p 8082:80 -v "${PWD}/site:/usr/share/nginx/html:ro" nginx:alpine
```

La page est visible sur http://localhost:8082. Le conteneur lit directement le dossier `site` du poste, donc une modification de `index.html` est visible sans reconstruire d'image. Avec `:ro`, il ne peut pas y écrire.

```powershell
docker rm -f site
```

## 3. Réseau

Sur le réseau par défaut, un conteneur ne peut pas en joindre un autre par son nom. Sur un réseau créé avec `docker network create`, Docker fournit un DNS qui traduit les noms en adresses IP.

```powershell
docker network create tpnet
docker run -d --name a2 --network tpnet alpine:3.20 sleep 3600
docker run --rm --network tpnet alpine:3.20 ping -c 2 a2
docker rm -f a2
docker network rm tpnet
```

![Ping par le nom](captures/reseau.png)

## 4. `monapp` reliée à Redis (version 3.0)

```
                        réseau backnet
curl :8080  ──>  web (monapp:3.0)  ──>  redis  ──>  volume redis-data
```

Construire et lancer :

```powershell
cd compteur
docker build -t monapp:3.0 .
docker network create backnet
docker volume create redis-data
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
docker run -d --name web --network backnet -p 8080:5000 -e REDIS_HOST=redis monapp:3.0
curl.exe http://localhost:8080
curl.exe http://localhost:8080
```

Vérifier que le compteur est conservé quand la base est supprimée puis recréée :

```powershell
docker rm -f redis
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
curl.exe http://localhost:8080
```

- L'application trouve la base grâce à la variable `REDIS_HOST=redis` et au DNS du réseau `backnet`.
- Les données sont dans le volume `redis-data`, qui n'est pas supprimé avec le conteneur.
- Le port de Redis n'est pas publié : seuls les conteneurs du réseau `backnet` peuvent joindre la base.

![Compteur conservé dans Redis](captures/redis.png)

Nettoyage :

```powershell
docker rm -f web redis
docker network rm backnet
docker volume rm redis-data
cd ..
```

---

# Bonus : `monapp` avec Docker Swarm

Le fichier `compteur/docker-stack.yml` décrit toute l'application : `monapp`, Redis, le réseau et le volume.

Si les conteneurs `web` et `redis` de l'atelier 2 tournent encore, les supprimer d'abord avec `docker rm -f web redis`.

```powershell
cd compteur
docker swarm init
docker stack deploy -c docker-stack.yml monapp
docker service ls
1..6 | ForEach-Object { curl.exe -s http://localhost:8080 }
```

![3 copies de monapp](captures/swarm.png)

## Mes choix

- **3 copies de `web`** : l'application reste disponible si une copie tombe, et Swarm répartit les visites.
- **1 seule copie de Redis** : elle garde le compteur commun. Plusieurs copies indépendantes auraient chacune leur propre compteur.
- **Redis placé sur un nœud manager** : son volume est local à une machine. Avec un seul manager, Redis retrouve toujours ses données.
- **Image sur Docker Hub** (`rimameddeb/monapp:3.0`) : chaque machine du cluster peut la télécharger.
- **Réseau `overlay`** : il peut relier des conteneurs placés sur plusieurs machines.
- **Mise à jour une copie à la fois** (`parallelism: 1`) : les autres copies continuent de répondre.

## Test de panne

```powershell
docker rm -f (docker ps -q --filter name=monapp_web | Select-Object -First 1)
docker service ps monapp_web
1..3 | ForEach-Object { curl.exe -s http://localhost:8080 }
```

Swarm a remplacé la copie supprimée, et le compteur a continué :

![Copie remplacée](captures/swarm-panne.png)

**Limite :** le test est fait sur une seule machine. Si elle s'arrête, tout s'arrête.

Nettoyage :

```powershell
docker stack rm monapp
docker swarm leave --force
cd ..
```