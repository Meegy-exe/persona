# Projet Persona - Guide de Déploiement Local

## Équipe AutoMind

* [Vincent Lesniak](https://github.com/VincentLesniak)
* [Alison Dehaies](https://github.com/meegy-exe)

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

## Workflow Persona
Le workflow **Persona** est un système d'automatisation intelligente basé sur [n8n](https://n8n.io) et l'intelligence artificielle. Il agit comme un pare-feu conversationnel capable de gérer l'inscription, l'authentification et la gestion de compte utilisateur, tout en garantissant la sécurité des interactions.

## Architecture Technique
Le workflow repose sur une architecture modulaire composée de quatre piliers :

* **Sécurité :** Avant toute interaction, chaque requête passe par un `Safeguard_Agent` (LLM). Il agit comme un pare-feu pour bloquer les injections de prompts, les tentatives d'extraction de système et les requêtes malveillantes.
* **Intelligence de Routage :** Un second agent, `Route_Mind`, analyse l'intention naturelle de l'utilisateur (inscription, connexion, aide) pour diriger le flux vers la branche appropriée du workflow.
* **Persistance des données :** Intégration native avec **MongoDB** pour la gestion des utilisateurs et le stockage des préférences (newsletter, centres d'intérêt).
* **Communication :** Utilisation de l'API **Gmail** pour l'envoi sécurisé de codes de validation (PIN) éphémères.

## Fonctionnalités Clés

### 1. Inscription Sécurisée
* **Validation d'email :** Vérification du format et unicité via MongoDB.
* **Double authentification :** Génération et envoi d'un code PIN par email, avec une durée d'expiration stricte (5 min).
* **Onboarding complet :** Collecte des préférences (heure de réception, centres d'intérêt) stockées en base.

### 2. Gestion de compte (Cycle de vie)
* **Authentification :** Accès sécurisé aux espaces utilisateurs via PIN.
* **Paramétrage Newsletter :** Commandes slash (`/reprendre`, `/suspendre`, `/modifier`) permettant une gestion autonome par l'utilisateur.
* **Conformité RGPD :**
    * Visualisation des données personnelles via la commande `/rgpd`.
    * Procédure de suppression irréversible du compte via la command `/suppression` avec confirmation par code PIN.


---

## Stack Technique

| Composant | Technologie |
| :--- | :--- |
| **Orchestration** | n8n |
| **Intelligence Artificielle** | Groq API (Modèle Llama-3.3-70b) |
| **Base de données** | MongoDB Atlas |
| **Messagerie** | Gmail API |

## Documentation
Vous trouverez l'ensemble de la documentation technique et de conformité du projet dans le répertoire `/docs` :

* [Politique de sécurité](https://docs.google.com/document/d/1xTXs6POJBJAkfE17hyzbZ6nCMsAHm3GqkI2dZjogTtM/edit?usp=sharing)
* [Rapport de Sécurité et de Conformité RGPD](https://docs.google.com/document/d/1mIqs3ClzvdJCp5OjGNW7HWhRPDeE6xYkOmqoCZQFd9Q/edit?usp=sharing)
* [Rapport d'Audit de Sécurité - Projet Persona](https://docs.google.com/document/d/1HotZR78mpwtMIoRT_ocoiNUOVLpkM6jI7p7Gq7NvVWo/edit?usp=sharing)