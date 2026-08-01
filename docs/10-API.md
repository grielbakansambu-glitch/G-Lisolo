# 10 - Spécifications de l'API REST et Contrats d'Interface : G-Lisolo

> **Document :** Spécifications des Endpoints, Méthodes et Formats d'Échange
> **Version :** 1.0 (Version Finale Archivée)
> **Statut :** Validé 
> **Dernière mise à jour :** 01 août 2026

---

## 1. Introduction et Objectifs

Ce document constitue la dixième étape du référentiel du projet **G-Lisolo**. Il formalise le contrat d'interface entre l'application mobile client (**Flutter**) et le serveur backend (**API REST PHP**). Il définit de manière exhaustive les points de terminaison (endpoints), les méthodes HTTP associées, les charges utiles (payloads) JSON, les codes de statut HTTP, les règles de validation ainsi que la sécurisation par jetons JWT.

---

## 2. Principes Généraux de l'API

* **Base URL :** `[https://api.g-lisolo.local/v1](https://api.g-lisolo.local/v1)` (en phase de développement : `http://localhost/g-lisolo-backend/public/v1`)
* **Format des Données :** `application/json` pour l'ensemble des requêtes et réponses (à l'exception des uploads de fichiers gérés en `multipart/form-data`).
* **Authentification :** Transmission obligatoire d'un jeton JWT dans l'en-tête HTTP pour toutes les routes protégées :
```http
Authorization: Bearer <JWT_ACCESS_TOKEN>

```


* **Normalisation des Réponses :** Respect strict de la structure normalisée définie à l'étape `08 - Architecture.md` (champs `success`, `message`, `data` ou `errors`).

---

## 3. Versionnement et Architecture API

* **Règle de Versionnement :** L'API applique un versionnage strict par l'URL (`/v1`).
* `/v1` : Version stable pour le MVP et ses correctifs.
* `/v2` : Réservée aux évolutions majeures et ruptures de contrats futures, garantissant la rétrocompatibilité et évitant de casser l'application Flutter existante.



---

## 4. Matrice des Endpoints MVP

| Module | Méthode | Endpoint | Description | Auth Requise |
| --- | --- | --- | --- | --- |
| **Auth** | `POST` | `/auth/register` | Inscription d'un nouvel utilisateur | Non |
| **Auth** | `POST` | `/auth/login` | Connexion et obtention du JWT | Non |
| **Auth** | `POST` | `/auth/refresh` | Renouvellement d'un access token expiré | Non (Refresh Token requis) |
| **Auth** | `POST` | `/auth/logout` | Invalidation de la session / déconnexion | Oui (`Bearer`) |
| **Auth** | `GET` | `/auth/me` | Récupération du profil de l'utilisateur connecté | Oui (`Bearer`) |
| **Auth** | `PUT` | `/auth/profile` | Modification du profil utilisateur | Oui (`Bearer`) |
| **Spaces** | `GET` | `/spaces` | Liste de tous les espaces disponibles | Oui (`Bearer`) |
| **Spaces** | `POST` | `/spaces` | Création d'un espace (Admin/Enseignant) | Oui (`Bearer`) |
| **Groups** | `GET` | `/spaces/{id}/groups` | Liste des groupes de travail d'un espace | Oui (`Bearer`) |
| **Groups** | `POST` | `/work-groups` | Création d'un sous-groupe de travail | Oui (`Bearer`) |
| **Messages** | `GET` | `/work-groups/{id}/messages` | Historique des messages d'un groupe (paginé) | Oui (`Bearer`) |
| **Messages** | `POST` | `/messages` | Envoi d'un message textuel dans un groupe | Oui (`Bearer`) |
| **Announcements** | `GET` | `/announcements` | Consultation du fil des annonces officielles | Oui (`Bearer`) |
| **Announcements** | `POST` | `/announcements` | Publication d'une annonce (Enseignant) | Oui (`Bearer`) |
| **Resources** | `GET` | `/work-groups/{id}/documents` | Liste des documents partagés d'un groupe | Oui (`Bearer`) |
| **Resources** | `POST` | `/documents` | Dépôt et partage d'un fichier (`multipart`) | Oui (`Bearer`) |
| **Resources** | `GET` | `/documents/{id}/download` | Téléchargement physique d'un document | Oui (`Bearer`) |

---

## 5. Spécifications Détaillées des Modules

### 5.1. Module Authentification (`/auth`)

#### **POST /auth/login**

* **Description :** Authentifie un utilisateur via son email et son mot de passe.
* **Payload (JSON) :**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123"
}

```


* **Réponse Succès (`200 OK`) :**
```json
{
  "success": true,
  "message": "Authentification réussie",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "dGhpc19pc19hX3JlZnJlc2hfdG9rZW4=",
    "user": {
      "id": 1,
      "name": "Gabriel Bakansambu",
      "email": "user@example.com",
      "role": "student"
    }
  }
}

```



#### **POST /auth/refresh**

* **Description :** Renouvellement d'un access token expiré à partir d'un refresh token valide.
* **Payload (JSON) :**
```json
{
  "refresh_token": "dGhpc19pc19hX3JlZnJlc2hfdG9rZW4="
}

```


* **Réponse Succès (`200 OK`) :**
```json
{
  "success": true,
  "message": "Token renouvelé",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 3600
  }
}

```



#### **POST /auth/logout**

* **Description :** Invalide la session active et révoque le jeton côté serveur.
* **Réponse Succès (`200 OK`) :**
```json
{
  "success": true,
  "message": "Déconnexion réussie",
  "data": null
}

