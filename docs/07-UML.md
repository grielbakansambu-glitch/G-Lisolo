# 07 - Conception UML et Diagrammes Techniques : G-Lisolo

> **Document :** Modèles de Conception et Architecture UML
> **Version :** 1.0 (Corrigée et Finalisée)
> **Statut :** Validé
> **Dernière mise à jour :** 01 août 2026

---

## 1. Introduction

Ce document complète la modélisation fonctionnelle des cas d'utilisation en présentant les diagrammes techniques et de conception de la plateforme **G-Lisolo**. Il intègre la structure statique (Diagramme de classes raffiné avec packages et relations complètes), la dynamique comportementale (Diagrammes de séquence et d'activités), l'architecture interne des composants ainsi que les perspectives d'évolutions futures.

---

## 2. Organisation par Packages UML

Afin de garantir la lisibilité et de structurer le code futur, les entités du système sont réparties en cinq packages logiques :

* **Authentication :** Gestion des utilisateurs, des rôles et des sessions.
* **Workspace :** Gestion des espaces globaux (`Space`), des sous-groupes de travail (`WorkGroup`) et des appartenances (`Membership`).
* **Communication :** Gestion des messages textuels et des annonces officielles.
* **Resources :** Gestion du dépôt, des métadonnées et du stockage physique des documents.
* **Administration :** Supervision et contrôle global de la plateforme.

---

## 3. Diagramme de Classes (Structure des Données et Entités)

Le diagramme de classes ci-dessous intègre les relations complètes (`Space` $\leftrightarrow$ `User`, `Space` $\leftrightarrow$ `Announcement`) ainsi que la syntaxe standardisée pour les attributs optionnels (nullables).

> *Note technique : Les identifiants sont actuellement modélisés sous forme d'entiers auto-incrémentés pour le MVP, avec une prévision d'évolution vers des UUID pour les versions futures.*

### 3.1. Représentation PlantUML

```plantuml
@startuml
skinparam classAttributeIconSize 0

package "Authentication" {
    class User {
        + int id
        + string name
        + string email
        + string password
        + string role
        + datetime createdAt
        + login()
        + logout()
        + updateProfile()
    }
}

package "Workspace" {
    class Space {
        + int id
        + string title
        + string description
        + string type
        + int ownerId
        + getDetails()
    }

    class WorkGroup {
        + int id
        + string name
        + string description
        + int spaceId
        + int createdBy
        + datetime createdAt
        + createGroup()
    }

    class Membership {
        + int id
        + int userId
        + int workGroupId
        + string roleInGroup
        + datetime joinedAt
    }
}

package "Communication" {
    class Message {
        + int id
        + string content
        + int senderId
        + int workGroupId
        + datetime sentAt
        + datetime editedAt
        + datetime deletedAt
        + sendMessage()
    }

    class Announcement {
        + int id
        + string title
        + string content
        + int teacherId
        + int workGroupId
        + int spaceId
        + datetime publishedAt
        + publish()
    }
}

package "Resources" {
    class Document {
        + int id
        + string fileName
        + string filePath
        + int fileSize
        + string mimeType
        + int uploaderId
        + int workGroupId
        + datetime uploadedAt
        + uploadFile()
        + downloadFile()
    }
}

User "1" -- "*" Space : possède (propriétaire) >
Space "1" -- "*" WorkGroup : contient >
User "1" -- "*" Membership : possède >
WorkGroup "1" -- "*" Membership : associe >
User "1" -- "*" Message : envoie >
WorkGroup "1" -- "*" Message : reçoit >
User "1" -- "*" Document : télécharge / dépose >
WorkGroup "1" -- "*" Document : stocke >
User "1" -- "*" Announcement : publie (Enseignant) >
Space "1" -- "*" Announcement : contient >
@enduml

```

---

## 4. Diagramme de Composants (Architecture Globale et Interne)

Ce diagramme détaille la séparation des couches logicielles, depuis l'application mobile jusqu'aux services backend, en passant par la structure interne de l'API (Services et Repositories) et les espaces de stockage.

```plantuml
@startuml
skinparam componentStyle rectangle

package "Client Mobile" {
    [Application Flutter]
}

package "Serveur Backend (API PHP)" {
    [Router / Controllers] --> [Services Métier]
    [Services Métier] --> [Repositories / DAO]
}

package "Stockage & Données" {
    database "MySQL\n(Métadonnées & Comptes)"
    folder "Stockage Fichiers\n(Dossier uploads/)"
}

[Application Flutter] --> [Router / Controllers] : Requêtes HTTP / JSON (JWT)
[Repositories / DAO] --> "MySQL\n(Métadonnées & Comptes)" : Requêtes SQL / PDO
[Services Métier] --> "Stockage Fichiers\n(Dossier uploads/)" : Écriture / Lecture fichiers
@enduml

```

