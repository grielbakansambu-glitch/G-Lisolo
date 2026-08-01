# 05 - User Stories : G-Lisolo

> **Document :** Spécifications Agiles et User Stories  
> **Version :** 1.0  
> **Statut :** Validé  
> **Dernière mise à jour :** 01 août 2026  

---

## 1. Introduction

Ce document traduit les besoins fonctionnels et les scénarios des personas en **User Stories** (récits utilisateurs). Chaque user story suit la structure classique :
> **En tant que** [Persona / Rôle], **je veux** [Action / Fonctionnalité], **afin de** [Bénéfice / Objectif].

Elles intègrent un système de priorisation et des identifiants par module pour assurer une parfaite traçabilité avec le cahier des charges et la future conception UML.

---

## 2. Module d'Authentification et Gestion des Comptes (AUTH)

### US-AUTH-01 : Inscription et Connexion
* **Priorité :** Haute
* **En tant que** Kévin (Étudiant) ou tout nouvel utilisateur,
* **Je veux** pouvoir créer un compte et me connecter de manière sécurisée avec mes identifiants,
* **Afin d'**accéder à mes espaces de travail personnels et académiques.
* **Critères d'acceptation :**
  * Saisie d'un email et d'un mot de passe valide.
  * Stockage sécurisé des mots de passe (hachage).
  * Redirection vers le tableau de bord après authentification réussie.

### US-AUTH-02 : Attribution des Rôles
* **Priorité :** Haute
* **En tant que** Christian (Administrateur),
* **Je veux** attribuer des rôles et des permissions aux utilisateurs (Étudiant, Enseignant, Responsable, Admin),
* **Afin de** garantir la sécurité et le contrôle d'accès au sein de la plateforme.
* **Critères d'acceptation :**
  * L'administrateur peut modifier le rôle d'un utilisateur depuis son interface.
  * Les accès aux espaces s'adaptent dynamiquement selon le rôle attribué.

### US-AUTH-03 : Gestion du Profil
* **Priorité :** Moyenne
* **En tant qu'**utilisateur,
* **Je veux** modifier mes informations personnelles,
* **Afin de** maintenir mon profil à jour.
* **Critères d'acceptation :**
  * Possibilité de modifier son nom et sa photo de profil.
  * Enregistrement des changements en base de données.
  * Mise à jour immédiate de l'affichage sur l'interface.

---

## 3. Module de Gestion des Espaces (ESP)

### US-ESP-01 : Basculement entre les Espaces
* **Priorité :** Haute
* **En tant que** Kévin (Étudiant),
* **Je veux** pouvoir naviguer facilement entre mes différents espaces (Études, Institutionnel, Personnel),
* **Afin de** compartimenter mes activités et éviter la surcharge informationnelle.
* **Critères d'acceptation :**
  * Présence d'un menu de navigation clair et permanent.
  * Affichage instantané du contenu propre à l'espace sélectionné.

### US-ESP-02 : Création d'un Sous-groupe de Travail
* **Priorité :** Haute
* **En tant que** Sarah (Responsable d'espace),
* **Je veux** créer un sous-groupe de travail ciblé au sein de l'espace Études,
* **Afin de** coordonner un projet spécifique avec mes coéquipiers.
* **Critères d'acceptation :**
  * Possibilité de nommer le groupe et d'y ajouter des membres.
  * Le groupe apparaît uniquement pour les membres autorisés.

---

## 4. Module de Communication et Messagerie (MSG)

### US-MSG-01 : Envoi de Messages Ciblés
* **Priorité :** Haute
* **En tant que** Kévin ou Sarah,
* **Je veux** envoyer des messages textuels instantanés dans un groupe de travail spécifique,
* **Afin de** communiquer efficacement avec les membres concernés.
* **Critères d'acceptation :**
  * Affichage chronologique des messages dans le fil du groupe.
  * Indicateur d'auteur et horodatage de chaque message.

### US-MSG-02 : Diffusion d'Annonces Officielles
* **Priorité :** Moyenne
* **En tant que** Professeur Landu (Enseignant),
* **Je veux** publier une annonce officielle dans un espace institutionnel sans pollution textuelle,
* **Afin d'**assurer la bonne transmission des consignes à mes étudiants.
* **Critères d'acceptation :**
  * Canal configuré en mode unilatéral ou modéré (selon les permissions).
  * Visibilité claire de l'annonce pour tous les étudiants concernés.

---

## 5. Module de Gestion des Ressources et Recherche (DOC)

### US-DOC-01 : Dépôt et Consultation de Documents
* **Priorité :** Moyenne
* **En tant que** membre d'un groupe de projet,
* **Je veux** pouvoir déposer un fichier de travail (PDF, document) et le consulter,
* **Afin de** centraliser les ressources et d'éviter leur perte dans l'historique des discussions.
* **Critères d'acceptation :**
  * Bouton d'ajout de fichier accessible dans l'interface du groupe.
  * Liste claire des documents partagés consultables ou téléchargeables par les membres.

### US-DOC-02 : Recherche d'une Ressource ou d'un Groupe (Évolution MVP)
* **Priorité :** Basse (Post-MVP)
* **En tant qu'**utilisateur,
* **Je veux** rechercher un document ou un groupe spécifique,
* **Afin de** retrouver rapidement une information sans parcourir tout l'historique.
* **Critères d'acceptation :**
  * Barre de recherche globale ou par espace.
  * Résultats filtrés dynamiquement selon la saisie.

---

## 6. Utilisation de ce Document

Ce document validé en **Version 1.0** sert de base directe pour la prochaine étape du référentiel : la modélisation des **Cas d'utilisation UML (`06 - Cas d'utilisation.md`)**, qui permettront de cartographier formellement les interactions entre chaque acteur et le système.