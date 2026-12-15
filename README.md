# Moodtape – Base de données

Base de données MySQL 8 pour **Moodtape**, une start-up où l'on choisit une playlist par mood (Study, Gym, Chill, Road trip, Party) plutôt qu'un seul morceau.

Tout se fait dans le terminal, dans un conteneur Docker. Aucune interface graphique (phpMyAdmin, Adminer, Workbench) n'est utilisée.

## Structure de la base

### Version 1 : relation 1:N

Une playlist contient plusieurs morceaux, et chaque morceau appartient à une seule playlist.

- `playlists` : `id` (clé primaire), `name`, `creator`, `mood`, `is_public`, `created_at`
- `morceaux` : `id` (clé primaire), `title`, `artist`, `genre`, `duration_seconds`, `release_year`, `listen_count`, `added_at`, `playlist_id` (clé étrangère vers `playlists.id`, `ON DELETE CASCADE`)

### Version 2 (bonus) : relation N:N

Un morceau peut appartenir à plusieurs playlists. La relation N:N est représentée par une table de jonction :

- `playlists` : `id` (clé primaire), `name`, `creator`, `mood`, `is_public`, `created_at`
- `morceaux` : `id` (clé primaire), `title`, `artist`, `genre`, `duration_seconds`, `release_year`, `listen_count`, `added_at` (sans `playlist_id`)
- `playlist_morceaux` : `playlist_id` (clé étrangère vers `playlists.id`), `morceau_id` (clé étrangère vers `morceaux.id`), clé primaire composée de `(playlist_id, morceau_id)`

La table `playlist_morceaux` relie les deux tables à partir de l'`id` de chacune. Elle transforme la relation N:N en deux relations 1:N : une playlist a plusieurs lignes dans `playlist_morceaux`, et un morceau aussi.

## Lancer le conteneur

```bash
docker run --name moodtape-db \
  -e MYSQL_ROOT_PASSWORD=root \
  -p 3307:3306 \
  -d mysql:8.0

docker ps
```

## Se connecter à MySQL

```bash
docker exec -it moodtape-db mysql -u root -p
```

Mot de passe : `root`.

Dans le client MySQL :

```sql
SHOW DATABASES;
CREATE DATABASE moodtape;
USE moodtape;
```

## Ordre d'exécution des scripts

Les scripts sont exécutés depuis le terminal, dans l'ordre suivant, sur une base vide :

1. `schema.sql` : création des tables
2. `seed.sql` : insertion des playlists et des morceaux
3. `crud.sql` : INSERT, UPDATE et DELETE, chacun précédé d'un SELECT de vérification
4. `queries.sql` : requêtes des niveaux 1 à 5
5. `bonus_jointures.sql` : requêtes avec jointures

Exemple d'exécution d'un script depuis le terminal :

```bash
docker exec -i moodtape-db mysql -u root -proot moodtape < schema.sql
```

## ERD

- **ERD 1** : relation 1:N entre `playlists` et `morceaux`, avec `playlist_id` dans `morceaux`.
- **ERD 2** : relation N:N entre `playlists` et `morceaux`, avec la table de jonction `playlist_morceaux`.

## Captures

Les captures des commandes et des résultats sont dans le dossier `captures/`.hello
