# 06 - Cas d'Utilisation (UML) : G-Lisolo

> **Document :** Modélisation des Cas d'Utilisation  
> **Version :** 1.0  
> **Statut :** Validé  
> **Dernière mise à jour :** 01 août 2026  

---

## 1. Introduction

Ce document présente la modélisation des cas d'utilisation (Use Cases) de la plateforme **G-Lisolo**. Il a pour objectif de décrire de manière formelle les interactions entre les différents acteurs du système et les fonctionnalités offertes par la plateforme, servant de pont entre les User Stories et la conception architecturale.

---

## 2. Identification des Acteurs

Rappel des acteurs principaux interagissant avec le système G-Lisolo :
* **Utilisateur / Étudiant (Kévin) :** Acteur principal utilisant la plateforme pour s'authentifier, naviguer entre les espaces, échanger des messages et partager des ressources.
* **Responsable d'espace (Sarah) :** Acteur disposant de privilèges de création et de gestion au sein des sous-groupes de travail.
* **Enseignant / Acteur Institutionnel (Prof. Landu) :** Acteur publiant des annonces officielles et des documents pédagogiques.
* **Administrateur (Christian) :** Acteur technique en charge de la gestion globale des comptes, des rôles et de la supervision.

---

## 3. Liste Globale des Cas d'Utilisation

