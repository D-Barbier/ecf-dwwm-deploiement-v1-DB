# MICRO API

- Version : 1.3.17
- Auteur: Marcel Dubizou, Katniss Everdeen, Damien BARBIER

## Description des fonctionnalités

MICRO API permet de récupérer l'intégralité des données d'un tableau ou un élément par son identifiant via l'URL.

### Fonctionnalités principales

- Affichage de tous les éléments du tableau : Affiche l'id, le nom et le statut de tous les éléments du tableau.

- Affichage d'un élément du tableau : Affiche l'id, le nom et le statut d'un seul élément du tableau via son ID mis dans l'URL.


## Stack Technique

* **Frontend :** JSON
* **Backend :** PHP 8.4
 
## Environnement d'exécution

Ce projet nécessite un environnement compatible avec les spécifications suivantes :

* **Serveur :** Apache 2.4
* **PHP :** 8.4 

<div style="page-break-after:always;"></div>

## Installation & Démarrage

Pour ce projet clonez ce dépôt : `git clone https://github.com/D-Barbier/ecf-dwwm-deploiement-v1-DB` et ouvrer un terminal.

### Option 1 : Via Docker (Recommandé)

Ce projet est entièrement conteneurisé. Assurez-vous d'avoir Docker installé sur votre machine.

1. Le terminal ouvert faites les commandes ci-dessous
 1. docker build -t micro_api . (permet de créer une image nommée micro_api sur docker à partir du Dockerfile)
 2. docker run -d -it -p 80:80 --name container_micro_api micro_api (permet de créer et demarrer un containeur nommé container_micro_api à partir de l'image micro_api)
3. http://localhost Pour afficher tous les éléments
4. http://localhost/?id=1 Pour afficher 1 seul élément (id valides = 1 ou 2 ou 3)

### Option 2 : Installation manuelle 


1. Le terminal ouvert faite les commandes ci-dessous
2. cd ./src
3. php -S localhost:80
4. http://localhost Pour afficher tous les éléments
5. http://localhost/?id=1 Pour afficher 1 seul élément (id valides = 1 ou 2 ou 3)


## Erreurs d'installation

Le port de la machine est déjà utilisé.
Solution à l'adresse suivante : `https://forums.waytolearnx.com/t/comment-fermer-un-port-avec-cmd-sous-windows/2576/2`

