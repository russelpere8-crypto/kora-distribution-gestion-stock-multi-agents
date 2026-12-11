# Kora Distribution — Système intelligent de gestion de stock multi-agents

**Automatiser la gestion des stocks grâce à une équipe d'agents IA spécialisés.**

![Statut](https://img.shields.io/badge/Projet-Portfolio-blue)
![Automatisation](https://img.shields.io/badge/Automatisation-n8n-orange)
![Base de données](https://img.shields.io/badge/Base%20de%20données-PostgreSQL-blue)
![IA](https://img.shields.io/badge/IA-Agents%20spécialisés-purple)
![Conteneurisation](https://img.shields.io/badge/Environnement-Docker-blue)

## Présentation du projet

**Kora Distribution** est un projet de conception et de réalisation d'un système intelligent de gestion de stock reposant sur une architecture multi-agents.

L'objectif est de permettre à un responsable de stock d'interagir avec son système en langage naturel, directement depuis Telegram, afin de consulter les stocks, détecter les risques de rupture, préparer les commandes fournisseurs et analyser les ventes.

Le système s'appuie sur plusieurs agents IA spécialisés, orchestrés par n8n et connectés à une base de données PostgreSQL.

Une attention particulière est accordée à la fiabilité des données, à la sécurité des opérations et à la validation humaine avant toute action sensible.

## Problématique métier

Dans une entreprise de distribution, la gestion des stocks implique plusieurs tâches répétitives et parfois complexes :

- Suivre les quantités disponibles.
- Identifier les produits nécessitant un réapprovisionnement.
- Anticiper les risques de rupture.
- Préparer les commandes auprès des fournisseurs.
- Contrôler les mouvements de stock.
- Analyser les ventes et les marges commerciales.

Kora Distribution vise à centraliser et automatiser ces opérations au moyen d'une équipe d'agents IA spécialisés, tout en conservant le responsable humain dans le processus de décision.

## Architecture multi-agents

Le système repose sur un superviseur central qui analyse les demandes et les transmet aux agents spécialisés.

### Les cinq agents IA

| Agent | Responsabilité |
|---|---|
| Superviseur | Comprend les demandes, choisit les agents à solliciter et synthétise leurs réponses. |
| Gestion des stocks | Consulte les stocks et prépare les mouvements d'entrée et de sortie. |
| Alertes et prévisions | Identifie les stocks sous seuil et estime les risques de rupture. |
| Approvisionnement | Calcule les quantités à commander et prépare les commandes fournisseurs. |
| Reporting | Produit les statistiques de ventes, le chiffre d'affaires et les marges. |

## Fonctionnalités développées

### 1. Interface conversationnelle
- Interaction avec le système depuis Telegram.
- Compréhension des demandes formulées en langage naturel.
- Orientation des demandes vers les agents spécialisés.

### 2. Gestion des stocks
- Consultation des produits et des quantités disponibles.
- Identification des produits sous leur seuil d'alerte.
- Préparation des mouvements d'entrée et de sortie.
- Demande de confirmation avant l'enregistrement d'un mouvement.

### 3. Surveillance et prévision des ruptures
- Détection automatique des produits sous seuil.
- Analyse de la consommation sur les 30 derniers jours.
- Estimation du nombre de jours de stock restants.
- Comparaison avec le délai fournisseur et une marge de sécurité de trois jours.
- Transmission des alertes sur Telegram.

### 4. Approvisionnement fournisseurs
- Calcul des quantités nécessaires à partir du stock actuel et du stock cible.
- Regroupement des besoins par fournisseur.
- Préparation des commandes.
- Validation humaine avant l'envoi des commandes.

### 5. Reporting commercial
- Analyse des ventes sur une période définie.
- Statistiques par produit et classement des ventes.
- Calcul du chiffre d'affaires.
- Calcul de la marge brute.
- Classement selon les quantités vendues ou le chiffre d'affaires.

### 6. Importation de mouvements CSV
- Importation d'un fichier CSV transmis via Telegram.
- Analyse des lignes importées.
- Présentation des données avant validation.
- Enregistrement des mouvements après confirmation.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| n8n | Orchestration des workflows et des agents IA |
| PostgreSQL | Stockage centralisé des données |
| Docker | Conteneurisation des services |
| Telegram | Interface conversationnelle |
| Groq | Fourniture du modèle de langage |
| SQL | Requêtes, calculs et analyses métier |

## Modèle de données

La base PostgreSQL s'appuie sur six tables principales :

| Table | Rôle |
|---|---|
| `fournisseurs` | Informations sur les fournisseurs |
| `produits` | Référentiel des produits et niveaux de stock |
| `mouvements` | Historique des entrées et sorties |
| `commandes` | Informations sur les commandes fournisseurs |
| `lignes_commande` | Détail des produits commandés |
| `journal` | Structure de suivi des événements et opérations |

Les relations entre ces tables permettent de suivre les produits, leurs fournisseurs, les mouvements de stock et les commandes.

## Sécurité et validation humaine

La sécurité des opérations constitue un principe important de l'architecture.

- Séparation des rôles de lecture et d'écriture dans PostgreSQL.
- Utilisation d'un compte en lecture seule pour les consultations.
- Utilisation d'un rôle dédié aux opérations autorisées.
- Encadrement des modifications de stock par une fonction contrôlée.
- Confirmation humaine avant les mouvements sensibles et l'envoi des commandes.
- Absence d'accès direct à la base de données pour l'agent superviseur.

L'objectif est de conserver la maîtrise des opérations tout en bénéficiant de l'automatisation.

## Environnement technique

Le projet a été développé dans un environnement local reposant sur Docker Desktop, avec des conteneurs dédiés à n8n et PostgreSQL.

Les workflows communiquent avec la base de données afin de récupérer les informations nécessaires aux agents et d'exécuter les opérations autorisées.

## État d'avancement

Les fonctionnalités centrales de consultation, de gestion des mouvements, de surveillance des stocks, de préparation des commandes et de reporting commercial ont été développées et testées.

L'importation CSV et l'envoi de commandes après validation ont également fait l'objet de tests.

Certaines fonctionnalités complémentaires prévues dans le cahier des charges, notamment la réception complète des commandes, le rapport hebdomadaire consolidé et la traçabilité complète des opérations, restent à finaliser ou à vérifier.

## Compétences mises en œuvre

Ce projet m'a permis de travailler sur plusieurs domaines :

- Conception d'une architecture multi-agents.
- Orchestration de workflows d'automatisation avec n8n.
- Intégration de modèles de langage.
- Modélisation relationnelle et administration PostgreSQL.
- Écriture de requêtes SQL pour les analyses métier.
- Gestion des accès et sécurisation des opérations.
- Conteneurisation avec Docker.
- Intégration d'une interface conversationnelle Telegram.
- Conception de processus avec validation humaine.

## Pistes d'amélioration

- Finalisation du processus de réception des commandes.
- Mise en place du rapport hebdomadaire consolidé.
- Finalisation et vérification du journal d'activité.
- Ajout de tests automatisés.
- Amélioration du suivi des performances des agents.

## Auteur

Projet personnel de conception et de développement réalisé dans le cadre de mon parcours de montée en compétences en automatisation, bases de données et intelligence artificielle.

**Kora Distribution — Une équipe d'agents IA au service de la gestion des stocks.**
### Agent Superviseur (SUPERVISOR)

![Agent Superviseur](Kora-Distribution%20-%20image/SUPERVISOR.PNG)

### Capture

![Agent Superviseur](Kora-Distribution%20-%20image/PURCHASES.PNG)

![Agent Superviseur](Kora-Distribution%20-%20image/INVENTORY.PNG)

![Agent Superviseur](Kora-Distribution%20-%20image/chiffre_d%20affaire.PNG)

![Agent Superviseur](Kora-Distribution%20-%20image/envoie_commande.PNG)

![Agent Superviseur](Kora-Distribution%20-%20image/test_import.PNG)
