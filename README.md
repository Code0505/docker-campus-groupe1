# Docker Campus – Groupe 1

## Présentation

Projet réalisé dans le cadre du cours de virtualisation, conteneurisation et Cloud Computing – INGE4 SRT.

L'objectif est de déployer une infrastructure de portail de campus basée sur Docker et Docker Compose, avec un reverse proxy Nginx, un mécanisme de répartition de charge, une base de données MariaDB et une interface d'administration Adminer.

## Architecture

L'infrastructure comprend cinq services :

| Service | Rôle |
|---|---|
| gateway | Reverse proxy Nginx et load balancing |
| web-a | Première instance du portail |
| web-b | Deuxième instance du portail |
| db | Base de données MariaDB |
| adminer | Interface web d'administration de la base |

### Réseaux Docker

- `web_net` : communication entre le gateway et les deux serveurs web.
- `admin_net` : communication entre le gateway et Adminer.
- `data_net` : communication entre Adminer et MariaDB.

La base de données utilise un volume Docker nommé `db_data` pour assurer la persistance des données.

## Prérequis

- Docker Engine
- Docker Compose (plugin `docker compose`)
- Git

## Installation

Cloner le dépôt :

```bash
git clone https://github.com/Code0505/docker-campus-groupe1
cd docker-campus-groupe1
```

Créer le fichier d'environnement :

```bash
cp .env.example .env
chmod 600 .env
```

Modifier les mots de passe dans `.env` avant le démarrage.

Construire et démarrer les services :

```bash
docker compose up -d --build
```

Vérifier leur état :

```bash
docker compose ps
```

## Accès aux services

| Service | Adresse |
|---|---|
| Portail du campus | http://localhost:8080 |
| Santé du reverse proxy | http://localhost:8080/sante |
| Adminer | http://db.localhost:8080 |

Pour accéder à Adminer depuis un navigateur, ajouter cette entrée au fichier `/etc/hosts` sur Linux :

```text
127.0.0.1 db.localhost
```

Dans Adminer, utiliser les paramètres suivants :

- Système : MySQL
- Serveur : `db`
- Utilisateur : valeur de `MARIADB_USER` dans `.env`
- Mot de passe : valeur de `MARIADB_PASSWORD` dans `.env`
- Base de données : valeur de `MARIADB_DATABASE` dans `.env`

## Reverse proxy et répartition de charge

Le service `gateway` utilise Nginx pour :

- Recevoir les requêtes HTTP sur le port 8080 de la machine hôte.
- Transmettre les requêtes du portail vers `web-a` et `web-b`.
- Répartir les requêtes entre les deux instances avec l'équilibrage round-robin par défaut de Nginx.
- Transmettre les requêtes destinées à `db.localhost` vers Adminer.
- Enregistrer les informations de requêtes et de serveurs upstream dans les logs.
- Exposer un endpoint de santé à `/sante`.

Le portail affiche également l'identifiant du conteneur qui répond grâce à l'en-tête HTTP `X-Served-By` et à SSI.

## Tests

Vérifier l'état des conteneurs :

```bash
docker compose ps
```

Tester l'endpoint de santé :

```bash
curl -i http://localhost:8080/sante
```

Tester la répartition de charge :

```bash
for i in $(seq 1 6); do
  curl -s -I http://localhost:8080/ | grep -i X-Served-By
done
```

Tester Adminer :

```bash
curl -I -H "Host: db.localhost" http://localhost:8080/
```

Consulter les logs :

```bash
docker compose logs -f
```

Consulter les logs du reverse proxy :

```bash
docker compose logs gateway
```

## Arrêt de l'infrastructure

Arrêter les conteneurs sans supprimer les données :

```bash
docker compose down
```

Pour supprimer également les volumes et les données persistantes :

```bash
docker compose down -v
```

**Attention :** cette dernière commande supprime les données de MariaDB.

## Sécurité

- Le fichier `.env` contient les paramètres sensibles et ne doit pas être publié.
- Le fichier `.env.example` fournit uniquement des valeurs d'exemple.
- Le port du gateway est exposé sur `127.0.0.1:8080`, donc accessible uniquement depuis la machine hôte.

## Technologies utilisées

- Docker
- Docker Compose
- Nginx 1.28 Alpine
- MariaDB 11
- Adminer
- HTML / CSS

