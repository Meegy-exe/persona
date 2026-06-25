# W-AIA-201-LIL-2-1-persona-10

# Projet Persona - Guide de Déploiement Local

## Prérequis
* L'environnement Docker et Docker Compose doivent être installés et fonctionnels sur la machine hôte.

## Démarrage de l'infrastructure
1. Clonez ce dépôt sur votre machine.
2. Ouvrez un terminal à la racine du projet (où se trouve le fichier `docker-compose.yml`).
3. Exécutez la commande suivante :
   `docker-compose up -d`
4. Accédez à l'interface de l'application via votre navigateur à l'adresse : `http://localhost:5678`
5. Lors de la première connexion, initialisez le compte administrateur local.

## Importation et Configuration
Afin de garantir la sécurité du système et de protéger nos données, les identifiants de connexion ont été retirés du fichier d'export du workflow.

1. Allez dans la section **Workflows** de n8n et importez le fichier `persona_workflow.json` fourni.
2. Allez dans la section **Credentials** pour configurer les accès requis par le projet :

* **Base de données (MongoDB Atlas) :** * Créez un nouveau credential de type *MongoDB*.
  * Sélectionnez l'authentification par *Connection String*.
  * Entrez l'URI de connexion suivante pour accéder à l'environnement de test :
    `mongodb+srv://examinateur_n8n:LE_MOT_DE_PASSE_FOURNI@votre-cluster.mongodb.net/persona?retryWrites=true&w=majority`
* **Modèle IA (Groq) :** * Créez un nouveau credential de type *Groq API*.
  * Renseignez votre clé API personnelle pour activer les fonctionnalités de l'agent.