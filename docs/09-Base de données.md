# 09 - Conception de la Base de Données et Script SQL : G-Lisolo

> **Document :** Modèle de Données, Dictionnaire et Script d'Initialisation
> **Version :** 1.0 (Version Finale Archivée)
> **Statut :** Validé
> **Dernière mise à jour :** 01 août 2026

---

## 1. Introduction et Objectifs

Ce document constitue la neuvième étape du référentiel du projet **G-Lisolo**. Il traduit concrètement le diagramme de classes UML validé (`07 - UML.md`) en un schéma de base de données relationnelle opérationnel, sécurisé et optimisé pour garantir la persistance des données du MVP.

---

## 2. Choix du SGBD (MySQL / MariaDB)

* **SGBD :** MySQL (8.0+) ou MariaDB.
* **Moteur de stockage :** `InnoDB` (support des transactions ACID et de l'intégrité référentielle).
* **Encodage :** `utf8mb4` avec interclassement `utf8mb4_unicode_ci` (support des emojis et des caractères internationaux).

---

## 3. Modèle Conceptuel et Logique de Données (MLD)

* **`users`** (`id` [PK], `name`, `email` [Index UNIQUE], `password_hash`, `role`, `created_at`, `updated_at`)
* **`spaces`** (`id` [PK], `title`, `description`, `type`, `owner_id` [FK vers `users`], `created_at`, `updated_at`)
* **`work_groups`** (`id` [PK], `name`, `description`, `space_id` [FK vers `spaces`], `created_at`, `updated_at`)
* **`memberships`** (`id` [PK], `user_id` [FK vers `users`], `work_group_id` [FK vers `work_groups`], `role_in_group`, `joined_at`)
* **`messages`** (`id` [PK], `content`, `sender_id` [FK vers `users`], `work_group_id` [FK vers `work_groups`], `sent_at`, `edited_at`, `deleted_at`)
* **`announcements`** (`id` [PK], `title`, `content`, `teacher_id` [FK vers `users`], `work_group_id` [FK nullable vers `work_groups`], `space_id` [FK vers `spaces`], `published_at`, `updated_at`)
* **`documents`** (`id` [PK], `file_name`, `file_path`, `file_size`, `mime_type`, `uploader_id` [FK vers `users`], `work_group_id` [FK vers `work_groups`], `uploaded_at`, `updated_at`)

---

## 4. Dictionnaire des Tables et Attributs

### 4.1. Table `users`

* `id` : INT (AUTO_INCREMENT, PK)
* `name` : VARCHAR(100) (NOT NULL)
* `email` : VARCHAR(150) (NOT NULL, UNIQUE Index pour l'authentification)
* `password_hash` : VARCHAR(255) (NOT NULL)
* `role` : ENUM('student', 'teacher', 'admin') (NOT NULL DEFAULT 'student')
* `created_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP)
* `updated_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP)

### 4.2. Table `spaces`

* `id` : INT (AUTO_INCREMENT, PK)
* `title` : VARCHAR(150) (NOT NULL)
* `description` : TEXT (NULL)
* `type` : VARCHAR(50) (NOT NULL)
* `owner_id` : INT (NOT NULL, FK vers `users.id` - ON DELETE RESTRICT)
* `created_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP)
* `updated_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP)

### 4.3. Table `work_groups`

* `id` : INT (AUTO_INCREMENT, PK)
* `name` : VARCHAR(150) (NOT NULL)
* `description` : TEXT (NULL)
* `space_id` : INT (NOT NULL, FK vers `spaces.id` - ON DELETE CASCADE)
* `created_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP)
* `updated_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP)

### 4.4. Table `memberships`

* `id` : INT (AUTO_INCREMENT, PK)
* `user_id` : INT (NOT NULL, FK vers `users.id` - ON DELETE CASCADE)
* `work_group_id` : INT (NOT NULL, FK vers `work_groups.id` - ON DELETE CASCADE)
* `role_in_group` : VARCHAR(50) (NOT NULL DEFAULT 'member')
* `joined_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP)

### 4.5. Table `messages`

* `id` : INT (AUTO_INCREMENT, PK)
* `content` : TEXT (NOT NULL)
* `sender_id` : INT (NOT NULL, FK vers `users.id` - ON DELETE RESTRICT)
* `work_group_id` : INT (NOT NULL, FK vers `work_groups.id` - ON DELETE CASCADE)
* `sent_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP)
* `edited_at` : DATETIME (NULL)
* `deleted_at` : DATETIME (NULL)

### 4.6. Table `announcements`

* `id` : INT (AUTO_INCREMENT, PK)
* `title` : VARCHAR(200) (NOT NULL)
* `content` : TEXT (NOT NULL)
* `teacher_id` : INT (NOT NULL, FK vers `users.id` - ON DELETE RESTRICT)
* `work_group_id` : INT (NULL, FK vers `work_groups.id` - ON DELETE CASCADE)
* `space_id` : INT (NOT NULL, FK vers `spaces.id` - ON DELETE CASCADE)
* `published_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP)
* `updated_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP)

