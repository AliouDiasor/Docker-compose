## Docker-compose
C'est la suite de notre tp sur docker.

##1. Gestion des Volumes 
L'outil indispensable pour que nos données ne disparaissent pas à l'arrêt du conteneur.

docker volume create mon_vol : Création manuelle d'un espace de stockage.

docker volume inspect mon_vol : Affiche les données et le chemin réel sur le disque.

docker volume ls : Liste tous les volumes.

docker volume rm mon_vol : Supprime un volume spécifique (doit être détaché de tout conteneur).

docker volume prune : Nettoie tous les volumes qui ne sont plus utilisés.

##2. Lancement et Manipulation de Conteneurs
Les commandes de base pour démarrer, arrêter et entrer dans nos machines.

docker run -it alpine sh : Lance Alpine en mode interactif avec un terminal (sh).

docker run -d --name web nginx : Lance Nginx en arrière-plan (Detached).

docker start -ai <nom> : Redémarre un conteneur existant en mode interactif.

docker stop <nom> : Arrête proprement un conteneur.

docker rm -f <nom> : Force la suppression d'un conteneur, même s'il est allumé.

docker ps -a : Affiche tous les conteneurs (actifs et éteints).

##3. Le Réseau 
Comment les conteneurs communiquent entre eux et avec le monde extérieur.

docker network create monreseau : Crée un réseau privé pour nos conteneurs.

--network host : Supprime l'isolation.

--network none : Isolation totale.

-p 8080:80 : Redirection de port (Port 8080 du PC vers Port 80 du conteneur).

##4. Cas Pratique : Base de données (MySQL)
Mise en pratique de tout ce qui précède pour une base de données fonctionnelle.

Lancement complet :

docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=pass -v mysql_data:/var/lib/mysql mysql:8
Accès SQL direct : docker exec -it mysql mysql -u root -p

Commandes SQL utiles :

CREATE DATABASE ma_base;

CREATE TABLE utilisateurs (nom VARCHAR(50));

INSERT INTO utilisateurs VALUES ('Alice');

ALTER TABLE utilisateurs ADD age INT;

##5. Création d'Images (Dockerfile)
Le processus pour emballer notre propre application.
Le fichier Dockerfile (sans extension) :
DockerfileFROM alpine:latest
CMD ["echo", "bonjourno"]
docker build -t mon-app
Construit l'image à partir du Dockerfile présent dans le dossier actuel
docker run mon-app : Exécute l'image que vous venez de créer.

##6. Maintenance et Nettoyage Rapide Pour garder votre système propre et éviter de saturer votre disque.C
docker system prune  Supprime conteneurs arrêtés, réseaux inutilisés et images orphelines.
docker system prune -a --volumes  L'option devastatives : Supprime tout (images, volumes, cache) sauf ce qui tourne.
docker logs <nom>  Affiche ce qui se passe à l'intérieur du conteneur (très utile pour débugger).
