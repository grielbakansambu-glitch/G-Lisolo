<p align="center">
  <img src="../assets/images/g-lisolo-banner.png" alt="Bannière G-Lisolo" width="200"/>
</p>

# Release : MVP (Minimum Viable Product) - G-Lisolo

> **Version :** 1.0.0-mvp
> **Date de publication :** 01 août 2026
> **Statut :** En cours de développement (Sprint 0 – Initialisation)

---

##  Vue d'ensemble

Le **MVP (Minimum Viable Product)** de **G-Lisolo** constitue la première version fonctionnelle de la plateforme collaborative académique. Son objectif est de proposer un ensemble de fonctionnalités essentielles permettant aux étudiants et aux enseignants de communiquer, de collaborer et de partager des ressources pédagogiques dans un environnement sécurisé.

---

##  Fonctionnalités incluses

###  Authentification et sécurité

* Inscription et connexion sécurisées par JWT (JSON Web Token).
* Gestion des rôles (Étudiant, Enseignant, Administrateur).
* Gestion des sessions avec jetons d'accès et de rafraîchissement.
* Déconnexion sécurisée côté serveur.

### 👥 Espaces et groupes académiques

* Accès aux espaces académiques.
* Création et gestion des groupes de travail.
* Gestion des membres des groupes.

###  Messagerie collaborative

* Envoi et réception de messages textuels.
* Consultation de l'historique avec pagination.
* Publication d'annonces officielles par les enseignants.

###  Gestion documentaire

* Téléversement sécurisé de fichiers (`multipart/form-data`).
* Vérification du type MIME réel.
* Taille maximale de **10 Mo** par fichier.
* Téléchargement et consultation des documents partagés.

---

##  Stack technique

| Composant               | Technologie                              |
| ----------------------- | ---------------------------------------- |
| Application mobile      | Flutter 3+                               |
| Langage mobile          | Dart                                     |
| Client HTTP             | Dio                                      |
| Backend                 | PHP 8+                                   |
| API                     | REST                                     |
| Authentification        | JWT                                      |
| Base de données         | MySQL 8 / MariaDB                        |
| Gestion des dépendances | Composer                                 |
| Déploiement initial     | Environnement local / Serveur académique |

---

##  Évolutions prévues (Post-MVP)

* Notifications push via Firebase Cloud Messaging (FCM).
* Messagerie instantanée avec WebSockets.
* Version Web Progressive (PWA).
* Mode hors ligne avec synchronisation différée.
* Tableau de bord d'administration.
* Statistiques académiques avancées.

---

##  État de la release

| Élément                   |         Statut         |
| ------------------------- | :--------------------: |
| Référentiel de conception |        ✅ Terminé       |
| Architecture              |        ✅ Validée       |
| Base de données           |        ✅ Conçue        |
| API REST                  |       ✅ Spécifiée      |
| Plan d'implémentation     |        ✅ Validé        |
| Développement du MVP      |  En cours (Sprint 0) |

---

**Dernière mise à jour :** 01 août 2026
