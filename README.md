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
* **Envoi d'e-mails (Gmail OAuth2) :** 
  * Créez un nouveau credential de type *Gmail OAuth2 API*.
  * Vous aurez besoin d'un projet sur la [Console Google Cloud](https://console.cloud.google.com/) avec l'API Gmail activée.
  * Générez des identifiants OAuth 2.0 (*Client ID* et *Client Secret*) en veillant à ajouter l'URL de redirection de votre instance n8n dans la liste des origines autorisées sur Google Cloud.
  * Dans n8n, renseignez le *Client ID* et le *Client Secret*, puis cliquez sur le bouton d'authentification (Sign in with Google) pour autoriser l'accès et générer le token.

> ⚠️ **Note de déploiement :** Une fois que tous ces *Credentials* sont créés, retournez sur votre workflow `Newsletter_Generator`, double-cliquez sur chaque nœud nécessitant une connexion (MongoDB, Groq, Gmail) et sélectionnez la bonne clé dans la liste déroulante. Vous pouvez alors passer le workflow en statut **Active**.

## Workflow Persona
Le workflow **Persona** est un système d'automatisation intelligente basé sur [n8n](https://n8n.io) et l'intelligence artificielle. Il agit comme un pare-feu conversationnel capable de gérer l'inscription, l'authentification et la gestion de compte utilisateur, tout en garantissant la sécurité des interactions.

## Workflow Newsletter_Generator
Le workflow **Newsletter_Generator** est un système de curation automatisée basé sur [n8n](https://n8n.io) et l'intelligence artificielle. Il agit comme un éditeur de contenu personnalisé capable de filtrer sémantiquement des articles, de générer une newsletter HTML dynamique et de l'expédier, tout en garantissant la pertinence des thématiques ciblées. L'agrégateur fonctionne.

## Workflow Get_Actuality
Le workflow **Get_Actuality** est un pipeline de collecte de données automatisé basé sur [n8n](https://n8n.io). Il agit comme un agrégateur d'actualités en temps réel capable d'extraire, de normaliser et de stocker temporairement les flux RSS de divers médias, tout en garantissant la fraîcheur constante des informations grâce à un cycle continu de nettoyage de la base de données.

## Workflow Reset_hasReceivedToday
Le workflow **Reset_hasReceivedToday** est un processus de maintenance automatisé basé sur [n8n](https://n8n.io). Il agit comme un gestionnaire de base de données en arrière-plan capable d'identifier les utilisateurs ayant reçu leur newsletter et de réinitialiser leur statut d'expédition quotidien, tout en garantissant que la file d'attente de distribution est prête pour le cycle du lendemain.


## Schéma de la Base de Données (MongoDB)

Afin de garantir la cohérence des informations et d'éviter les erreurs lors de l'exécution des workflows, la collection `users` (ou `users_test`) repose sur un schéma de validation strict côté base de données (BSON Schema). Il permet de sécuriser le format des emails, de contrôler les heures d'envoi et de normaliser les statuts des utilisateurs.

Voici la structure des documents attendue pour chaque profil utilisateur :

| Champ | Type BSON | Statut | Description & Règles de validation |
| :--- | :--- | :--- | :--- |
| **`email`** | `string` | **Requis** | Adresse e-mail de l'utilisateur. Validée strictement par une expression régulière (Regex). |
| **`frequency`** | `string` | **Requis** | Heure d'envoi souhaitée de la newsletter. Doit respecter le format strict `HH:MM` (ex: 08:30). |
| **`status`** | `enum` | **Requis** | État du compte utilisateur. Limité aux valeurs : `pending`, `validated`, ou `blocked`. |
| **`newsletter_status`** | `enum` | **Requis** | État de l'abonnement. Limité aux valeurs : `activated` ou `disabled`. |
| **`hasReceivedToday`** | `bool` | **Requis** | File d'attente : géré automatiquement par n8n pour éviter les doublons d'envoi (`true` après envoi, `false` à minuit). |
| **`interests`** | `array` | Optionnel | Tableau contenant la liste des centres d'intérêt de l'utilisateur (peut être vide). |
| **`lastSentAt`** | `date` | Optionnel | Date et heure exactes du dernier envoi réussi (utile pour le débogage technique). |
| **`timestamp`** | `date` | Optionnel | Date de création du profil (générée automatiquement lors de l'insertion). |

> **Note technique :** Ce schéma de validation empêchera toute insertion ou mise à jour (via n8n ou manuellement) si les données ne respectent pas exactement ces critères de format ou de type.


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