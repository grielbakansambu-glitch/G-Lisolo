# 03 - Étude des Besoins : G-Lisolo

> **Document :** Analyse des Besoins Utilisateurs  
> **Version :** 1.0  
> **Statut :** Validé  
> **Dernière mise à jour :** 01 août 2026  

---

## 1. Introduction

L'objectif de cette étude est d'analyser en profondeur les habitudes, les contraintes et les attentes des utilisateurs finaux de **G-Lisolo** dans leur environnement quotidien. 

Plutôt que de partir des fonctionnalités techniques, nous partons des problèmes réels du terrain pour justifier la conception de la plateforme.

---

## 2. Contexte et Constat sur le Terrain

Dans le cadre des études, des travaux de groupe ou de la gestion d'associations, les acteurs font face à des dysfonctionnements récurrents dans leurs méthodes de communication actuelles :
* **La surcharge informationnelle :** Les discussions personnelles, les notes de cours, les blagues et les consignes de projets se retrouvent mélangées dans un fil unique et continu.
* **La dilution des documents :** Les fichiers partagés (PDF, rapports, images) se perdent rapidement dans l'historique des messages, devenant introuvables après quelques jours.
* **Le manque de suivi de l'organisation :** Il est difficile de structurer les tâches collectives ou d'identifier clairement les décisions prises lors d'un travail de groupe.

### 2.1. Contraintes du contexte
Les utilisateurs du système évoluent dans un environnement où ils peuvent être confrontés à :
* Une connexion Internet parfois instable ou intermittente.
* Des appareils aux performances variables.
* Un besoin de solutions légères et sobres nécessitant peu de ressources matérielles et réseaux.

---

## 3. Analyse des Besoins par Catégorie d'Acteurs

### 3.1. L'Étudiant / Membre d'un groupe de projet
* **Besoin d'isolement contextuel :** Séparer clairement ses discussions privées (famille/amis) de ses obligations académiques ou de ses projets de groupe.
* **Besoin de centralisation :** Accéder rapidement aux documents de référence d'un projet sans avoir à remonter tout l'historique des conversations.
* **Besoin de clarté :** Savoir exactement quel groupe traite de quel sujet (ex: TP de base de données, exposé de réseau).

### 3.2. L'Enseignant / Responsable d'institution
* **Besoin de canal officiel :** Diffuser des communications ou des consignes claires et structurées à un ensemble d'étudiants sans qu'elles soient noyées sous des messages informels.
* **Besoin de fiabilité :** Disposer d'un canal de transmission de documents pédagogiques direct et ordonné.

### 3.3. L'Administrateur de la plateforme
* **Besoin de contrôle :** Gérer les utilisateurs, les accès et la sécurité générale du système.
* **Besoin de supervision :** Surveiller le bon fonctionnement global de la plateforme.
* **Besoin de maintenance :** Assurer l'évolution, la gestion des rôles et la disponibilité du service.

---

## 4. Expression des Besoins Fonctionnels et Non Fonctionnels

### 4.1. Besoins fonctionnels (Côté Utilisateur)
1. **Compartimentation :** "Je veux pouvoir organiser mon application par espaces distincts (Études, Institution, Personnel) pour ne pas tout mélanger."
2. **Gestion de projets ciblés :** "Je veux créer ou rejoindre des sous-groupes de travail spécifiques pour un projet donné et y retrouver mes coéquipiers."
3. **Échange de messages ciblés :** "Je veux échanger des messages textuels fluides avec les membres d'un groupe de travail précis."
4. **Partage et consultation de ressources :** "Je veux pouvoir déposer un fichier de travail et le retrouver facilement au sein du groupe associé."

### 4.2. Besoins liés à l'expérience utilisateur (Non Fonctionnels)
Les utilisateurs attendent également de la plateforme :
* Une interface simple à comprendre et ergonomique.
* Une navigation rapide et optimisée, même en cas de contraintes de connexion.
* Une protection rigoureuse de leurs informations personnelles.
* Une solution accessible en mobilité.

---

## 5. Synthèse et Passage aux Étapes Suivantes

Cette étude des besoins enrichie confirme la pertinence de la vision et du cahier des charges de G-Lisolo. Les contraintes du terrain et les attentes spécifiques de chaque acteur guideront directement la conception de l'architecture logicielle.

Les éléments recueillis ici valident le passage à l'étape suivante du référentiel : **`04 - Personas.md`**, qui donnera vie à ces profils à travers des cas d'usage concrets.