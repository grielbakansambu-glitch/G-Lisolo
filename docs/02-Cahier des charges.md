# 02 - Cahier des Charges : G-Lisolo

> **Document :** Cahier des Charges Fonctionnel et Technique (CDCF)  
> **Version :** 1.0  
> **Statut :** Validé  
> **Dernière mise à jour :** 01 août 2026  

---

## 1. Introduction et Objet du Document

Le présent cahier des charges a pour objet de définir l'ensemble des spécifications fonctionnelles et techniques nécessaires au développement et à la mise en œuvre de la plateforme **G-Lisolo**. 

Il sert de référence fonctionnelle et technique pour orienter la conception, le développement et la validation du Produit Minimum Viable (MVP).

---

## 2. Présentation du Projet

G-Lisolo est une plateforme de communication collaborative conçue pour compartimenter et structurer les échanges (études, projets, institutions, vie privée) afin de lutter contre la dispersion de l'information inhérente aux messageries traditionnelles.

---

## 3. Objectifs du Projet

* **Structurer l'information :** Remplacer le flux continu par des espaces de travail cloisonnés et thématiques.
* **Optimiser la collaboration :** Intégrer la messagerie au cœur d'une organisation orientée tâches et projets.
* **Proposer une alternative locale :** Offrir un outil adapté aux réalités des structures éducatives et des groupes de travail.

---

## 4. Périmètre du MVP (Minimum Viable Product)

Pour cette première version, le périmètre est volontairement centré sur les besoins fondamentaux :

### 4.1. Fonctionnalités incluses (In-Scope)
* **Authentification et Gestion des utilisateurs :** Inscription, connexion, gestion du profil de base et gestion des rôles/permissions.
* **Gestion des Espaces :** Création et accès aux trois espaces principaux (Études/Projets, Institutionnel, Personnel).
* **Messagerie textuelle de base :** Envoi et réception de messages au sein des espaces ou des groupes de travail.
* **Partage de ressources :** Dépôt et consultation de fichiers/documents de base associés aux projets.

### 4.2. Fonctionnalités exclues (Out-of-Scope pour le MVP)
* Appels vocaux et visioconférence en temps réel.
* Système de monétisation ou passerelles de paiement.
* Intégrations complexes avec des logiciels tiers externes.

---

## 5. Acteurs du système

* **Utilisateur :** Personne utilisant la plateforme pour communiquer, collaborer et partager des ressources.
* **Administrateur :** Personne responsable de la gestion générale de la plateforme.
* **Responsable d'espace :** Utilisateur disposant de droits supplémentaires dans un espace collaboratif.

---

## 6. Besoins Fonctionnels

| ID | Module / Espace | Description du Besoin | Priorité |
| :--- | :--- | :--- | :--- |
| **BF-01** | Authentification | L'utilisateur doit pouvoir s'authentifier de manière sécurisée et disposer de permissions selon son rôle (standard, gestionnaire, administrateur). | Haute |
| **BF-02** | Gestion des Espaces | L'utilisateur doit pouvoir basculer entre ses différents espaces (Études, Institutionnel, Personnel). | Haute |
| **BF-03** | Collaboration | L'utilisateur doit pouvoir créer ou rejoindre un groupe de travail au sein de l'espace Études. | Haute |
| **BF-04** | Communication | L'utilisateur doit pouvoir envoyer des messages textuels instantanés dans un groupe. | Haute |
| **BF-05** | Partage | L'utilisateur doit pouvoir partager et télécharger des documents justificatifs ou de travail. | Moyenne |

---

## 7. Besoins Non Fonctionnels (Contraintes)

* **Ergonomie et Simplicité (UX/UI) :** L'interface doit être épurée, intuitive et orientée productivité pour éviter toute surcharge cognitive.
* **Performance :** L'application doit garantir une réactivité fluide lors du chargement des messages et de la navigation entre les espaces.
* **Sécurité et Confidentialité :** Les données des utilisateurs et les échanges au sein des espaces doivent être protégés contre les accès non autorisés.
* **Évolutivité :** L'architecture logicielle doit permettre l'ajout futur de nouvelles fonctionnalités sans remettre en cause la structure de base.

---

## 8. Limites du MVP

Le MVP a pour objectif de valider le principe de collaboration organisée. Il ne cherche pas encore à concurrencer les grandes plateformes existantes sur :
* les appels temps réel ;
* les fonctionnalités sociales avancées ;
* l'intelligence artificielle ;
* les intégrations externes complexes.

---

## 9. Contraintes Techniques

* **Environnement de développement :** Utilisation de l'architecture logicielle modulaire définie dans le répertoire du projet (`docs/`, `backend/`, `mobile/`, etc.).
* **Technologies cibles (prévisionnelles) :** 
  * Mobile : Flutter (pour une portabilité optimale).
  * Backend : Architecture structurée pour la gestion des requêtes et des données.
* **Traçabilité :** Tout le code et la documentation doivent être rigoureusement versionnés.

---

## 10. Validation et Suivi

Ce document est officiellement validé en Version 1.0. Il sert désormais de base directe pour l'ouverture de la prochaine étape du référentiel : l'**Étude des besoins (`03 - Étude des besoins.md`)**.