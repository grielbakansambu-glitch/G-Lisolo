# 04 - Personas : G-Lisolo

> **Document :** Profils Utilisateurs et Personas  
> **Version :** 1.0  
> **Statut :** Validé  
> **Dernière mise à jour :** 01 août 2026  

---

## 1. Introduction

Ce document présente les personas de **G-Lisolo**, c'est-à-dire des profils fictifs mais réalistes représentant les utilisateurs finaux de la plateforme. Ils permettent de matérialiser leurs objectifs, leurs frustrations quotidiennes et leurs comportements pour guider les choix de conception (UX/UI et fonctionnels).

---

## 2. Persona 1 : L'Étudiant (Utilisateur Cible Principal)

### Fiche d'identité
* **Nom :** Kévin M.
* **Âge :** 21 ans
* **Statut :** Étudiant en fin de cycle, membre de plusieurs groupes de travaux pratiques (TP) et d'associations.
* **Environnement technique :** Utilise principalement un smartphone Android d'entrée/milieu de gamme et un ordinateur portable partagé, avec un accès Internet mobile souvent instable ou limité.

### Objectifs
* Réussir ses examens et coordonner efficacement ses projets de groupe.
* Retrouver rapidement un document partagé par un camarade sans fouiller des heures dans l'historique.
* Garder une séparation nette entre ses discussions personnelles et ses obligations académiques.

### Frustrations et Pain Points
* Noyé sous les notifications des applications de messagerie grand public où tout se mélange (cours, blagues, annonces).
* Difficulté à récupérer des fichiers importants (PDF, rapports) car les liens expirent ou les documents sont perdus dans le fil de discussion.
* Perte de temps et de données due à une connexion Internet capricieuse.

---

## 3. Persona 2 : L'Enseignant / Responsable (Acteur Institutionnel)

### Fiche d'identité
* **Nom :** Professeur Landu
* **Âge :** 45 ans
* **Statut :** Enseignant et encadrant de projets académiques au sein d'une institution supérieure.
* **Environnement technique :** Ordinateur de bureau et smartphone, recherche la fiabilité et la simplicité avant tout.

### Objectifs
* **Diffuser** des consignes, des notes ou des documents officiels à un groupe d'étudiants de manière claire et structurée.
* S'assurer que l'information transmise est lue et prise en compte sans interférences superflues.

### Frustrations et Pain Points
* Impossibilité de structurer une communication de masse sur les réseaux sociaux classiques sans que les étudiants ne polluent le canal par des messages informels.
* Manque de traçabilité dans la transmission des supports pédagogiques.

---

## 4. Persona 3 : L'Administrateur (Gestionnaire de la Plateforme)

### Fiche d'identité
* **Nom :** Christian B.
* **Âge :** 26 ans
* **Statut :** Administrateur système et réseau / Responsable technique de la plateforme.
* **Environnement technique :** Poste de travail sous Linux, maîtrise des outils d'administration et de gestion des accès.

### Objectifs
* Garantir la stabilité, la sécurité et la bonne disponibilité de la plateforme G-Lisolo.
* Gérer les comptes utilisateurs et attribuer les rôles et permissions nécessaires selon les espaces.

### Frustrations et Pain Points
* Risques d'accès non autorisés ou de mauvaise manipulation des données si les rôles ne sont pas étanches.
* Besoin d'un système léger qui ne surcharge pas les serveurs ou l'infrastructure locale.

---

## 5. Persona 4 : Le Responsable d'Espace (Gestionnaire de communauté)

### Fiche d'identité
* **Nom :** Sarah K.
* **Âge :** 24 ans
* **Statut :** Étudiante responsable d'un groupe de projet ou d'une association.
* **Environnement technique :** Smartphone Android et outils numériques courants.

### Objectifs
* Organiser les membres d'un espace collaboratif.
* Maintenir un environnement de travail structuré.
* Faciliter le partage d'informations entre les participants.

### Frustrations et Pain Points
* Difficulté à gérer plusieurs membres dans les groupes de messagerie classiques.
* Absence de contrôle sur l'organisation des échanges et le tri des informations.

---

## 6. Scénarios Principaux

* **Kévin (Étudiant) :** Rejoint un espace de TP de base de données, consulte les ressources pédagogiques disponibles et échange avec ses coéquipiers de manière ciblée.
* **Professeur Landu (Enseignant) :** Publie une annonce officielle et partage un document de cours avec ses étudiants sans pollution textuelle.
* **Sarah (Responsable d'espace) :** Crée un sous-groupe de travail pour un projet spécifique et gère l'accès de ses camarades.
* **Christian (Administrateur) :** Crée les comptes initiaux, contrôle les permissions et surveille la stabilité globale de la plateforme.

---

## 7. Utilisation des Personas dans le Projet

Ces personas serviront de référence absolue pour :
* Valider ou invalider des choix d'ergonomie (simplification des interfaces pour Kévin et Sarah).
* Rédiger les **User Stories (`05 - User Stories.md`)** en se mettant directement à la place de l'utilisateur.
* Concevoir les flux de navigation des **Cas d'utilisation (`06 - Cas d'utilisation.md`)**.