* **UC-01 : Gérer l'authentification** (Connexion / Déconnexion / Gestion du profil)
* **UC-02 : Administrer la plateforme** (Gestion des utilisateurs, des rôles et des permissions)
* **UC-03 : Gérer les espaces de travail** (Basculement et organisation par espaces)
* **UC-04 : Gérer les sous-groupes** (Création et paramétrage de groupes ciblés)
* **UC-05 : Communiquer par messages** (Envoi et consultation des messages textuels)
* **UC-06 : Diffuser des annonces officielles** (Publication unilatérale pour l'institution)
* **UC-07 : Gérer les ressources documentaires** (Dépôt et téléchargement de fichiers)

---

## 4. Description Détaillée des Cas d'Utilisation

### UC-01 : Gérer l'authentification
* **Acteurs :** Étudiant, Responsable d'espace, Enseignant, Administrateur.
* **Pré-condition :** L'utilisateur possède un compte actif sur la plateforme.
* **Scénario nominal :**
  1. L'utilisateur saisit ses identifiants (email et mot de passe).
  2. Le système vérifie la validité des informations en base de données.
  3. Le système authentifie l'utilisateur et affiche le tableau de bord correspondant à son rôle.
* **Exception :** Identifiants incorrects -> Le système affiche un message d'erreur et refuse l'accès.
* **Post-condition :** L'utilisateur est connecté et session ouverte.

### UC-02 : Administrer la plateforme
* **Acteurs :** Administrateur (Christian).
* **Pré-condition :** L'administrateur est connecté avec les privilèges requis.
* **Scénario nominal :**
  1. L'administrateur accède au panneau d'administration.
  2. Il sélectionne un utilisateur et modifie son rôle ou ses permissions.
  3. Il valide les modifications.
  4. Le système enregistre les changements en base de données.
* **Exception :** Modification non autorisée ou erreur technique -> Le système annule l'opération et notifie l'administrateur.
* **Post-condition :** Les rôles et permissions sont mis à jour et immédiatement appliqués.

### UC-03 : Gérer les espaces de travail
* **Acteurs :** Étudiant, Responsable d'espace, Enseignant.
* **Pré-condition :** L'utilisateur est connecté à la plateforme.
* **Scénario nominal :**
  1. L'utilisateur consulte le menu de navigation principal.
  2. Il sélectionne l'espace souhaité (Études, Institutionnel, Personnel).
  3. Le système charge et affiche dynamiquement le contenu de l'espace sélectionné.
* **Post-condition :** L'interface affiche les groupes et ressources rattachés à l'espace choisi.

### UC-04 : Créer un sous-groupe de travail
* **Acteurs :** Responsable d'espace (Sarah).
* **Pré-condition :** L'utilisateur dispose des droits de gestion dans l'espace Études.
* **Scénario nominal :**
  1. Le responsable clique sur l'option de création de groupe.
  2. Il renseigne les informations du groupe (nom, description).
  3. Il valide la création.
  4. Le système enregistre le groupe et l'associe à l'espace de travail.
* **Post-condition :** Le groupe est créé et disponible pour les membres autorisés.

### UC-05 : Envoyer un message textuel
* **Acteurs :** Étudiant, Responsable d'espace.
* **Pré-condition :** L'utilisateur est membre d'un groupe actif.
* **Scénario nominal :**
  1. L'utilisateur sélectionne un groupe de travail.
  2. Il saisit son message texte dans la zone de saisie.
  3. Il clique sur le bouton d'envoi.
  4. Le système enregistre le message, l'horodate et l'affiche en temps réel dans le fil de discussion.
* **Post-condition :** Le message est enregistré et visible par les membres du groupe.

### UC-06 : Diffuser des annonces officielles
* **Acteurs :** Enseignant (Prof. Landu).
* **Pré-condition :** L'enseignant est connecté et dispose des droits de diffusion dans l'espace Institutionnel.
* **Scénario nominal :**
  1. L'enseignant accède à l'espace institutionnel.
  2. Il rédige une annonce officielle.
  3. Il valide la publication.
  4. Le système enregistre l'annonce en mode unilatéral/modéré pour les étudiants.
* **Post-condition :** L'annonce officielle est visible par l'ensemble des étudiants concernés.

### UC-07 : Gérer les ressources documentaires
* **Acteurs :** Étudiant, Responsable d'espace, Enseignant.
* **Pré-condition :** L'utilisateur est dans un groupe ou un espace disposant des droits de partage.
* **Scénario nominal :**
  1. L'utilisateur sélectionne l'option d'ajout de fichier.
  2. Il choisit un document (PDF, rapport, etc.) depuis son appareil.
  3. Il valide l'envoi.
  4. Le système stocke le fichier et met à jour la liste des ressources disponibles.
* **Post-condition :** Le document est stocké et téléchargeable par les membres habilités.

---

## 5. Relations UML (Inclusions et Extensions)

* **Relations d'inclusion (`<<include>>`) :**
  * `Gérer l'authentification` $\to$ `Vérifier les identifiants` (requis pour toute connexion).
  * `Créer un sous-groupe` $\to$ `Vérifier les permissions` (requis pour s'assurer du rôle de Sarah).
* **Relations d'extension (`<<extend>>`) :**
  * `Envoyer un message` $\to$ `Joindre un document` (extension prévue pour les évolutions futures de messagerie).

---

## 6. Diagramme PlantUML (Modélisation Graphique)

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Étudiant (Kévin)" as Etudiant
actor "Responsable d'espace (Sarah)" as Responsable
actor "Enseignant (Prof. Landu)" as Enseignant
actor "Administrateur (Christian)" as Admin

rectangle "Plateforme G-Lisolo" {
    usecase "UC-01 : Gérer l'authentification" as UC1
    usecase "UC-02 : Administrer la plateforme" as UC2
    usecase "UC-03 : Gérer les espaces" as UC3
    usecase "UC-04 : Créer un sous-groupe" as UC4
    usecase "UC-05 : Envoyer un message" as UC5
    usecase "UC-06 : Diffuser des annonces" as UC6
    usecase "UC-07 : Gérer les ressources" as UC7
}

Etudiant --> UC1
Etudiant --> UC3
Etudiant --> UC5
Etudiant --> UC7

Responsable --> UC1
Responsable --> UC3
Responsable --> UC4
Responsable --> UC5
Responsable --> UC7

Enseignant --> UC1
Enseignant --> UC3
Enseignant --> UC6
Enseignant --> UC7

Admin --> UC1
Admin --> UC2
@enduml