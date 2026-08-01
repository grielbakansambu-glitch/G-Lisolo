# 08 - Architecture Logicielle et Organisation du Projet : G-Lisolo

> **Document :** Architecture, Arborescence et Conventions techniques
> **Version :** 1.0 (Version Finale Archivée)
> **Statut :** Validé 
> **Dernière mise à jour :** 01 août 2026

---

## 1. Introduction

Ce document définit l'architecture logicielle globale de la plateforme **G-Lisolo**. Il intègre les structures applicatives affinées (côté client Flutter et serveur PHP), les conventions de développement, la normalisation des échanges API ainsi que les perspectives d'évolutions techniques pour guider l'implémentation du MVP.

---

## 2. Architecture Globale et Principes Directeurs

L'architecture de G-Lisolo repose sur les principes de la **séparation des préoccupations (SoC)** et d'une conception modulaire en couches :

* **Découplage Client/Serveur :** L'application mobile Flutter communique exclusivement avec le backend via une API REST sécurisée par des jetons JWT (JSON Web Tokens).
* **Architecture en Couches (Backend) :** Structuration rigoureuse garantissant testabilité et maintenabilité.
* **Sécurité & Performance :** Hachage des mots de passe (`password_hash`), requêtes préparées PDO, gestion centralisée des exceptions, validation stricte des entrées, contrôle des permissions au niveau des ressources et limitation de la taille/du type des fichiers pour le module de ressources.

---

## 3. Arborescence des Dossiers : Backend (PHP)

```text
g-lisolo-backend/
├── config/
│   ├── database.php        # Connexion PDO MySQL
│   ├── jwt.php             # Configuration JWT
│   └── app.php             # Configuration globale de l'application
├── src/
│   ├── Routes/             # Définition des routes de l'API
│   ├── Controllers/        # Contrôleurs par module (AuthController, GroupController, etc.)
│   ├── Services/           # Logique métier et règles de gestion
│   ├── Repositories/       # Couche d'accès aux données (DAO / Requêtes SQL)
│   ├── Models/             # Entités de données
│   ├── Middlewares/        # Gestion de l'authentification et des rôles (JWT Guard)
│   ├── Exceptions/         # Gestion centralisée des erreurs et exceptions personnalisées
│   └── Helpers/            # Fonctions utilitaires transverses
├── storage/
│   ├── uploads/            # Stockage physique des fichiers partagés
│   ├── logs/               # Journaux d'erreurs et d'activité
│   └── cache/              # Fichiers de cache temporaires
├── public/
│   └── index.php           # Point d'entrée unique de l'API (Front Controller)
├── tests/                  # Scripts de tests unitaires et fonctionnels
├── .env                    # Variables d'environnement (DB credentials, secrets)
├── composer.json           # Dépendances PHP
└── README.md

```

---

## 4. Arborescence des Dossiers : Client Mobile (Flutter)

```text
g_lisolo_mobile/
├── android/ /ios/ /web/    # Fichiers natifs de la plateforme
├── assets/
│   ├── images/             # Illustrations et logos
│   ├── icons/              # Icônes de l'application
│   ├── fonts/              # Typographies personnalisées
│   └── animations/         # Fichiers Lottie ou animations d'interface
├── lib/
│   ├── core/
│   │   ├── constants/      # URLs d'API, couleurs, styles globaux
│   │   ├── config/         # Configurations d'environnements (dev, test, production)
│   │   ├── network/        # Client HTTP (Dio/http) et interceptors JWT
│   │   └── utils/          # Fonctions utilitaires et formatage
│   ├── features/
│   │   ├── auth/           # Module Authentification (Vues, ViewModel/Bloc, Repositories)
│   │   ├── workspace/      # Module Espaces et Groupes de travail
│   │   ├── communication/  # Module Messagerie et Annonces
│   │   ├── resources/      # Module Partage et téléchargement de documents
│   │   └── notifications/  # Module de gestion des notifications (évolutions)
│   ├── app.dart            # Configuration globale de l'application
│   └── main.dart           # Point d'entrée de l'application Flutter
├── test/                   # Tests unitaires et de widgets Flutter
├── pubspec.yaml            # Dépendances et déclaration des assets
└── README.md

```

---

## 5. Flux Techniques et Normalisation des Réponses API

### 5.1. Cycle d'une Requête HTTP sécurisée

1. **Flutter** (Émission de la requête HTTP)
$\downarrow$
2. **API REST** (`public/index.php`)
$\downarrow$
3. **Middleware JWT** (Vérification du jeton et des habilitations)
$\downarrow$
4. **Controller** (Routage de la requête validée)
$\downarrow$
5. **Service métier** (Application des règles de gestion et validation stricte des entrées)
$\downarrow$
6. **Repository** (Exécution des requêtes SQL)
$\downarrow$
7. **MySQL / Storage** (Persistance des données et gestion physique des fichiers)

### 5.2. Format des Réponses JSON Normalisées

* **Succès (`200 OK`, `201 Created`) :**
```json
{
  "success": true,
  "message": "Opération réussie",
  "data": { ... }
}

```


* **Erreur (`400 Bad Request`, `401 Unauthorized`, `500 Internal Error`) :**
```json
{
  "success": false,
  "message": "Description de l'erreur",
  "errors": [ ... ]
}

```



---

## 6. Conventions de Développement

* **Nommage (PHP) :** camelCase pour les méthodes/variables, PascalCase pour les classes, respect des normes PSR-12.
* **Nommage (Flutter/Dart) :** camelCase pour les variables/fonctions, PascalCase pour les classes/widgets, snake_case pour les fichiers.
* **Sécurité :** Utilisation exclusive de `password_hash()` pour la sécurisation des mots de passe en base de données, requêtes préparées PDO pour contrer les injections SQL, validation stricte des entrées utilisateurs, contrôle granulaire des permissions par ressource, et restrictions strictes sur la taille ainsi que les types de fichiers autorisés.

---

## 7. Évolutions Prévues (Roadmap Architecturale)

L'architecture est dimensionnée pour intégrer sans rupture structurelle les fonctionnalités post-MVP suivantes :

* Notifications Push en temps réel.
* Journal d'audit (Logs de sécurité avancés).
* Recherche globale indexée.
* API publique pour intégrations tierces.
* Synchronisation hors-ligne pour la résilience réseau.
* Modules d'intelligence artificielle optionnels.

---

## 8. Utilisation de ce Document

Ce document validé en **Version 1.0** constitue la référence architecturale officielle de G-Lisolo. Il sert de base directe pour ouvrir la neuvième étape du référentiel : **`09 - Base de données.md`** (modèle relationnel, dictionnaire de données et schéma MySQL).