### 4.7. Table `documents`

* `id` : INT (AUTO_INCREMENT, PK)
* `file_name` : VARCHAR(255) (NOT NULL)
* `file_path` : VARCHAR(255) (NOT NULL)
* `file_size` : INT (NOT NULL, CHECK (file_size > 0))
* `mime_type` : VARCHAR(100) (NOT NULL)
* `uploader_id` : INT (NOT NULL, FK vers `users.id` - ON DELETE RESTRICT)
* `work_group_id` : INT (NOT NULL, FK vers `work_groups.id` - ON DELETE CASCADE)
* `uploaded_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP)
* `updated_at` : DATETIME (NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP)

---

## 5. Script SQL de Création et d'Optimisation (MVP)

```sql
-- Création de la base de données
CREATE DATABASE IF NOT EXISTS g_lisolo_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE g_lisolo_db;

-- Désactivation temporaire des contraintes pour l'initialisation
SET FOREIGN_KEY_CHECKS = 0;

-- 1. Table users
DROP TABLE IF EXISTS users;
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('student', 'teacher', 'admin') NOT NULL DEFAULT 'student',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- 2. Table spaces
DROP TABLE IF EXISTS spaces;
CREATE TABLE spaces (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    description TEXT NULL,
    type VARCHAR(50) NOT NULL,
    owner_id INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_spaces_owner FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE RESTRICT
) ENGINE=InnoDB;

-- 3. Table work_groups
DROP TABLE IF EXISTS work_groups;
CREATE TABLE work_groups (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    description TEXT NULL,
    space_id INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_groups_space FOREIGN KEY (space_id) REFERENCES spaces(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- 4. Table memberships
DROP TABLE IF EXISTS memberships;
CREATE TABLE memberships (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    work_group_id INT NOT NULL,
    role_in_group VARCHAR(50) NOT NULL DEFAULT 'member',
    joined_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_memberships_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_memberships_group FOREIGN KEY (work_group_id) REFERENCES work_groups(id) ON DELETE CASCADE,
    UNIQUE KEY uk_user_group (user_id, work_group_id)
) ENGINE=InnoDB;

-- 5. Table messages
DROP TABLE IF EXISTS messages;
CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    content TEXT NOT NULL,
    sender_id INT NOT NULL,
    work_group_id INT NOT NULL,
    sent_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    edited_at DATETIME NULL,
    deleted_at DATETIME NULL,
    CONSTRAINT fk_messages_sender FOREIGN KEY (sender_id) REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT fk_messages_group FOREIGN KEY (work_group_id) REFERENCES work_groups(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- 6. Table announcements
DROP TABLE IF EXISTS announcements;
CREATE TABLE announcements (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    teacher_id INT NOT NULL,
    work_group_id INT NULL,
    space_id INT NOT NULL,
    published_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_announcements_teacher FOREIGN KEY (teacher_id) REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT fk_announcements_group FOREIGN KEY (work_group_id) REFERENCES work_groups(id) ON DELETE CASCADE,
    CONSTRAINT fk_announcements_space FOREIGN KEY (space_id) REFERENCES spaces(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- 7. Table documents
DROP TABLE IF EXISTS documents;
CREATE TABLE documents (
    id INT AUTO_INCREMENT PRIMARY KEY,
    file_name VARCHAR(255) NOT NULL,
    file_path VARCHAR(255) NOT NULL,
    file_size INT NOT NULL CHECK (file_size > 0),
    mime_type VARCHAR(100) NOT NULL,
    uploader_id INT NOT NULL,
    work_group_id INT NOT NULL,
    uploaded_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_documents_uploader FOREIGN KEY (uploader_id) REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT fk_documents_group FOREIGN KEY (work_group_id) REFERENCES work_groups(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- Réactivation des contraintes
SET FOREIGN_KEY_CHECKS = 1;

-- ==========================================
-- INDEX DE PERFORMANCE ET D'OPTIMISATION
-- ==========================================
CREATE INDEX idx_messages_group_date ON messages(work_group_id, sent_at);
CREATE INDEX idx_memberships_user ON memberships(user_id);
CREATE INDEX idx_memberships_group ON memberships(work_group_id);
CREATE INDEX idx_documents_group ON documents(work_group_id);
CREATE INDEX idx_announcements_space_date ON announcements(space_id, published_at);

```

---

## 6. Stratégie d'Évolution Future (Post-MVP)

* **Table `audit_logs` et `sessions` :** Réservées pour la traçabilité des actions et la gestion multi-appareils des jetons JWT.
* **Migration vers les UUID :** Évolution prévue pour les environnements distribués.
* **Sauvegardes et Rétention :** Automatisation des dumps et gestion du cycle de vie des fichiers de stockage.