```



---

### 5.2. Module Espaces et Groupes (`/spaces` & `/work-groups`)

*(Gestion des structures académiques et des sous-groupes de collaboration).*

---

### 5.3. Module Messagerie (`/messages`)

#### **GET /work-groups/{id}/messages**

* **Description :** Récupère l'historique des messages d'un groupe avec pagination.
* **Paramètres de requête (Query Params) :** `?page=1&limit=50`
* **Réponse Succès (`200 OK`) :**
```json
{
  "success": true,
  "message": "Messages récupérés avec succès",
  "data": {
    "items": [
      {
        "id": 105,
        "content": "Bonjour l'équipe, voici l'avancement.",
        "sender_id": 1,
        "sender_name": "Gabriel Bakansambu",
        "sent_at": "2026-08-01 12:00:00",
        "edited_at": null,
        "deleted_at": null
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 50,
      "total": 250
    }
  }
}

```



#### **POST /messages**

* **Description :** Envoi d'un message textuel dans un groupe de travail.
* **Payload (JSON) :**
```json
{
  "content": "Bonjour l'équipe, voici l'avancement du TP de réseau.",
  "work_group_id": 4
}

```


* **Réponse Succès (`201 Created`) :**
```json
{
  "success": true,
  "message": "Message envoyé avec succès",
  "data": {
    "id": 105,
    "content": "Bonjour l'équipe, voici l'avancement du TP de réseau.",
    "sender_id": 1,
    "sender_name": "Gabriel Bakansambu",
    "work_group_id": 4,
    "sent_at": "2026-08-01 12:00:00",
    "edited_at": null,
    "deleted_at": null
  }
}

```



---

### 5.4. Module Annonces (`/announcements`)

*(Diffusion des informations officielles par les enseignants).*

---

### 5.5. Module Ressources Documentaires (`/documents`)

#### **POST /documents**

* **Description :** Téléversement et partage d'un fichier au sein d'un groupe de travail.
* **Type de contenu :** `multipart/form-data`
* **Paramètres Form-Data :**
* `file` : Fichier binaire (PDF, DOCX, PNG, JPG)
* `work_group_id` : Entier (`4`)


* **Réponse Succès (`201 Created`) :**
```json
{
  "success": true,
  "message": "Document partagé avec succès",
  "data": {
    "id": 12,
    "file_name": "Rapport_Architecture_Reseau.pdf",
    "file_size": 2048576,
    "mime_type": "application/pdf",
    "uploader_id": 1,
    "work_group_id": 4,
    "uploaded_at": "2026-08-01 12:05:00"
  }
}

```



---

## 6. Règles de Validation des Entrées

L'API applique une validation rigoureuse des données entrantes avant tout traitement métier :

| Entité | Champ | Règle de Validation |
| --- | --- | --- |
| **Utilisateur** | `email` | Format email valide, unique en base |
| **Utilisateur** | `password` | Minimum 8 caractères, complexité requise |
| **Utilisateur** | `name` | Chaîne de caractères, maximum 100 caractères |
| **Message** | `content` | Non vide, maximum 5000 caractères |
| **Document** | `file_size` | Supérieur à 0 octet, inférieur ou égal à 10 MB (contrôlé côté API et contrainte SGBD) |
| **Document** | `mime_type` | Types autorisés : PDF, DOCX, PNG, JPG (vérification MIME réelle) |

---

## 7. Gestion des Codes de Statut HTTP

L'API respecte la sémantique standard des codes HTTP :

* **`200 OK` :** Requête traitée avec succès (lecture, mise à jour, authentification).
* **`201 Created` :** Ressource créée avec succès (inscription, envoi de message, dépôt de fichier).
* **`400 Bad Request` :** Données de la requête invalides ou incomplètes (erreurs de validation).
* **`401 Unauthorized` :** Jeton JWT manquant, expiré ou invalide.
* **`403 Forbidden` :** Utilisateur authentifié mais ne disposant pas des privilèges requis.
* **`404 Not Found` :** Ressource demandée introuvable en base de données.
* **`500 Internal Server Error` :** Erreur critique sur le serveur (panne SGBD, exception non gérée).

---

## 8. Sécurité API

* **Protection CORS :** Configuration des en-têtes d'accès croisés pour sécuriser les origines autorisées.
* **Validation MIME Réelle :** Vérification stricte du type MIME réel des fichiers uploadés (et non uniquement l'extension déclarée).
* **Rate Limiting :** Limitation du nombre de requêtes pour contrer les abus et saturations.
* **Protection Brute-Force :** Mécanismes de limitation de tentatives sur les routes sensibles (`/auth/login`).
* **Journalisation :** Traçabilité et journalisation sécurisée des erreurs et exceptions côté serveur.

---

## 9. Évolutions Prévues (Post-MVP)

* **WebSockets Temps Réel :** Migration ou couplage de la messagerie pour une synchronisation instantanée des messages.
* **API Publique :** Exposition de points d'accès tiers documentés pour des intégrations externes.
* **Documentation Interactive (OpenAPI / Swagger) :** Intégration future d'OpenAPI 3.0 / Swagger UI pour la génération automatique des contrats clients.
* **Migration v2 :** Évolution architecturale majeure planifiée pour les versions futures.

---

## 10. Utilisation de ce Document

Ce document sert de contrat officiel de référence pour l'implémentation des `Controllers` et des routes du backend PHP, ainsi que pour la configuration de la couche réseau et des clients HTTP de l'application mobile Flutter (`lib/core/network/`).