---

## 5. Diagrammes de Séquence (Dynamique Métier)

### 5.1. Scénario d'Authentification (UC-01)

```plantuml
@startuml
autonumber
actor Utilisateur
participant "Interface (Flutter)" as UI
participant "API / Controller" as API
database "Base de données (MySQL)" as DB

Utilisateur -> UI : Saisit email et mot de passe
UI -> API : Requête POST /login (credentials)
API -> DB : Vérifie l'existence et le hash du mot de passe
DB --> API : Retourne les données utilisateur (rôle, ID)
API --> UI : Token JWT + Rôle utilisateur
UI --> Utilisateur : Affiche le tableau de bord adapté
@enduml

```

### 5.2. Scénario de Création d'un Groupe (UC-04)

```plantuml
@startuml
autonumber
actor "Responsable (Sarah)" as User
participant "App Mobile (Flutter)" as App
participant "Backend (PHP)" as Backend
database "MySQL" as DB

User -> App : Renseigne nom et description du groupe
App -> Backend : POST /work-groups (name, description, spaceId)
Backend -> Backend : Vérifie les permissions du rôle
Backend -> DB : Enregistre le groupe (INSERT)
DB --> Backend : Confirmation de création
Backend --> App : Accusé de réception (201 Created)
App --> User : Affiche le nouveau groupe dans l'espace
@enduml

```

### 5.3. Scénario d'Envoi de Message (UC-05)

```plantuml
@startuml
autonumber
actor Kévin as User
participant "App Mobile (Flutter)" as App
participant "Backend (PHP)" as Backend
database "MySQL" as DB

User -> App : Saisit et envoie un message dans le groupe
App -> Backend : POST /messages (content, workGroupId, userId)
Backend -> DB : Enregistre le message (INSERT)
DB --> Backend : Confirmation d'enregistrement
Backend --> App : Accusé de réception (201 Created)
App --> User : Affiche le message en temps réel dans le fil
@enduml

```

### 5.4. Scénario de Dépôt de Document (UC-07)

```plantuml
@startuml
autonumber
actor Utilisateur
participant "App Mobile (Flutter)" as App
participant "Backend (PHP)" as Backend
database "MySQL" as DB
folder "Stockage Fichiers" as Storage

Utilisateur -> App : Sélectionne et valide un fichier à partager
App -> Backend : POST /documents (multipart file, workGroupId)
Backend -> Backend : Valide le format et la taille
Backend -> Storage : Stocke le fichier physique (dossier uploads/)
Storage --> Backend : Chemin du fichier enregistré
Backend -> DB : Enregistre les métadonnées (INSERT file path, size, mimeType)
DB --> Backend : Confirmation
Backend --> App : Succès du téléchargement (201 Created)
App --> Utilisateur : Affiche le document dans la liste des ressources
@enduml

```

---

## 6. Diagramme d'Activités (Flux de Création d'un Groupe)

```plantuml
@startuml
start
:Le Responsable accède à l'espace Études;
:Clique sur "Créer un sous-groupe";
if (Dispose des droits requis ?) then (oui)
  :Renseigne le nom et la description;
  :Valide le formulaire;
  if (Données valides ?) then (oui)
    :Enregistrement en base de données;
    :Création automatique de l'entrée Membership pour le créateur;
    :Affichage du groupe dans l'interface;
  else (non)
    :Affichage d'un message d'erreur de saisie;
    detach
  endif
else (non)
  :Refus d'accès / Action bloquée;
  detach
endif
stop
@enduml

```

---

## 7. Évolutions Prévues (Post-MVP)

Afin d'anticiper la croissance de la plateforme sans remettre en cause la structure actuelle, les modules suivants sont d'ores et déjà prévus dans la roadmap architecturale :

* **Notifications :** Système d'alertes en temps réel (Push/WebSockets).
* **Journal d'audit (Logs) :** Traçabilité des actions administratives et de sécurité.
* **Recherche globale :** Indexation et recherche rapide dans les messages et les documents.
* **API publique :** Ouverture de points de terminaison pour des intégrations tierces.
* **Synchronisation hors-ligne :** Gestion du cache local sous Flutter pour les zones à faible connectivité réseau.
* **Intelligence Artificielle (Optionnelle) :** Assistant de résumé automatique des discussions ou des documents pédagogiques.

---

## 8. Utilisation de ce Document

Ce document validé en **Version 1.0** sert de référence technique définitive pour aborder la prochaine étape du référentiel : **`08 - Architecture.md`**, qui détaillera l'organisation des couches applicatives, l'arborescence des dossiers et les flux opérationnels de la plateforme G-Lisolo.