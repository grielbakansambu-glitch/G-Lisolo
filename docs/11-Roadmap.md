# 11 - Plan d'Implémentation du MVP et Organisation du Développement : G-Lisolo

> **Document :** Feuille de Route, Sprints et Organisation du Code Source
> **Version :** 1.0 (Version Finale Archivée)
> **Statut :** Validé 
> **Dernière mise à jour :** 01 août 2026

---

## 1. Introduction et Objectifs

Ce document constitue la onzième et dernière étape du référentiel initial du projet **G-Lisolo**. Il traduit l'ensemble de la conception validée (de la vision jusqu'aux spécifications de l'API REST) en un plan d'action opérationnel, structuré et chronologique. Il définit l'organisation de l'espace de travail, la stratégie de version de code, l'environnement technique, le découpage par sprints ainsi que les critères de validation pour aboutir à la première version opérationnelle du MVP.

---

## 2. Structure Organisationnelle du Projet (Workspace)

Pour garantir une maintenabilité et une propreté dès le premier commit, l'arborescence du dépôt Git est organisée de la manière suivante :

```text
g-lisolo/
├── backend/
│   ├── public/              # Point d'entrée unique (index.php, routing)
│   ├── src/                 # Code source PHP (Controllers, Services, Repositories, Middlewares)
│   ├── config/              # Fichiers de configuration (Base de données, JWT, etc.)
│   ├── database/            # Scripts SQL d'initialisation et migrations
│   └── storage/             # Stockage physique sécurisé des fichiers partagés
│
├── mobile/                  # Application client Flutter
│   ├── lib/
│   │   ├── core/            # Couche réseau (Dio/HTTP), intercepteurs, thèmes
│   │   ├── features/        # Organisation modulaire (auth, spaces, messages, documents)
│   │   └── main.dart        # Point d'entrée de l'application
│   └── pubspec.yaml
│
├── documentation/           # Référentiel technique complet (01 à 11)
│   ├── 01-Vision.md
│   ├── 02-Cahier-des-charges.md
│   ├── 03-Etude-des-besoins.md
│   ├── 04-Personas.md
│   ├── 05-User-Stories.md
│   ├── 06-Cas-utilisation.md
│   ├── 07-UML.md
│   ├── 08-Architecture.md
│   ├── 09-Base-de-donnees.md
│   ├── 10-API-REST.md
│   └── 11-Implementation-MVP.md
│
└── tests/                   # Jeux de données, scripts de tests unitaires et d'intégration

```

---

## 3. Stratégie Git et Gouvernance du Code

Le développement suit une organisation Git rigoureuse basée sur les branches :

* **`main` :** Version stable prête au déploiement en production académique.
* **`develop` :** Branche principale d'intégration pour les fonctionnalités en cours de test.
* **`feature/*` :** Développement des nouvelles fonctionnalités (ex: `feature/authentication`, `feature/chat-module`).
* **`fix/*` :** Correction des anomalies et bugs (ex: `fix/upload-security`).
* **`release/*` :** Phase de préparation des versions avant fusion sur `main`.

---

## 4. Environnement Technique

* **Backend :**
* PHP 8+
* MySQL 8 / MariaDB
* Composer (Gestionnaire de dépendances)
* PDO (Connexion base de données)
* JWT (Sécurisation des sessions)


* **Mobile :**
* Flutter 3+
* Dart
* Dio HTTP Client


* **Outillage de Développement :**
* Git / GitHub
* VS Code / Android Studio
* Postman (Tests et validation des endpoints API)



---

## 5. Répartition des Responsabilités Techniques

* **Backend PHP :** Conception de l'API REST, sécurité JWT, gestion de la base de données et logique métier.
* **Mobile Flutter :** Interfaces utilisateur, gestion de l'état de l'application, communication réseau asynchrone et stockage local sécurisé.
* **Base de données :** Modèle relationnel, scripts de migration et optimisation des index SQL.
* **Tests :** Validation unitaire, tests des endpoints API et vérification fonctionnelle des parcours utilisateurs.

---

## 6. Découpage en Sprints (Feuille de Route MVP)

| Sprint | Durée Estimée | Objectif Principal |
| --- | --- | --- |
| **Sprint 0** | 1 semaine | Initialisation du projet, structuration de l'espace de travail et configuration Git. |
| **Sprint 1** | 2 semaines | Exécution du script SQL, mise en place de la connexion PDO et structuration du backend PHP. |
| **Sprint 2** | 2 semaines | Implémentation du module d'authentification (`/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`) et liaison Flutter. |
| **Sprint 3** | 2 semaines | Développement des routes et interfaces de gestion des espaces et groupes de travail. |
| **Sprint 4** | 3 semaines | Implémentation de la messagerie collaborative (API d'envoi, pagination et interface de chat mobile). |
| **Sprint 5** | 2 semaines | Développement du module de gestion documentaire (téléversement `multipart`, vérification MIME et téléchargement). |
| **Sprint 6** | 2 semaines | Intégration globale, tests d'intégration End-to-End, correction des anomalies et release de la première version mobile MVP (APK Android et préparation iOS selon l'environnement disponible). |

---

## 7. Critères d'Acceptation du MVP

Le MVP de G-Lisolo sera considéré comme validé et prêt à l'usage lorsque les conditions suivantes seront remplies :

* ✅ Un utilisateur peut créer un compte et s'authentifier de manière sécurisée via JWT.
* ✅ Les sessions disposent d'une gestion par jetons d'accès et de rafraîchissement avec déconnexion serveur.
* ✅ Un étudiant peut rejoindre un espace académique et intégrer un sous-groupe de travail.
* ✅ Les membres d'un groupe peuvent échanger des messages textuels avec consultation de l'historique paginé.
* ✅ Les enseignants peuvent publier des annonces officielles ciblées.
* ✅ Les utilisateurs peuvent téléverser et partager des documents dans la limite des quotas et formats autorisés (10 MB max, types validés).
* ✅ Les données sont persistées de manière intègre et relationnelle en base de données MySQL.
* ✅ L'application mobile Flutter communique de manière fluide avec l'API REST sans erreur critique.

---

## 8. Évolutions Post-MVP

Pour garantir la vision à long terme du projet, les axes suivants sont réservés pour les versions futures :

* Notifications push via Firebase Cloud Messaging (FCM).
* Intégration de WebSockets pour une messagerie instantanée en temps réel.
* Version Web Progressive (PWA) de la plateforme.
* Tableau de bord d'administration global et statistiques académiques avancées.
* Mode hors-ligne avec synchronisation locale différée.

---

## 9. État du Projet

Le référentiel initial de conception de G-Lisolo est officiellement terminé et archivé.

**Statut global :**

* ✅ Vision définie
* ✅ Besoins analysés
* ✅ Architecture validée
* ✅ Modèle UML établi
* ✅ Base de données conçue
* ✅ Contrats API définis
* ✅ Plan MVP établi

---

## 10. Utilisation de ce Document

Ce plan d'implémentation sert de guide de pilotage opérationnel définitif. Il permet de passer immédiatement de la phase conceptuelle à la phase de codage effectif, tout en garantissant la cohérence avec l'ensemble du référentiel G-Lisolo.